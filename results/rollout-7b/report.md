# rollout-7b

model: Qwen/Qwen2.5-7B-Instruct · gguf: qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf · decoding: free, greedy · llama.cpp: b1-a4d4f2f · commit: v0.1.0-51-gb328236 · date: 2026-12-03 · episodes: 228 · max detours: 3

| split | episodes | teacher-forced right | right, own history | right after a detour | TF right, closed loop not | closed loop right, TF not |
|---|---|---|---|---|---|---|
| test_hand9 | 48 | 0.29 | 0.29 | 0.00 | 0 | 0 |
| mt8_test_ood | 180 | 0.16 | 0.14 | 0.00 | 8 | 5 |

Why the failed episodes stopped:

- test_hand9: wrong crag_search call, answer unknown 10; wrong fs_read call, answer unknown 10; replied where a call was due 5; wrong fs_stat call, answer unknown 5; wrong fs_list call, answer unknown 2; wrong crag_stats call, answer unknown 1; wrong fs_write call, answer unknown 1
- mt8_test_ood: replied where a call was due 113; final reply without the fact 23; wrong crag_search call, answer unknown 9; wrong fs_list call, answer unknown 4; wrong crag_stats call, answer unknown 4; wrong fs_stat call, answer unknown 1
