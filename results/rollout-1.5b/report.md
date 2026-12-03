# rollout-1.5b

model: Qwen/Qwen2.5-1.5B-Instruct · gguf: qwen2.5-1.5b-instruct-q8_0.gguf · decoding: free, greedy · llama.cpp: b1-a4d4f2f · commit: v0.1.0-51-g3c216b3 · date: 2026-12-03 · episodes: 228 · max detours: 3

| split | episodes | teacher-forced right | right, own history | right after a detour | TF right, closed loop not | closed loop right, TF not |
|---|---|---|---|---|---|---|
| test_hand9 | 48 | 0.21 | 0.19 | 0.00 | 1 | 0 |
| mt8_test_ood | 180 | 0.07 | 0.06 | 0.01 | 2 | 2 |

Why the failed episodes stopped:

- test_hand9: replied where a call was due 17; wrong crag_search call, answer unknown 7; wrong fs_read call, answer unknown 6; wrong fs_list call, answer unknown 4; wrong fs_write call, answer unknown 3; wrong fs_stat call, answer unknown 2
- mt8_test_ood: replied where a call was due 126; final reply without the fact 27; wrong fs_list call, answer unknown 8; wrong crag_search call, answer unknown 5; wrong fs_stat call, answer unknown 1
