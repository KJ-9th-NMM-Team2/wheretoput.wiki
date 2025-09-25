# 히스토리 (`Redo`/ `Undo` ) 기능 구현

<img width="548" height="155" alt="트러블슈팅" src="https://github.com/user-attachments/assets/d69b5399-f9f7-4f5e-b71d-8919ecf59f87" />


### 트러블슈팅 #1
- 문제 상황 : 가구 이동(드래그)시 매 프레임마다 히스토리가 과다하게 저장

- 문제 해결 : 
  1. 드래그가 완료 되었을 때만 히스토리에 추가하는 Debounce (1초) 로직 추가 
  2. 연속 조작을 하나의 히스토리로 그룹화
  3. 가구 상태 변화가 "없었을 때만" 히스토리에 추가 ->  불필요한 히스토리 저장 방지

### 트러블슈팅 #2

- 문제 상황 : 슬라이더 버튼으로 가구 크기 / 높이 / 회전 각도 조절시 , 히스토리가 부정확하게 저장되어 사용자 경험 저하

- 문제 해결 : 기존의 `"슬라이더 버튼 위치가 일정 시간 움직이지 않을 때"` 를 기준으로 히스토리를 생성하는 로직에서
`"사용자의 마우스 클릭이 해제됐을때"` 히스토리에 추가하는 로직으로 변경

```
Before - 슬라이더 버튼이 일정 시간동안 움직이지 않을 때
After - 사용자의 마우스 클릭이 해제됐을 때 
```

### 트러블슈팅 #3

문제 상황: 짧은 시간 내에 여러개의 가구를 조작했을때 단 하나의 가구 조작만 히스토리에 저장

문제 해결:
- 문제의 원인은  Debounce 타이머가 전역적으로 공유되고 있었기 때문에 문제 발생 
- 따라서 각 가구별로 독립적인 디바운스 타이머를 사용

---

## 실제 코드 적용

### 1. 가구 상태 변화가 "있었을 때만" 히스토리에 추가

`useHistoryDrag.ts` : line 63 ~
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

### 2. 가구 별 독립적인 디바운싱 (1초)

`useHistoryDrag.ts` : line 30~
```jsx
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

### 3. 연속 조작의 그룹화
- 이동/회전/스케일이 각각 독립적으로 디바운싱 처리
- 같은 가구의 연속된 조작은 마지막 조작만 히스토리에 기록
- 여러 가구 동시 조작 시에도 각각 독립적으로 처리