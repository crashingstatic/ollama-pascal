# Uncommitted work recovered from tv-down (2026-11-29)

These were uncommitted working-tree changes on tv-down, captured verbatim
with `git diff --binary`. They're not applied to this tree because they
belong to other checkouts:

- `prebonsai-uncommitted.patch`: `F:\devtools\ollama-src-prebonsai`, base
  upstream ollama `b79067b0db7417f20108363bc22adb97f35c966a`. Pascal build
  tweaks: real sm_60/61 SASS in the cuda_v12 preset, plus an
  `OLLAMA_CUDA_ARCHITECTURES` override in `scripts/build_windows.ps1`.
- `llama-cpp-pinned-uncommitted.patch`: `F:\devtools\llama-cpp-pinned`,
  base PrismML-Eng/llama.cpp `04b3ef38b569397662ee389b2bfec2adfe844734`.
  Ollama's llama/compat hooks applied to the prism fork, plus a Metal-only
  Laguna MoE overflow workaround.

The `model/renderers/gemma4.go` change in this commit was uncommitted in
`F:\devtools\ollama-src` on top of `bonsai-ternary-port`.
