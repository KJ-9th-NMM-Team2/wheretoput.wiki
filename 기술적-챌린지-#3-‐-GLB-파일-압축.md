## GLB 파일 압축
- gltf-transform 라이브러리를 활용한 종합적 3D 모델 최적화 시스템

---

### 압축 최적화 전략
1. 텍스처 압축: PNG → WebP 변환
```typescript
textureCompress({
  encoder: sharp,
  targetFormat: "webp",
  quality: 80,
  effort: 4,
  resize: [1024, 1024, { fit: "inside" }],
})
```
- WebP 포맷으로 변환하여 무손실 압축 대비 25-35% 용량 절약
- 1024x1024 해상도로 리사이징하여 불필요한 고해상도 제거

2. DRACO 메시 압축
```typescript
draco({
  quantizePosition: 16,    // 위치 정보 양자화
  quantizeNormal: 12,      // 법선 벡터 압축
  quantizeTexcoord: 10,    // UV 좌표 압축
  quantizeColor: 8,        // 색상 정보 압축
  encodeSpeed: 5,          // 최대 압축률 우선
  decodeSpeed: 10,         // 빠른 디코딩 속도
})
```
3. 기하학적 최적화
- weld(): 중복 버텍스 병합으로 메시 단순화
- dedup(): 중복 리소스 제거
- prune(): 사용되지 않는 노드/재질 정리

---

### 트러블슈팅 #1: DRACO WASM 모듈 경로 문제
문제 상황:
- 로컬 개발환경과 배포환경 간 DRACO WASM 파일 경로 불일치
- node_modules/draco3d/ 경로가 배포 시 접근 불가능한 경우 발생
- 결과적으로 압축 프로세스 전체 실패

해결 방법:
```typescript
// 배포 환경 호환을 위한 경로 우선순위 설정
const decoderWasmCandidate = path.join(process.cwd(), "public/draco/draco_decoder.wasm");
const decoderWasmExists = await fs.pathExists(decoderWasmCandidate);
const decoderWasmPath = decoderWasmExists
  ? decoderWasmCandidate
  : path.join(process.cwd(), "node_modules/draco3d/draco_decoder.wasm");
```
기술적 해결책:
- public/draco/ 디렉토리에 WASM 파일을 우선 배치
- 존재하지 않을 경우 node_modules 경로로 폴백
- 정적 파일 서빙을 통한 배포 환경 안정성 확보


### 트러블슈팅 #2: 압축률 측정 및 모니터링
구현된 해결책:
```typescript
const originalStats = await fs.stat(inputPath);
// ... 압축 처리 ...
const compressedStats = await fs.stat(outputPath);
const compressionRatio = (
  ((originalStats.size - compressedStats.size) / originalStats.size) * 100
).toFixed(1);
```

모니터링 정보:
- 원본 파일 크기 vs 압축 후 크기 비교
- 압축률 백분율 계산
- 실시간 로그를 통한 압축 진행 상황 추적

성능 지표: 일반적으로 60-80% 압축률 달성 가능 (텍스처 + DRACO 조합)

<img width="400" height="150" alt="Screenshot 2025-09-19 at 10 03 36 PM" src="https://github.com/user-attachments/assets/976af484-589d-4f0c-a2a9-ea3d1e2b908f" />
