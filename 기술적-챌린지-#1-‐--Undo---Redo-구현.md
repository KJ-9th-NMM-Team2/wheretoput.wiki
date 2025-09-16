## 히스토리 (Redo/Undo) 기능 구현

-  드래그 시 히스토리가 과다 저장 문제 → 드래그가 완료 되었을 때만 히스토리에 추가하는 Debounce (1초) 방식으로 해결 

-  연속 조작을 하나의 히스토리로 그룹화

---

### 트러블슈팅 #1

- (before) :슬라이더 버튼이 일정 시간동안 움직이지 않을 때
    
     - "슬라이더 버튼 위치가 일정 시간 움직이지 않을 때"를 기준으로 히스토리를 처리하였는데, 이렇게하면 
 부정확한 히스토리 생성 → 사용자 경험 저하
    
- (after) : 사용자의 마우스 클릭이 해제됐을 때 히스토리 저장하는 로직으로 수정

---

### 트러블슈팅 #2

문제 상황:

1. 가구 X 드래그 완료 → 1초 디바운스 타이머 시작
2. 0.5초 후 가구 Y 드래그 완료 → 가구 X의 타이머가 취소됨, 가구 Y의 타이머가 새로 시작
3. 결과: 가구 X의 히스토리는 기록되지 않고, 가구 Y의 히스토리만 기록

문제의 원인:
디바운스 타이머가 전역적으로 공유되고 있기때문

문제 해결:
각 가구별로 독립적인 디바운스 타이머를 사용

---

## 실제 코드 적용

문제점 :

- 가구 위치 이동 시 드래그 중 매 프레임마다 히스토리가 과다 저장되는 성능 문제

구현된 해결책:

- 드래그 완료 시점에만 히스토리 저장
- 드래그가 실제로 끝났을 때만 실행

```jsx
// useHistoryDrag.ts:63-107
const endDragMove = useCallback((furnitureId: string, finalPosition: Position) => {
```

```jsx

if (dragState.isDragging && dragState.furnitureId === furnitureId) {
// 변화가 있었는지 검사
const hasChanged = (
dragState.startPosition.x !== finalPosition.x ||
dragState.startPosition.y !== finalPosition.y ||
dragState.startPosition.z !== finalPosition.z
);
if (hasChanged) {
    addHistoryWithDelay(furnitureId, {
      type: ActionType.FURNITURE_MOVE,
      data: actionData
    });
  }
}}, [addHistoryWithDelay]);
```

### 가구별 독립적인 1초 디바운싱

```jsx
// useHistoryDrag.ts:30-44
const addHistoryWithDelay = useCallback((furnitureId: string, action) => {
// 해당 가구의 기존 타이머 클리어
if (timersRef.current[furnitureId]) {
clearTimeout(timersRef.current[furnitureId]);
}

// 새 타이머 설정 (1초 디바운싱)
timersRef.current[furnitureId] = setTimeout(() => {
  addAction(action);
  delete timersRef.current[furnitureId];
}, debounceDelay); // 기본값 1000ms
}, [addAction, debounceDelay]);
```

### 연속 조작의 그룹화
- 이동/회전/스케일이 각각 독립적으로 디바운싱 처리
- 같은 가구의 연속된 조작은 마지막 조작만 히스토리에 기록
- 여러 가구 동시 조작 시에도 각각 독립적으로 처리


### 변화 감지를 통한 불필요한 히스토리 방지

```jsx
// 실제 위치 변화가 있었을 때만 히스토리 저장
const hasChanged = (
dragState.startPosition.x !== finalPosition.x ||
dragState.startPosition.y !== finalPosition.y ||
dragState.startPosition.z !== finalPosition.z
);
```