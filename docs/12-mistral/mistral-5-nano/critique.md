# Mistral 5 Nano (Preview) — 비판적 평가·쓸 때와 쓰지 않을 때
> 제공자: Mistral AI · 모델 ID: `mistralai/NemoChonk-Nano-95B-A7B-Preview` · 기준일: 2026-12-23 · 근거 표기: [확인]·[부분]·[미확인] (정의는 docs/README.md의 근거 수준)

> 사람이 읽는 조사 기록이다. LLM 컨텍스트에 넣지 않는다.
> 컨텍스트용 지침: [`md/12-mistral/mistral-5-nano/AGENTS.md`](../../../md/12-mistral/mistral-5-nano/AGENTS.md)

## 평가
- 환각, 지원 외 언어의 성능 저하, 프롬프트 형식 민감성, 학습 이후 정보의 불확실성을 카드가 적었다. [확인]
- 의료·법률 같은 고위험 결정은 사람 검토가 필요하다. [확인]
- 상류 vLLM이 아니라 포크가 필요하다. [확인]
- 컷오프가 없다. [확인]

## 쓸 때와 쓰지 않을 때
- 쓴다: 단일 GPU 로컬·사내 에이전트 시험.
- 피한다: 검토 없는 고위험 결정, 프리뷰 의존 운영.
