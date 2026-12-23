# Gemini Helium — 개요·사양
> 제공자: Google · 모델 ID: `gemini-helium` · 기준일: 2026-12-23 · 근거 표기: [확인]·[부분]·[미확인] (정의는 docs/README.md의 근거 수준)

> 사람이 읽는 조사 기록이다. LLM 컨텍스트에 넣지 않는다.
> 컨텍스트용 지침: [`md/03-gemini/gemini-helium/GEMINI.md`](../../../md/03-gemini/gemini-helium/GEMINI.md)

- API ID: `gemini-helium` (날짜 없는 안정 ID) [확인]
- 입력 / 출력: 텍스트·이미지·영상·음성·문서 / 텍스트 [확인]
- 컨텍스트: 1,048,576 (입력·생각·출력 공유) [확인]
- 최대 출력: API 기본 65,536, 백그라운드 1,048,576. 모델 카드는 128K로 적어 상충 [확인]
- 지식 컷오프: 2026-03 [확인]
- 가격: 입력 $1.50 / 출력 $7.50 (생각 토큰 포함), 암묵 캐시 $0.075 [확인]
- 생각 단계: minimal·low·medium·high(기본)·xhigh [확인]
- 제약: temperature·top_p 무시 또는 400, top_k 400(Interactions API), 명시 캐시·이미지 생성·Live API 미지원 [확인]
