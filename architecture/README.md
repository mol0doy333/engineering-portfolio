# System Architecture

[Portfolio](../README.md) · [Benchmarks](../benchmarks/README.md)

## LEMYS OS

The system runs speech recognition, retrieval, language-model inference, and synthesis locally. A conversation controller coordinates when a turn starts or stops, which context can be used, and when audio is ready to play. The operator console manages published knowledge and provides a browser test path for the same dialogue system.

```mermaid
flowchart TD
    A["Robot devices or browser"] --> B["Conversation controller"]
    B --> C["Local speech and language models"]
    B --> D["Knowledge retrieval"]
    D --> E["PostgreSQL"]
    F["Operator console"] --> B
    F --> E
    C --> B
    B --> G["Audio playback"]
```

The [LEMYS OS case study](../projects/lemys-os/README.md) describes the voice-turn sequence and the trade-offs of running on a shared memory budget.

## SingleSpace

The browser uses the application API for durable workspace operations, a real-time channel for events and collaborative edits, and WebRTC for live media. Authorization is enforced server-side. Meeting recordings feed a transcription and recap workflow.

```mermaid
flowchart TD
    A["Browser and PWA"] --> B["Application API"]
    A <--> C["Real-time events and collaboration"]
    A <--> D["WebRTC media"]
    C --> B
    B --> E["Database and file storage"]
    D --> F["Recording and transcription"]
    F --> G["AI meeting recap"]
    G --> B
```

The [SingleSpace case study](../projects/singlespace/README.md) explains how persistent state, live updates, media, and offline editing fit together.
