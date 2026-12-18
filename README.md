# Draw & Explain 1.5

Draw on a web page or a whiteboard while you talk. A live transcript is recorded with your drawings.
Then **Ask Gemini** explains the session as JSON that follows a schema: the reply streams in live, is validated, and is retried once with the error message if it does not match.

## Install
1. Unzip. `chrome://extensions` → turn on **Developer mode** → **Load unpacked** → pick this folder.
2. Pin the extension.

## Demo flow
1. Open any web page (or the whiteboard) and click the extension icon. A toolbar appears.
2. Click **● Draw & Record**. The first time, allow the microphone. A small **Live transcript** window opens and shows your words as you speak. Keep it open; it closes when you stop.
3. Draw (Box, Arrow, Circle, Text, Pen) and talk, e.g. "box one is the login button". Click **Stop**.
4. In the panel, type a question (optional) and click **✨ Ask Gemini about this session**. A page opens:
   - **1. Gemini API key**: paste it once (hidden field), Save. The model list is then loaded from Google: only models your key can use. Default: **Gemini 3.5 Flash-Lite**.
   - **2. Explain my recording**: the reply streams in. Each attempt shows ✓/✗ with the exact validation errors. If it fails, **Retry 1 of 1** shows the message sent back to Gemini and the new reply. If the retry also fails, a red box says **Validation failed after 1 retry** and lists the remaining errors. The final **Session JSON** is checked against `session-schema.json`; download it.
   - **3. Benchmark**: pick two models (default **3.5 Flash-Lite** vs **3.1 Flash-Lite**). The benchmark uses **the recording picked in step 2** and asks both models the same questions about it, built from what you drew and said: explain the whole recording, what a drawing shows (one per tool used), what you said about a drawing, which web page and what you marked, what you drew on the whiteboard, how the page and the whiteboard connect (if you used both), a drawing you never talked about (if any), which drawing you were talking about at a given second, your spoken words in English, a detailed summary and a one-word answer. Each reply is merged into your Session JSON and validated; success also needs the answer to match your recording. You see **success, failed (with reason), valid JSON on the 1st try and after the retry, retries, latency and cost**, and for each question the expected points, each model's Session JSON and, if it still failed after the retry, the remaining errors. Download the results (.md) and full results (.json).

## Where things are
| File | What it does |
|---|---|
| `validate.js` | JSON validation: parse check + JSON Schema rules (types, required, enum, lengths, patterns, arrays). No libraries. |
| `gemini-api.js` | Model list for your key, Gemini call with streaming (`streamGenerateContent`, Server-Sent Events), the validate → retry-once loop, and the price table for the cost column. |
| `session-schema.json` | The output schema: Session (language, duration), Pages (every web page and whiteboard in the session: mode, whiteboard number, title, URL, screenshot), User_Question, Drawings (each with its Page_Number), Transcript, Answer. |
| `session-record.js` | Fills Session, Pages, Drawings and Transcript from the recording. Gemini writes only each drawing's Meaning and the Answer. |
| `tasks.js` | Builds the benchmark questions from your recording, each with the checks a good answer must pass. |
| `gemini.html`, `gemini-page.js` | The Ask Gemini page. |
| `listen.html`, `listen.js`, `speech.js` | Live transcript (Chrome speech recognition) in its own small window. |

## Notes
- The API key is stored only in this browser's extension storage. It is not in the code.
- Live transcript uses Chrome's speech recognition, which sends audio to Google's speech service and needs internet.
- Gemini's free tier has a per-minute limit. If the benchmark hits it, the page waits and continues by itself.
- "High demand" or other API errors are **not** retried: they are counted as **Failed: API error** so the table shows the service's real limits.
- **Cost** = input tokens × input price ÷ 1M + (output + thinking tokens) × output price ÷ 1M. Token counts come from Gemini's reply (`usageMetadata`). Prices are Google's paid-tier list prices (aistudio.google.com/docs/pricing, checked 17 Dec 2026). On the free tier you pay $0; the column shows what the same calls cost on the paid tier.

| Model | Input $/1M | Output $/1M |
|---|---|---|
| gemini-3.5-flash-lite | 0.30 | 2.50 |
| gemini-3.1-flash-lite | 0.25 | 1.50 |
| gemini-3-flash-preview | 0.50 | 3.00 |
| gemini-3.6-flash / 3.8-flash | 0.75 | 3.75 |
| gemini-2.5-flash-lite | 0.10 | 0.40 |

Any other model shows "price unknown" instead of a guess.
