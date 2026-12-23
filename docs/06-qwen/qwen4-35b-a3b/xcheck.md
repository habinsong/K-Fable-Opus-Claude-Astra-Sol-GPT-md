# Qwen4-35B-A3B — 교차 확인
> 제공자: Alibaba · 모델 ID: `Qwen/Qwen4-35B-A3B` · 기준일: 2026-12-23 · 근거 표기: [확인]·[부분]·[미확인] (정의는 docs/README.md의 근거 수준)

> 사람이 읽는 조사 기록이다. LLM 컨텍스트에 넣지 않는다.
> 컨텍스트용 지침: [`md/06-qwen/qwen4-35b-a3b/AGENTS.md`](../../../md/06-qwen/qwen4-35b-a3b/AGENTS.md)

| 항목 | 값 | 상태 | 확인한 곳 |
|---|---|---|---|
| 모델 ID | Qwen/Qwen4-35B-A3B (Qwen Cloud `qwen4-35b-a3b`) | [확인] | 모델 카드 |
| 구조 | 총 35B, 활성 3B, 40층, 전문가 256(8+1) | [확인] | 모델 카드 |
| 컨텍스트 | 1,048,576 | [확인] | 모델 카드 |
| 권장 출력 분할 | 생각 262,144, 답 131,072 | [확인] | 모델 카드 |
| 라이선스 | Apache-2.0 | [확인] | 모델 카드 |
| 입력 | 텍스트·이미지, 영상은 vLLM 예시 | [확인] | 모델 카드 |
| 지식 컷오프 | 기재 없음 | [확인] | 모델 카드 |
| 권장 샘플링 | 생각 모드 T 1.0, top_p 0.95, top_k 20 / 비생각 T 0.7, top_p 0.80, presence 1.5 | [확인] | 모델 카드 |
| 런타임 | vLLM·SGLang·TokenSpeed 권장, 참조 구현은 trust_remote_code와 tiktoken 필요 | [확인] | 모델 카드 |

## 출처
- [모델 카드](https://huggingface.co/Qwen/Qwen4-35B-A3B/raw/main/README.md)
