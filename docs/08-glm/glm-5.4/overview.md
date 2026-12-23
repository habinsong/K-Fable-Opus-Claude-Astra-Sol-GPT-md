# GLM-5.4 — 개요·사양
> 제공자: Z.ai · 모델 ID: `glm-5.4` · 기준일: 2026-12-23 · 근거 표기: [확인]·[부분]·[미확인] (정의는 docs/README.md의 근거 수준)

> 사람이 읽는 조사 기록이다. LLM 컨텍스트에 넣지 않는다.
> 컨텍스트용 지침: [`md/08-glm/glm-5.4/AGENTS.md`](../../../md/08-glm/glm-5.4/AGENTS.md)

- API ID: `glm-5.4` [확인]
- 가격: 입력 $1.4, 캐시 $0.26, 출력 $4.4 [확인]
- 컨텍스트 / 최대 출력: 1M / 128K [확인]
- 입력: 영상·이미지·텍스트·파일 [확인]
- 권장 설정: temperature 1, top_p 0.95, `reasoning_effort: max`, thinking은 enabled만, `clear_thinking: false` [확인]
- 구조: GLM-5 기반 28개 층을 두 번 도는 Loop Transformer [확인]
- 컷오프·라이선스: 기재 없음 [확인]
