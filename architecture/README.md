# NODA · How a meeting becomes a memo

[Overview](../README.md) · [Русский](README.ru.md) · [Full walkthrough](https://github.com/mihnin/NODA-AI/releases/download/guides-v1/NODA-Guide-EN.mp4)

A name is misspelled in a recording. If a summary has already collapsed a discussion into five action items, the correction has to be made in several places. NODA makes the transcript an editable step. The recording, the transcript, the decisions and the exported files each have a different lifetime.

![NODA recording and processing architecture](system-en.svg)

## A meeting through the system

1. **Prepare.** In Flutter, Riverpod holds the current recording and memo state. GoRouter handles the transition between context, recording and results. A user can add short notes or upload an agenda. The context endpoint checks that the document belongs to the signed-in user, extracts and sanitizes Markdown, then returns it for review. Context can later be attached to a memo.
2. **Capture.** The device records audio or accepts a file. Pending recordings have a local index. A failed upload can be retried without asking the speaker to repeat the meeting.
3. **Transcribe.** The client sends an authenticated request with a reference to its audio. The API checks ownership and probes the media with `ffprobe`. The AI pipeline uses Gemini through Vertex AI. The result carries both `memo_id` and an editable transcript. That identifier connects subsequent work to the same meeting.
4. **Review.** The user corrects names, selects an output language and adds instructions such as “group decisions by owner”. Memo generation runs on the edited input. Changing those instructions does not require recording again.
5. **Share.** The result can be edited, exported, discussed in a chat scoped to that memo, or used as the starting point for an infographic, narration or podcast. The video path combines prepared visuals and audio using FFmpeg.

## The boundaries that matter

| Layer | Responsibility | State |
|---|---|---|
| Flutter · Riverpod · Dio | Capture, forms, retries and progress | Device files, pending index and an active editing session |
| Firebase | Sign-in, App Check integration and object storage | User identity and media objects |
| FastAPI | Ownership checks, context, transcript, memo and export routes | Request state and per-user access rules |
| SQLAlchemy async · Alembic | Persistence and schema evolution in PostgreSQL | Memos, chat messages, job status and coin ledger |
| Vertex AI · Cloud Tasks | Document and audio processing, deferred narration | Model outputs and work identified by a job ID |
| Storage service · FFmpeg | Save deliverables and issue expiring download links | Rendered files, separate from database records |

The backend used a modular FastAPI application. The folder name `api/v2` referred to the implementation. The client still addressed these handlers under `/api/v1`. This distinction mattered when a new feature had to work with an installed mobile build.

## Historical API contract

All paths below are relative to `/api/v1`. The hosted API is retired.

| Request | Input | Output used by the next step |
|---|---|---|
| `POST /process-context` | User-owned document | Sanitized context for review |
| `POST /transcribe-audio` | Audio reference, languages, optional context | Memo identifier and transcript |
| `POST /generate-memo` | Memo ID, language and instructions | Structured memo |
| `POST /generate-memo-from-document` | Source document | Memo without an audio recording |
| `POST /tts-job/{job_id}/process` | Worker delivery for an existing job | Persisted job result or failure |

The last route runs in the worker path. The mobile client requests narration and reads progress separately.

## Two independent queues

**On the phone.** The pending store writes a temporary index, then renames it to `pending_recordings/index.json` inside the app's documents directory. A corrupt index is set aside. This protects a recording through an interrupted upload. It does not make cloud transcription available offline.

**On the server.** Narration can outlive the original request. A task carries a job ID. The worker reads that job under a row lock, checks its status, synthesizes the audio, stores the result and updates the ledger. A repeated delivery should see the terminal state. Failure handling returns reserved coins when applicable. The database row and the media object can fail independently, which is why a job has its own state.

## A reproducible design exercise

Open the [offline prototype](../design/index.html) from the downloaded archive. Take the recording through **Transcript → Meeting memo → Audio and video**. Imagine the speaker said “Thursday” while the draft says “Tuesday”. Correcting the transcript before generating the memo should affect both the action list and any subsequent narration. The prototype shows navigation with sample data. It does not record or upload anything.

The archived interface includes costs, login and subscription controls. No meeting recording, customer database, service credential or live account is bundled here.

