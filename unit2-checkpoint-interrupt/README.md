# 단원 2: checkpoint와 interrupt

## 노트북
- `memory.ipynb`: checkpointer + thread_id로 대화 이어가기, 메시지 자르기·요약
- `interrupt.ipynb`: interrupt로 툴 실행 전 승인·거부·경로 수정, SQLite 저장(Q2-5), get_state_history로 다시 실행

## 헷갈렸던 점
1. `invoke`의 입력도 reducer 규칙대로 State에 합쳐진다.
   `step_count`, `last_call`은 질문마다 입력에서 초기화하고, `summary`는 넣지 않는다(넣으면 저장된 요약이 덮어써짐).
2. `interrupt()` 앞에 실행 코드를 두지 않는다.
   재개하면 노드가 맨 처음부터 다시 실행되므로, 앞에 둔 코드는 묻기 전에 실행되고 재개할 때 또 실행된다.
3. 툴 결과에 "사용자가 경로를 바꿈" 같은 설명을 덧붙이면 모델이 인젝션으로 보고 무시한다.
   모델에게 알릴 사실은 툴 결과에 섞지 말고, 툴 요청 메시지 자체를 같은 id로 고쳐서 기록한다.
4. 과거 시점에서 다시 실행해도 기존 기록은 지워지지 않고 가지가 생긴다(저장본 7개 → 12개).
   비교, 되돌리기, 실제로 일어난 일의 기록을 위해서다.

## 확인문제
- Q2-1. checkpointer 없이 interrupt를 쓰면? → 멈춘 뒤 이어서 실행할 수 없다. 멈춘 순간의 State와 위치를 저장할 곳이 없기 때문. 재개에는 checkpointer와 thread_id가 필요하다.
- Q2-2. interrupt 앞에 "DB에 로그 쓰기"가 있으면? → 재개할 때 노드가 처음부터 다시 실행되어 로그가 2번 쓰인다. 부작용이 있는 코드는 interrupt 뒤에 두거나 별도 노드로 분리한다.
- Q2-3. 노드 안에 `while True: interrupt(...)`를 쓰면? → 재개할 때마다 그동안의 반복이 전부 다시 돌아 실행량이 쌓이고, 반복 횟수가 달라지면 응답 순서가 어긋날 수 있다. interrupt는 노드당 한 번, 오류는 State에 저장하고 조건부 edge로 같은 노드로 돌아간다.
- Q2-4. 사용자 선호를 기억하려면? → store. checkpointer는 thread_id(대화) 단위라 새 대화에서 못 쓴다. 무엇을 언제 저장·조회할지는 노드나 툴로 직접 만든다.
- Q2-5. 껐다 켜도 대화가 이어지게? → InMemorySaver(RAM) 대신 SqliteSaver(디스크). Colab에서는 Drive에 db 파일을 둔다. 세션 재시작 후 같은 thread_id로 이름을 기억하는 것 확인.
