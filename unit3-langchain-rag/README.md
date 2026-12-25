# 단원 3: create_agent와 RAG

## 노트북
| 파일 | 내용 |
|---|---|
| create_agent.ipynb | 단원 2 에이전트를 create_agent로 재작성, 사람 승인 middleware |
| structured_output.ipynb | Pydantic 스키마로 judge 점수 받기 |
| deep_agent.ipynb | Deep Agents 기본 툴과 가상 파일 확인 |
| rag.ipynb | 문서 분할, 검색 비교, RAG chain / agent (실행 전 code-eval-정리.md를 /content/에 올릴 것) |

## 확인문제
**Q3-1. create_agent가 자동으로 만드는 것**
모델 호출·툴 실행·분기로 된 루프, 실행 안에서 메시지 쌓기, 툴 설명서 변환과 인자 검사.
중복 호출 검사, 실용적인 반복 제한, 사람 승인, 대화를 넘는 기억은 직접 붙인다.

**Q3-2. chunk_overlap이 0이면**
경계에 걸린 내용이 두 청크로 갈라져 어느 쪽에도 온전히 남지 않는다.
overlap이 있어도 멀리 있는 절 제목이나 표 머리글은 지키지 못한다.

**Q3-3. 인사에도 매번 검색하는 것**
chain의 단점이다. 대신 검색을 빠뜨리지 않는다. agent는 필요한 검색을 건너뛸 수 있다.

**Q3-4. 검색 문서 안의 지시문**
간접 prompt injection. 모델이 명령으로 받아들이면 답이 조작된다.
자료를 태그로 구분하고, 자료 속 지시는 따르지 말라고 적는다. 보장은 아니므로 툴 권한 제한과 사람 승인을 함께 쓴다.

**Q3-5. 출처 출력**
metadata에 파일명을 넣고 절 이름과 함께 출력했다. md 파일이라 페이지 대신 절 이름을 쓴다.

## 헷갈린 점
- 구조화 출력은 형식만 보장한다. 점수가 맞는지는 별개다.
- metadata는 기본 임베딩에 들어가지 않는다.
- "자료에 없음"은 문서에 없다는 뜻이 아니라 검색된 조각에 없다는 뜻이다.
- 출처가 붙어도 그 문장이 원문에 있다는 보장은 없다.
- create_agent와 Deep Agents의 recursion_limit은 둘 다 9999였다.
