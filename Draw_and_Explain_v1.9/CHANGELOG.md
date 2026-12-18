# Changelog

## 1.9.0
- Benchmark questions now come from **your own recording** (the one picked in step 2): its pages, drawings and transcript. No built-in sample recordings any more. Questions that don't apply (e.g. no whiteboard) are skipped, so the count depends on the recording.

## 1.8.0
- Session JSON now supports a web page and a whiteboard in the same session: new **Pages** list (Page_Number, Mode, Whiteboard_Number, Page_Title, Page_URL, Screenshot_Name) and a **Page_Number** on every drawing. Session keeps Language and Duration_Seconds.
- Benchmark: 10 sample recordings built around the extension (drawing tools, web page, whiteboard, both in one session, silent drawing, spoken question, speech timing, Hindi-English, long recording, one-word request). Success also checks each drawing's Meaning.
- If validation still fails after the retry, both pages show a red **Validation failed after 1 retry** box with the remaining errors.

## 1.7.0
- Benchmark now uses 12 sample Draw & Explain recordings (web pages and whiteboards) instead of general tasks. Each reply is merged into the session and validated against session-schema.json; success also needs the answer to cover the recording's key points.
- Per recording view shows the sample session, the key points and each model's full Session JSON.

## 1.6.0
- Benchmark: 12 tasks (2 new ones: a length limit and a code pattern, which Gemini does not enforce, so validation and the retry are visible).
- New columns: **Failed** with the reason (schema error / wrong answer / API error) and **Valid JSON (after retry)**.
- Per task view: input, expected answer, and each model's result, 1st-try errors and output JSON. Same in the .md download.
- API errors such as "high demand" are not retried; they show as failures.

## 1.5.0
- Model picker is filled from Google's model list for your key (no more fixed model names; gemini-2.5-flash is closed to new keys).
- Benchmark: choose Model A / Model B; defaults Gemini 3.5 Flash-Lite and 3.1 Flash-Lite.
- Prices updated from Google's pricing page; unknown models show "price unknown". Cost formula shown on the page and in the downloaded table.

## 1.4.0
- **Ask Gemini** page: API key (hidden, saved in the browser), model picker (2.5 Flash / Flash-Lite), streamed reply, JSON Schema validation with one retry that includes the errors, session JSON download.
- **Benchmark**: 10 tasks × 2 models; success, valid-JSON rate, latency, cost; download as .md / .json.
- **Live transcript fixed**: speech recognition now runs in one place only, a small Live transcript window that opens when recording starts (it did not work in the hidden background document). Engine choices removed.

## 1.2.0
- Live transcript only; editable transcript; whiteboard "Browse pages" button.

## 1.1.0
- Whiteboard mode.
