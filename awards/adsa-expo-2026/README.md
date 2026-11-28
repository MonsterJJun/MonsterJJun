# ADSA+ EXPO 2026 — 1st Place

AI & Information Security Ideathon · Team DEF, Yeungnam University · November 27, 2026

## Lightweight Prompt Injection Defense via Token Compression and Multi-Layer Early Detection

Our team proposed a defense architecture for enterprise LLMs that combines learned system-prompt compression with cumulative hidden-state classification and early detection, without a separate guard LLM.

### Preliminary experiments

- **Prompt compression:** On Llama-3.1 8B, a single learned compression token achieved 98.3% style-instruction accuracy versus 96.7% with the original instruction. The original text was not exposed in the reported extraction test.
- **Hidden-state classification:** On WildJailbreak, the all-layer classifier using Qwen2.5-0.5B achieved F1 of 88.62%, compared with 87.00% for the best single layer and 69.90% for Llama Guard 8B, as reported in the final presentation.
- **Scope:** Cumulative classification with early termination is a proposed architecture. These preliminary experiments do not establish end-to-end early-exit performance or universal attack resistance.

### Materials

- [Final Presentation (PPTX)](final-presentation.pptx)
- [Poster (PPTX)](poster.pptx)
