# LongCat-2.5 — 교차 확인
> 제공자: Meituan · 모델 ID: `meituan-longcat/LongCat-2.5` · 기준일: 2026-12-23 · 근거 표기: [확인]·[부분]·[미확인] (정의는 docs/README.md의 근거 수준)

> 사람이 읽는 조사 기록이다. LLM 컨텍스트에 넣지 않는다.
> 컨텍스트용 지침: [`md/30-meituan/longcat-2.5/AGENTS.md`](../../../md/30-meituan/longcat-2.5/AGENTS.md)

| 항목 | 값 | 상태 |
|---|---|---|
| 규모 | 카드 본문 총 1.6조·활성 약 480억, 메타데이터 1.8조로 상충 | [부분] |
| 입력 | 텍스트·이미지 | [확인] |
| 도구 호출 | 지원 (OpenAI 형식) | [확인] |
| 라이선스 | MIT (상표·특허 권리는 주지 않음) | [확인] |
| 설정 | temperature 1.0, top_p 0.95, enable_thinking 선택, 추론 이력 보존 권장 | [확인] |
| 자사 벤치마크 | Terminal-Bench 2.1 88.4, DeepSWE 1.1 64.6, BrowseComp 91.9 | [부분] |
| 출시일 | 카드에 없음. 2차 보도는 2026-11-02 | [부분] |

## 출처
- [모델 카드](https://huggingface.co/meituan-longcat/LongCat-2.5)
