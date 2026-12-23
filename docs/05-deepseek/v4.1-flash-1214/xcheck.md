# DeepSeek V4.1 Flash 1214 — 교차 확인
> 제공자: DeepSeek · 모델 ID: `deepseek-flash (현재 별칭)` · 기준일: 2026-12-23 · 근거 표기: [확인]·[부분]·[미확인] (정의는 docs/README.md의 근거 수준)

> 사람이 읽는 조사 기록이다. LLM 컨텍스트에 넣지 않는다.
> 컨텍스트용 지침: [`md/05-deepseek/v4.1-flash-1214/AGENTS.md`](../../../md/05-deepseek/v4.1-flash-1214/AGENTS.md)

| 항목 | 값 | 상태 | 확인한 곳 |
|---|---|---|---|
| 출시 | 2026-12-14, `deepseek-flash`로 제공, 가격 변동 없음 | [확인] | API 변경 기록 |
| 가중치 ID | deepseek-ai/DeepSeek-V4.1-Flash-1214, MIT | [확인] | 모델 카드 |
| 컨텍스트 / 권장 출력 | 1M / `max_tokens` 256K 이상 권장 | [확인] | 모델 카드 |
| 입력 | 텍스트·이미지 | [확인] | 모델 카드 |
| 권장 샘플링 | temperature 1.0, top_p 1.0 | [확인] | 모델 카드 |
| 변경 | 병렬 도구 호출, 컴퓨터 사용(하네스 경유), 출력 길이는 이전과 비슷 | [확인] | API 변경 기록 |
| 프롬프트 형식 | `encoding/`의 Python 구현이 정본, Jinja는 참고용 | [확인] | 모델 카드 |

## 출처
- [모델 카드](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/raw/main/README.md)
- [API 변경 기록](https://api-docs.deepseek.com/updates/)
