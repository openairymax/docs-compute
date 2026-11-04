# AMCS Design Documentation (Public)

Public design documentation for the **Airymax Compute Stack (AMCS)** —
`amcs`, the integration and supervision layer on top of llama.cpp/ggml
for x86_64, aarch64, and riscv64.

Contents planned here:

- Architecture decision records (ADRs)
- Backend plugin interface specification (ggml dynamic backends)
- Capability levels L0–L3: definitions and acceptance criteria
- Task-level evaluation harness methodology (TTFT, recovery rate, QoS isolation)
- Chip vendor onboarding guide (backend + CI template)

Status: bootstrap — documents land as they are finalized.
Internal engineering working notes are kept in a separate private repository.

Main project: [openairymax/compute](https://atomgit.com/openairymax/compute)
