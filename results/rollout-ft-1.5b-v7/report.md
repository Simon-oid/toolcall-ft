# rollout-ft-1.5b-v7

model: Qwen/Qwen2.5-1.5B-Instruct · gguf: ft-1.5b-v7-q8_0.gguf · decoding: free, greedy · llama.cpp: b1-a4d4f2f · commit: v0.1.0-51-gb328236 · date: 2026-12-03 · episodes: 228 · max detours: 3

| split | episodes | teacher-forced right | right, own history | right after a detour | TF right, closed loop not | closed loop right, TF not |
|---|---|---|---|---|---|---|
| test_hand9 | 48 | 0.58 | 0.60 | 0.02 | 0 | 2 |
| mt8_test_ood | 180 | 0.17 | 0.17 | 0.00 | 2 | 3 |

Why the failed episodes stopped:

- test_hand9: replied where a call was due 5; wrong fs_read call, answer unknown 5; wrong fs_list call, answer unknown 3; wrong crag_search call, answer unknown 3; wrong fs_write call, answer unknown 1; final reply without the fact 1
- mt8_test_ood: replied where a call was due 105; final reply without the fact 22; wrong fs_list call, answer unknown 11; wrong crag_search call, answer unknown 6; wrong fs_read call, answer unknown 5
