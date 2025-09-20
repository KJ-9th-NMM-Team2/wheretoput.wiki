# 목표

채팅 기능의 실시간성과 안정성을 강화하기 위해 WebSocket과 SSE를 역할별로 분리했습니다. WebSocket은 채팅방 내 양방향 통신을, SSE는 전역 단방향 알림을 담당하도록 구조화하여 사용자가 채팅방 외부에 있어도 안정적으로 알림을 받을 수 있게 개선했습니다.

# 배경

**초기 구조: 단일 WebSocket만 사용**

- 채팅방 외부에서 실시간 알림 제공 불가능

- 브라우저 탭 관리와 연결 상태 추적의 복잡성

- 사용자가 채팅 화면을 벗어나면 알림을 놓치는 문제

**요구사항**

- 채팅방 내부: 메시지 송수신·읽음 처리 등 양방향 통신

- 채팅방 외부: 새 메시지, 목록 업데이트 등 전역 단방향 알림

# 설계 개요
**역할 분리**

- WebSocket: 채팅방 내부 양방향 통신(메시지 송수신, 입장/퇴장, 읽음 처리)

- SSE: 전역 단방향 알림(새 메시지 도착, 채팅방 목록 업데이트, 읽음 상태 반영)

**연결 정책**

- WebSocket: 채팅방 입장 시에만 연결(Socket.IO 기반)

- SSE: 로그인 시 항상 연결 유지(EventSource 기반)

- 다중 탭: 탭별로 독립적인 SSE 연결, WebSocket은 필요 시에만 연결

# 실제 구현
**서버 측(WebSocket → 방내 브로드캐스트 + SSE 알림)**
```typescript
// socket/src/chat/chat.gateway.ts
@WebSocketGateway({ namespace: '/', cors: { origin: [/^http:\/\/localhost:\d+$/, 'https://wheretoput.store'], credentials: true }})
export class ChatGateway {
  @WebSocketServer() server: Server;

  @SubscribeMessage('send')
  async onSend(@MessageBody() body: SendPayload, @ConnectedSocket() socket: Socket) {
    const userId = socket.data?.userId;
    const saved = await this.prisma.chat_messages.create({ data: { chat_room_id: body.roomId, user_id: userId, content: body.content } });

    this.server.to(body.roomId).emit('message', { id: saved.id, roomId: body.roomId, senderId: userId, content: body.content, createdAt: new Date().toISOString() });

    await fetch(`${process.env.EC2_HOST_NEXT}/api/chat/sse/notify`, {
      method: 'POST', headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ type: 'room_update', roomId: body.roomId, message: body.content, lastMessageAt: new Date().toISOString(), lastMessageSenderId: userId })
    }).catch(() => {});
  }
}
```
**서버 측(SSE 엔드포인트)**
```typescript
// next/app/api/chat/sse/route.ts
global.__chatConns ??= new Map<string, ReadableStreamDefaultController[]>();
export async function GET() {
  const userId = (await auth())?.user?.id; if (!userId) return new Response('Unauthorized', { status: 401 });
  const enc = new TextEncoder();
  const stream = new ReadableStream({
    start(c) {
      (global.__chatConns.get(userId) ?? global.__chatConns.set(userId, []).get(userId)!).push(c);
      c.enqueue(enc.encode(`data: ${JSON.stringify({ type:'connected', ts: Date.now() })}\n\n`));
      const iv = setInterval(() => c.enqueue(enc.encode(`data: ${JSON.stringify({ type:'keep-alive', ts: Date.now() })}\n\n`)), 30_000);
    }
  });
  return new Response(stream, { headers: { 'Content-Type': 'text/event-stream', 'Cache-Control': 'no-cache', 'Connection': 'keep-alive', 'X-Accel-Buffering':'no' }});
}
export function broadcastToChatUsers(data: ChatSSEMessage) {
  const enc = new TextEncoder(); for (const [, list] of global.__chatConns) for (const c of list) c.enqueue(enc.encode(`data: ${JSON.stringify(data)}\n\n`));
}

```
**클라이언트(SSE 훅)**
```typescript
// useChatSSE.ts
export const useChatSSE = ({ enabled, onRoomUpdate }: UseChatSSEOptions) => {
  const ref = useRef<EventSource | null>(null), tries = useRef(0);
  const connect = useCallback(() => {
    if (!enabled) return; ref.current?.close();
    const es = new EventSource('/api/chat/sse'); ref.current = es; tries.current = 0;
    es.onmessage = e => { const d = JSON.parse(e.data); if (d.type === 'room_update') onRoomUpdate?.(d.roomId, d); };
    es.onerror = () => { const delay = Math.min(1000 * 2 ** tries.current++, 30000); setTimeout(connect, delay); };
  }, [enabled, onRoomUpdate]);
  useEffect(() => { enabled ? connect() : ref.current?.close(); return () => ref.current?.close(); }, [enabled, connect]);
};

```


# 달성한 개선사항
**1. 통신 구조 개선**

- 역할별 분리: WebSocket(양방향) + SSE(단방향) 역할로 분리

- 안정적 연결: 각 통신 방식별 독립적인 재연결 메커니즘

- 다중 탭 지원: SSE를 통한 탭별 독립적 알림 수신

**2. 사용자 경험 향상**

- 전역 알림: 채팅방 외부에서도 SSE를 통한 실시간 알림

- 연결 안정성: 30초 keep-alive와 지수 백오프 자동 재연결

- 즉시성: WebSocket을 통한 채팅방 내 즉시 메시지 전달

**3. 확장성 개선**

- 독립적 상태 관리: WebSocket과 SSE의 분리된 연결 상태 추적

- 에러 처리 강화: 각 통신 방식별 개별 에러 핸들링

- 유연한 구조: 필요에 따른 선택적 연결(채팅방 입장 시에만 WebSocket)

# 기술적 세부사항
**메시지 플로우**

1. 사용자 A 메시지 전송 → WebSocket을 통해 채팅방 참가자들에게 즉시 전달

2. 동시에 SSE를 통해 모든 사용자에게 채팅방 목록 업데이트 알림

3. 채팅방 외부 사용자들도 새 메시지 알림 수신

**연결 수명 주기**

- 로그인 → SSE 연결(전역 알림용)

- 채팅방 입장 → WebSocket 연결(실시간 채팅용)

- 채팅방 퇴장 → WebSocket 해제

- 로그아웃 → SSE 해제

**핵심 아키텍처 특징**

- 이벤트 기반 통신: 상태 변경 시에만 데이터 전송

- 실시간 양방향: WebSocket으로 채팅방 내 즉시 상호작용

- 실시간 단방향: SSE로 전역 알림 및 상태 동기화

- 연결 복원력: 네트워크 장애 시 자동 재연결 보장

이 구조를 통해 실시간 통신의 안정성과 사용자 경험을 크게 개선했으며, 채팅방 내외부에서 모두 원활한 알림 시스템을 구축할 수 있었습니다.
