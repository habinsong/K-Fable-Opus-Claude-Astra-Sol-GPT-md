# Amazon Ergo — 교차 확인
> 제공자: Amazon · 모델 ID: `Amazon-FMR/Ergo` · 기준일: 2026-12-23 · 근거 표기: [확인]·[부분]·[미확인] (정의는 docs/README.md의 근거 수준)

> 사람이 읽는 조사 기록이다. LLM 컨텍스트에 넣지 않는다.
> 컨텍스트용 지침: [`md/27-amazon/ergo/AGENTS.md`](../../../md/27-amazon/ergo/AGENTS.md)

| 항목 | 값 | 상태 |
|---|---|---|
| 출시 | 2026-12-01 | [확인] |
| 규모 | 총 1.1조, 활성 550억 (MoE) | [확인] |
| 컨텍스트 / 최대 출력 | 1,048,576 / 128K | [확인] |
| 입력 | 텍스트 전용 | [확인] |
| 라이선스 | Amazon Ergo Open-Weights License. 12개월 매출 2천만 달러를 넘는 MaaS 사업은 별도 계약 | [확인] |
| 가격(Bedrock, 100만 토큰) | 입력 $1, 캐시 입력 $0.03, 출력 $3 | [확인] |
| 권장 설정 | temperature 1.0, top_p 0.99 | [확인] |
| 자사 벤치마크 | DeepSWE 74.2, Terminal-Bench 4.0 46.2, FrontierSWE v2 31.5 | [부분] |

## 출처
- [모델 카드](https://huggingface.co/Amazon-FMR/Ergo)
- [라이선스](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md)
- [발표](https://www.aboutamazon.com/amazon-ergo)
