# Muse Glimmer 1.5 — 교차 확인
> 제공자: Meta · 모델 ID: `meta-models/Muse-Glimmer-1.5-30B` · 기준일: 2026-12-23 · 근거 표기: [확인]·[부분]·[미확인] (정의는 docs/README.md의 근거 수준)

> 사람이 읽는 조사 기록이다. LLM 컨텍스트에 넣지 않는다.
> 컨텍스트용 지침: [`md/10-muse/muse-glimmer-1.5/AGENTS.md`](../../../md/10-muse/muse-glimmer-1.5/AGENTS.md)

| 항목 | 값 | 상태 | 확인한 곳 |
|---|---|---|---|
| 모델 ID | meta-models/Muse-Glimmer-1.5-30B | [확인] | 모델 카드 |
| 구조 | 약 29.6B 밀집 모델과 약 1.8B 지각 인코더, 52층 | [확인] | 모델 카드 |
| 컨텍스트 | 1M 이상 | [확인] | 모델 카드 |
| 지식 컷오프 | 2026-02-28 | [확인] | 모델 카드 |
| 라이선스 | Apache 2.0 (별도 사용 정책) | [확인] | 모델 카드 |
| 입력 / 출력 | 텍스트·이미지·영상 / 텍스트 (음성 미지원) | [확인] | 모델 카드 |
| 권장 샘플링 | temperature 1.0, top_p 0.95, top_k 64 | [확인] | 모델 카드 |
| 추론 | low~xhigh, 기본 xhigh. 코딩·에이전트는 high 이상 권장 | [확인] | 모델 카드 |
| 런타임 | 상류 엔진 미지원, 공급사 `muse-inference`. NVFP4·INT4 양자화 | [확인] | 모델 카드 |

## 출처
- [모델 카드](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/README.md)
