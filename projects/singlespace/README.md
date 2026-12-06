<img src="../../media/singlespace-logo.png" alt="SingleSpace logo" width="80" height="80">

# SingleSpace

**Enterprise collaboration and productivity platform**

SingleSpace combines messaging, meetings, tasks, calendars, shared files, and browser-based document and spreadsheet editing in one web application. I built across the interface, application services, real-time collaboration, and release workflows.

The application has **12 primary user-facing modules**. A December 2026 inventory counted **293,281 lines across 1,451 code files**, including tests and blank lines. The count covers the main application and excludes dependencies, generated builds, and adjacent projects. It describes the size of that snapshot.

## Product capabilities

| Area | What I built |
| --- | --- |
| Access and work management | A shared sign-in flow, server-side checks for role and module permissions, task management, calendars, and a file workspace. |
| Chat and meetings | Socket.IO messaging, audio and video over WebRTC, and LiveKit group calls. Whisper transcribes meeting recordings. The resulting transcripts feed AI-generated summaries of decisions and follow-up tasks. |
| Document and spreadsheet editors | Browser-based editing, spreadsheet formulas, DOCX and XLSX import and export, and simultaneous editing with Yjs. Changes made offline synchronize after reconnection. |
| Release operations | Docker Compose deployment with database migrations, readiness checks, and a rollback path. |

## Interface preview

Screenshots from the running application with synthetic workspace data.

### Chats

![SingleSpace chats with a demonstration team conversation](../../media/singlespace-chat.png)

### File workspace

![SingleSpace file workspace with demonstration folders and documents](../../media/singlespace-files.png)

### Document editor

![SingleSpace document editor with a fictional project launch brief](../../media/singlespace.png)

### Spreadsheet editor

![SingleSpace spreadsheet editor with a demonstration workbook](../../media/singlespace-sheets.png)

## Conceptual architecture

```mermaid
flowchart TD
    Browser["Browser workspace"]
    Web["Next.js application and APIs"]
    Realtime["Socket.IO events and Yjs sync"]
    Media["LiveKit / WebRTC media"]
    Data["PostgreSQL and file storage"]
    Recaps["Whisper transcription and AI recaps"]

    Browser --> Web
    Browser <--> Realtime
    Browser <--> Media
    Web --> Data
    Realtime --> Data
    Media --> Recaps
    Recaps --> Web
```

**Reconnecting without losing work.** The editors sync concurrent changes through Yjs and save the resulting file state. The acceptance tests covered editing offline, reloading the editor, reconnecting, and keeping both the local change and an independent change from another participant.

**Keeping data and media on separate paths.** Socket.IO carries application events and collaboration updates. WebRTC carries audio and video. Application APIs enforce access to stored data, and clients reconcile persisted state after reconnecting.

**Making releases repeatable.** The release workflow runs database migrations and readiness checks. For the editor release, the same Docker image passed acceptance in an isolated environment and was then deployed to the working environment.

## Selected validation

| Scenario | Observed result | Test conditions |
| --- | --- | --- |
| Collaborative document editing | **10 simultaneous editors** made separate edits to one document. Every client and the saved document contained all ten edits. | Isolated browser acceptance, December 2026. |
| Collaborative spreadsheet editing | **10 simultaneous editors** entered values in one workbook. Every client showed the expected recalculated total, and the saved data was checked through the API. | Isolated browser acceptance, December 2026. |
| Editor regression suite | **24/24 browser scenarios** passed. **1,554 scoped tests** passed across the editor engines, file handling, templates, notifications, and collaboration. | December 2026 acceptance run. |
| Group chat message delivery | **380/380 expected deliveries**, with zero duplicates and **390 ms p95** delivery latency. | 20 test accounts each sent one message to the same group at the same time in an isolated environment. |
| Group video call | **Five participants** sent audio and video concurrently. Each browser received audio and decoded video from the other four. | Controlled browser test using virtual media devices. |
| File workspace workflow | **100 test accounts** completed the selected file operations. | Isolated database and memory-backed files. The result covers the tested workflow in that environment. |

[Benchmark notes](../../benchmarks/) · [Architecture overview](../../architecture/) · [Portfolio home](../../)
