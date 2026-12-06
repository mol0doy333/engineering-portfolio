# LEMYS OS

**Local AI system for humanoid robotics**

LEMYS OS runs a Russian-language voice assistant on a Unitree G1. It combines on-device speech processing, retrieval from a curated knowledge base, and an operator console for testing and managing the interaction. The tested edge configuration uses an NVIDIA Jetson Orin NX with 16 GB of shared memory, Linux ARM64, and a quantized Qwen3.5 4B model served through Ollama.

[Portfolio](../../README.md) · [Benchmarks](../../benchmarks/README.md) · [Architecture](../../architecture/README.md)

## Dialogue latency on Unitree G1

In a before-and-after test with two ordinary dialogue prompts, time from text submission to the first meaningful audio improved from **9.79 to 6.64 s** and from **5.68 to 4.21 s**. The models ran on the robot's Jetson Orin NX. The test harness simulated playback and stopped the timer at the first PCM window that crossed an audio threshold.

## What the system does

| Area | Implementation and validation |
| --- | --- |
| Voice interaction | GigaAM recognizes Russian speech, Qwen generates the reply, and Qwen3-TTS streams audio. The dialogue controller supports voice interruption and tracks which portions of a reply have played. |
| Knowledge retrieval | The PostgreSQL-backed knowledge base combines full-text and semantic ranking. The controller carries the active subject into follow-up questions and supplies retrieved passages and source references to the response pipeline. LEMYS Studio manages published material and offers a browser-based dialogue test view. |
| Context and memory | The controller keeps short-term dialogue state and can recall approved notes and unfinished topics across visits. A recognized profile can supply preferences that affect how the assistant addresses the person. The operator interface supports review, correction, and deletion. |
| Face matching and access | The local enrollment and recognition flow was exercised in Studio using test images and a temporary database. A current, unambiguous match can select an opted-in profile. The dialogue layer checks permission separately before using its history. Face matching is a personalization signal, with liveness and speaker attribution still to validate in the field. |
| Robot integration | The software integrates the G1's embedded microphone, speaker, and camera. Two physical sessions exposed practical issues with short follow-up questions, speaker selection, and camera framing. |
| Dialogue gestures | A browser prototype in Studio previews greeting and conversational gestures against recorded audio, including cancellation on interruption. This prototype was validated in the browser and awaits validation on the physical robot. |

## Interface preview

Screenshots from a local LEMYS Studio demo with synthetic data.

### Overview

![Full LEMYS Studio home page with navigation, system status, GPU monitoring, and the active demo event](../../media/lemys-home-full.png)

*Full dashboard in a local demo with anonymized tenant branding.*

### Knowledge base

![LEMYS Studio knowledge base with published demonstration documents](../../media/lemys-knowledge.png)

### Event context

![LEMYS Studio event editor with a demonstration agenda and FAQ](../../media/lemys-events.png)

### Testing

![LEMYS Studio testing workspace with dialogue controls and a gesture preview](../../media/lemys-studio.png)

## System architecture

```mermaid
flowchart LR
    Mic["Robot microphone"] --> ASR["Speech detection and GigaAM ASR"]
    ASR --> Dialog["Dialogue controller"]
    Camera["Robot camera"] --> Profile["Local profile matching"]
    Profile --> Dialog
    Store[("PostgreSQL knowledge and consented memory")]
    Studio["LEMYS Studio"] --> Store
    Studio --> Dialog
    Store --> Retrieval["Hybrid passage retrieval"]
    Retrieval --> Dialog
    Store --> Dialog
    Dialog --> LLM["Qwen via Ollama"]
    LLM --> Dialog
    Dialog --> TTS["Qwen3-TTS"]
    TTS --> Speaker["Robot speaker"]
```

### Voice request

```mermaid
sequenceDiagram
    participant U as Visitor
    participant A as Speech recognizer
    participant D as Dialogue controller
    participant K as Knowledge retrieval
    participant L as Local Qwen model
    participant T as Speech synthesis

    U->>A: Speak in Russian
    A->>D: Deliver the recognized utterance
    D->>D: Resolve the active subject and permitted context
    opt Knowledge question
        D->>K: Find relevant published passages
        K-->>D: Return passages and source references
    end
    D->>L: Request a contextual reply
    L-->>D: Return reply text
    D->>T: Queue approved text for speech
    T-->>U: Stream spoken audio
    opt Visitor interrupts
        U->>A: Start a new utterance
        A->>D: Confirm the interruption
        D->>T: Cancel queued speech
    end
```

## Engineering decisions

- **Fit the voice stack within shared edge memory.** The Jetson profile uses a quantized 4B language model and separates CPU speech recognition from GPU inference where the runtime allows. The benchmarked PC and Jetson builds have separate profiles and measurement records.
- **Measure perceived responsiveness separately from completed work.** Turn detection, retrieval, generation, speech buffering, and playback all contribute to how quickly an answer is heard. An early spoken acknowledgement gives feedback on slower queries while the substantive answer continues processing. Retrieval time is measured separately.
- **Keep spoken answers interruptible.** The controller cancels pending speech on a confirmed interruption and accounts for audio playback when updating conversation state. Physical sessions were useful for finding cases involving short speech, echo, and ambiguous speaker selection.
- **Test retrieval and generation independently.** A retrieval hit means the expected source material was found. Compound queries on the Jetson exposed cases where the generated reply omitted one part of the question or added an unsupported restriction despite retrieving the relevant evidence.

## Measured results

| Environment | Measurement | Result |
| --- | --- | ---: |
| PC, warmed models | First knowledge-base question, ready text to estimated playback onset from PCM | **15.52–16.94 s → 7.73 s** |
| PC, warmed models | Readiness-to-talk prompt, same measurement boundary | 6.29–6.65 s → 5.23 s |
| Jetson, on-device WebSocket benchmark | Substantive answer onset across 12 text and prerecorded-audio turns | 2.33–15.44 s |
| Jetson, on-device WebSocket benchmark | Start of a separate acknowledgement in four of those turns | 1.15–2.30 s |
| Jetson, retrieval check | Expected passages found across 12 selected prompts, each queried three times | 12/12 prompts |
| Unitree G1, room recording | One typed knowledge question played through the robot speaker | Cue ≈ 1.43 s, substantive audio ≈ 7.96 s |
| Unitree G1, deployment check | Published knowledge-base documents verified on the deployed system | 391 |
| Unitree G1, field testing | Physical dialogue sessions documented | 2 |

### PC latency before and after

First knowledge-base question. Bars represent approximately one second per block. The baseline range comes from two runs, and the baseline bar shows their midpoint.

```text
Before   ████████████████  15.52–16.94 s
After    ████████           7.73 s
```

The PC comparison starts with ready text and estimates playback onset from PCM audio with a simulated sink. Speech recognition, turn-end detection, and physical playback are outside that interval. The on-device WebSocket test starts at text submission or the end of a prerecorded utterance and estimates answer onset from client audio. The room recording gives an example of when a listener heard the cue and the answer.
