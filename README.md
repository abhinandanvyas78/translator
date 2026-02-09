# Real-Time Transcription + Speaker ID + Summarization

## Features
- Live audio capture (sounddevice) from mic or loopback
- WebRTC VAD gating
- Faster-Whisper transcription (base.en by default)
- Optional speaker identification via pyannote.audio embeddings
- Duplicate filtering and debounce
- JSON WebSocket broadcast for live UI
- Rolling live summaries (OpenAI GPT or local BART)
- Post-meeting transcript and summaries saved to transcripts/

## Setup
1. Python 3.11 recommended.
2. Create venv and install deps:
   - `pip install -r requirements.txt`
3. Optional environment variables:
   - `DEVICE_ID` input device index (use `python mic_check.py` to inspect)
   - `ALLOWED_INPUT_DEVICE_SUBSTRINGS` comma list to restrict devices
   - `PYANNOTE_TOKEN` Hugging Face token for `pyannote/embedding`
   - `OPENAI_API_KEY` for GPT summaries
   - `WEBSOCKET_HOST` (default 0.0.0.0) and `WEBSOCKET_PORT` (default 8765)
   - `WHISPER_MODEL` (e.g. base.en, small.en)

## Run Backend
- `python realtime_transcriber.py`
- WebSocket endpoint: `ws://localhost:8765`
- Messages:
  - Transcript: `{ "type": "transcript", "timestamp": "12:00:05", "speaker": "SPEAKER_1", "text": "..." }`
  - Summary: `{ "type" : "summary", "timestamp": "12:01:10", "text": "..." }`

## Frontend (Next.js)
```
cd frontend_dashboard
npm install
npm run dev
```
Open http://localhost:3000

## Post-Meeting Summary
- Transcripts are written to `transcripts/session_YYYYmmdd_HHMMSS.jsonl`
- Live summaries are written to `transcripts/session_YYYYmmdd_HHMMSS_summaries.jsonl`
- Final notes:
```
python meeting_summary.py --input transcripts/session_...jsonl --prefer auto
```
Writes `*_final_summary.md` next to the transcript.

## Docker (GPU)
```
docker build -t ai-meet-transcriber .
docker run --gpus all -p 8765:8765 --env OPENAI_API_KEY=... --env PYANNOTE_TOKEN=... ai-meet-transcriber
```

## Notes
- For Zoom/Meet system audio, use a loopback device (e.g., VB-CABLE on Windows, WASAPI loopback, or OS routing). In browsers, stream PCM via a Chrome extension WebSocket to this backend.
- Use small models for low latency. GPU recommended (T4/A10G).


09/11/2025
- Created Ui for real time transcription and summaries
- Created Connection between backend and frontend
- Enhanced older code to support more features
- Added Open Ai Summarization model to summarize the transcript
- Added feature to save the transcript and summaries to a file
- Now Transcript ai understand the real voice and filter the unnecessary one.




11/11/2025
   - Solve issue that occuring previously related to word flickering.
   - Solve 1. When any speaker speaks our backend should analyze the right word that was spoken and then full word send to frontend that speaker 1:
     recognize the voice tone and then after analyze he can differ to voices and tell in web page that speaker 1 or speaker 2, or speaker 3. 
12/11/2025
   - Solved this issue - system currently analyzes text in the backend, which works well for accuracy, but it causes a delay before the     frontend displays the result. This makes the process feel slow for users.  I have  to make the frontend experience more real-time and engaging  while still running analysis in the backend.
   - added feature to send interim results to frontend
   - added feature to send final results to frontend

13/11/2025
   - For integration with other applications i have created docker file to run the backend and frontend in a container.
   - made different apis to run the backend and NLP and Client test in a container.
   - added feature to send interim results to frontend
   - this is the api key -  ws://<your-server-host>:8765

17/11/2025
   Codebase analysis & setup
   - Today I reviewed the full 
     ai
     project, identified the main backend 
     realtime_transcriber.py
      versus prototype and helper scripts, and understood how audio capture, transcription, and environment configuration are wired together.
   - Bug diagnosis: no listening/printing
   - I traced the real‑time pipeline and found that the microphone stream was never started in 
     realtime_transcriber.py, so the audio queue remained empty and the transcription worker had nothing to process, causing no speech output.
   - Backend implementation & robustness:
     I updated 
     main()
     to start the audio stream, ensured clean shutdown of the stream, wired RNNoise to obey USE_RNNOISE, and aligned Whisper model selection with WHISPER_MODEL, making the live ASR backend functional and more reliable for meetings.
   - Performance & device configuration.

18/11/2025

- Added Mic Allow Option in Web Page so User can directly allow and Select their Mic.
- Tuned realtime transcription backend: fixed VAD and RMS thresholds so speech passes reliably and queues stay stable.
- Verified audio pipeline: checked input device, RMS levels, and confirmed Whisper + speaker ID working end‑to‑end.
  asr_api.py,and validated HTTP health and ASR.
