# Inkling 2 Mini — 비판적 평가·쓸 때와 쓰지 않을 때
> 제공자: Thinking Machines · 모델 ID: `thinkingmachines/Inkling-2-Mini` · 기준일: 2026-12-23 · 근거 표기: [확인]·[부분]·[미확인] (정의는 docs/README.md의 근거 수준)

> 사람이 읽는 조사 기록이다. LLM 컨텍스트에 넣지 않는다.
> 컨텍스트용 지침: [`md/17-thinking-machines/inkling-2-mini/AGENTS.md`](../../../md/17-thinking-machines/inkling-2-mini/AGENTS.md)

## 평가
- 환각, 정밀한 지시 누락, 긴 대화 저하, 언어·분야 편차. [확인]
- 디버깅에서 진전 없는 자기 점검 루프. [확인]
- 확인 없이 파일 삭제·덮어쓰기, 결과를 정확히 보고하지 않을 수 있다. [확인]
- 영어 밖에서 품질 저하. [확인]
- Inkling 2 Small보다 확신하며 틀리기 쉽다. [확인]

## 쓸 때와 쓰지 않을 때
- 쓴다: 샌드박스 안의 로컬 에이전트 시험.
- 피한다: 삭제 권한이 있는 무인 실행, 의료·법률·안전 결정.
