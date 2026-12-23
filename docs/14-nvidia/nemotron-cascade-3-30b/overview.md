# Nemotron-Labs Cascade-3 30B A3B — 개요·사양
> 제공자: NVIDIA · 모델 ID: `nvidia/Nemotron-Labs-Cascade-3-30B-A3B` · 기준일: 2026-12-23 · 근거 표기: [확인]·[부분]·[미확인] (정의는 docs/README.md의 근거 수준)

> 사람이 읽는 조사 기록이다. LLM 컨텍스트에 넣지 않는다.
> 컨텍스트용 지침: [`md/14-nvidia/nemotron-cascade-3-30b/AGENTS.md`](../../../md/14-nvidia/nemotron-cascade-3-30b/AGENTS.md)

- 모델 ID: nvidia/Nemotron-Labs-Cascade-3-30B-A3B [확인]
- 규모: 총 약 30B, 활성 약 3B, Mamba·MoE·어텐션 혼합 52층 [확인]
- 컨텍스트: 1,048,576 (설정 한도) [확인]
- 라이선스: OpenMDW-1.1 [확인]
- 입력: 텍스트 [확인]
- 샘플링: temperature 1.0, top_p 0.95 [확인]
- 런타임: vLLM 0.25.1 이상, `--tool-call-parser qwen3_coder`, `--reasoning-parser nano_v3` [확인]
- 지원 하네스: mini-swe-agent, Claude Code, OpenCode, OpenHands [확인]
- 기반: Nemotron-3-Nano-30B-A3B-Base를 Cascade RL로 후학습 [확인]
