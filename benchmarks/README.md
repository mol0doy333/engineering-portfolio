# Performance and Validation

[Portfolio](../README.md) · [LEMYS OS](../projects/lemys-os/README.md) · [SingleSpace](../projects/singlespace/README.md)

## LEMYS OS

| Check | Observed result |
| --- | --- |
| First knowledge-base question on PC | **15.515–16.937 s** in two baseline runs and **7.734 s** after the change |
| Two ordinary dialogue prompts on Jetson | **9.79 → 6.64 s** and **5.68 → 4.21 s** from text submission to the first PCM window crossing the audio threshold |
| Spoken feedback in one typed RAG trial on the robot | Room recording estimated a cue at **1.43 s** and substantive speech at **7.96 s** |
| Physical Unitree G1 validation | **2** live sessions exercised the on-robot conversation path |
| Knowledge-base inventory | **391** documents confirmed during deployment |
| Software regression run | **5,019** pytest cases passed and **4** were skipped in a recorded run on November 26, 2026 |

**PC measurement.** The clock starts with ready text and stops at estimated playback onset, derived from generated PCM and a simulated audio sink. The models were already warm. The path covers retrieval, response generation, and synthesis. Speech recognition, voice activity detection, and physical speaker playback are outside the timing boundary. The result applies to the tested question on that PC.

**Hardware validation.** The physical sessions used the robot's integrated devices. A separate Jetson benchmark fed text and recorded audio through the voice service. The two-prompt Jetson comparison used a simulated audio sink. In the room trial, the cue and substantive answer were recorded as separate events from a single typed question. The room trial measures when each sound was heard.

See the [LEMYS OS case study](../projects/lemys-os/README.md) for the voice pipeline and latency comparison.

## SingleSpace

| Check | Test scope | Observed result |
| --- | --- | --- |
| Document collaboration | 10 test accounts edited separate passages in one document | Every client received all 10 changes, and the saved document contained all 10 |
| Spreadsheet collaboration | 10 accounts edited separate cells in one workbook | Every client showed the expected sum, and the saved workbook was checked through the API |
| Chat delivery | 20 accounts each sent one message to a group in an isolated test environment | **380 of 380** expected recipient deliveries, **0 duplicates**, **390 ms p95** |
| Group calling | Five browsers in a LiveKit session with virtual microphones and cameras | All five received audio and video from the other four; media continued after one participant left |
| File workflows | 100 test accounts completed an isolated mixed-workload run with a separate database and RAM-backed file storage | All 100 completed their workflows. The setup measured application behavior under concurrency |

The chat burst counts one expected delivery per other account for each message: 20 × 19. The file workflow run used memory-backed storage, so disk throughput and production storage capacity fall outside its scope.

See the [SingleSpace case study](../projects/singlespace/README.md) for design and deployment details.