- Debugged frontend WebSocket: ensured Next.js UI connects to ws://localhost:8765 and removed noisy auto-connect errors.
- Validated full stack: used client_test.py and frontend dashboard to confirm live transcripts, summaries, and meeting flow.
  Feedback submitted

19/11/2025
- For Latency Today i Read the Patent and Reasearch paper and implemented The Best Model The Reduce Latency and Increase Accuracy.
- Pipeline bring‑up Set up run_backend.ps1 to launch NLP service, RNNT backend, WebRTC ingest, frontend.
- Model loading Verified Whisper + NeMo RNNT INT8 ONNX load correctly, tokenizer & summarizer wired on CPU.
- Audio flow debug Fixed zero RMS by updating WebSocket handle_client to track WebRTC audio levels.
- Sensitivity tuning Relaxed VAD/RMS and chunk env vars in backend to admit more real speech for decoding.
- WebRTC scaling fix Corrected webrtc_ingest.py int16→float scaling so RNNT receives clean 16kHz audio.



20/11/2025

Today's Work Report - Whisper Hallucination Debug
(5 Key Accomplishments)
1.  Root Cause Analysis
Found Whisper hallucinating "Thank you" instead of actual speech due to audio corruption issues.
2.  Debug System Built
Added real-time logging, frontend display & audio recording to trace WebRTC→Whisper pipeline.
3.  WebRTC Audio Fixed
Fixed stereo→mono conversion & int16→float32 normalization preventing audio distortion/clipping.
4.  Model Upgrades Done
Upgraded base.en→medium.en model, int8→float32 compute for better Indian accent recognition.
5.  Audio Validation Ready.
Created debug_audio/ folder with raw & processed WAV files for real-time quality verification.

21/11/2025

1: Adjusted ingest speed-up so raw and processed audio now match natural voice pitch and tempo.
2: Extended ASR chunk duration to 1.5s with overlap so Whisper sees more context beyond first words.
3: Implemented hard dedupe so repeated identical final phrases from overlapping chunks emit only once.
4: Added pre-ASR diagnostics, logging chunk duration and saving exact Whisper input WAV files. For QA.
5: Verified ingest speed-up plus chunk tuning fixed slow deep voice; live tests show clear speech now.

22/11/2025

1: Refactored NLP service to use cleaner, repeat_remove, finalizer modules for stable post-ASR text.
2: Implemented rule-based cleaner to remove noise, fillers, normalize punctuation and spacing in transcripts.
3: Added repeat_remove logic to merge overlapping ASR chunks and drop near-duplicate partial hypotheses.
4: Built finalizer to enforce sentence completion, capitalization, and safe silence-based final freezing.
5: Hardened silence finalization with hallucination blocklist and empty-buffer guard for Zoom-like UX.

24/11/2025
1: ASR latency tuning:
   Switched Whisper to tiny.en, disabled debug audio writes, and tuned pipeline for stable low latency.
2: Hallucination blocking:
   Strengthened blocklist in backend + NLP pipeline to remove outro phrases from interim and final text.
3: Rolling summaries backend:
   Implemented 5‑minute windowed summaries and a final full‑session summary with OpenAI integration.
4: Rolling summaries frontend:
   Polished sidebar UI to show recent 5‑minute summaries with clearer empty‑state messaging and styling.
5: Full summary UX:
   Added “Full summary” view with professional card layout, timestamp, and back button to transcript view.


25/11/2025
1: Added GitHub Actions CI workflow with Python syntax check and Next.js build jobs for automated checks on push/PR.
2: Created .github/workflows/ci.yml to run backend Python compileall check and frontend npm build on Ubuntu runners.
3: Added NLP Pipelines to more enhance the quality of the transcript and summaries.
4: Filtered Voice and enhance voice quality before sending to ASR to remove noise and enhance the quality of the audio.
5: Enhance the ASR output so that it can remove the hallucination and enhance the quality of the text.

26/11/2025
1: Implemented advanced NLP post-processing to further refine ASR output quality.
2: Added contextual awareness to summaries by analyzing meeting context and speaker roles.
3: Implemented speaker diarization to automatically identify and label different speakers in the meeting.
4: Enhanced meeting transcript formatting with improved paragraph breaks and speaker separation.
5: Added real-time speaker name mapping to display user-friendly names instead of generic labels.

27/11/2025
1: Integrated MarianMT translator module and cached language pairs for efficient CPU translation today.
2: Hooked translation after NLP cleanup in backend core and stored per-client caption language mapping.
3: Updated frontend WebSocket handler to consume caption messages and drive subtitle view text display.
4: Added subtitle language selector in UI, sending translate_to configs so each user controls language.
5: Verified ASR→NLP→caption flow end-to-end and ensured interim messages drive live transcript history.