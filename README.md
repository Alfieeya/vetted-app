# Vetted

A candidate screening tool for ranking resumes against a job description, and auditing resumes for completeness. Built as a single static web app, powered by the Gemini API.

Built by me while working as an IT recruiter, to speed up my own resume screening and shortlisting.

**Live app:** https://alfieeya.github.io/vetted-app/

> **Decision support only.** Vetted produces AI-generated suggestions. Scores can be wrong or biased, and a person must review every candidate before any hiring decision.

## What it does

### Rank Resumes

- Paste a job description (or drop a JD file straight into the box)
- Add any extra requirements not covered in the JD
- Upload resumes (PDF, DOCX, or TXT), up to 100 per batch
- Tick the consent box, then click **Rank candidates**

Each resume is scored on its own against the same scoring bands, then the list is sorted by score. Each result shows the candidate's name and match score, with three expandable panels:

- **Matching skills**: what they demonstrably bring, with relevance
- **Required skills**: gaps against the role
- **Overall analysis**: a short written assessment of fit

### Updation Required

- Drop resumes to audit
- Tick the consent box, then click **Check resumes**
- Each resume is flagged as *Updated* or *Needs Update*, with a plain-language explanation: missing or vague dates, no current role, missing sections, unexplained gaps

## Setup

No installation, build step, or backend required. It's one HTML page.

1. Open the live link above (or open `index.html` locally in a browser)
2. Get a Gemini API key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey) (sign in with Google, click Create API key)
3. Paste the key into the Gemini API key box in the sidebar and click Save

The key is stored only in your own browser's local storage. It is never written into the code or the repo, and it is sent only to Google's API.

## How it works

- Resume text is extracted in the browser: [pdf.js](https://mozilla.github.io/pdf.js/) for PDFs, [mammoth.js](https://github.com/mwilliamson/mammoth.js) for DOCX, plain text for TXT
- The extracted text, JD, and any extra requirements are sent to the Gemini API (`gemini-3.1-flash-lite`). The reply is requested in a fixed JSON format, which the page renders into result cards
- Resumes are processed one request each, three at a time, with automatic retries when Google asks you to slow down
- There is no server. Nothing is stored on any server run by this project. Refreshing the page clears results

## Safeguards

- **Limits:** up to 100 files per batch, 10 MB per file, 30 PDF pages and 40,000 characters of text per resume. Skipped files are listed with the reason, and resumes that were cut are flagged on their card
- **Unreadable files:** scanned or image-only PDFs are reported as "Unreadable" instead of being scored
- **Prompt-injection defence:** resume text is treated as untrusted data. The AI is told to ignore instructions hidden inside it, and resumes that appear to contain such text are flagged for manual review
- **Fairness instruction:** the prompt tells the model to ignore name, gender, age, nationality, ethnicity, religion, marital status and career gaps that may have personal causes. This reduces bias risk but does not remove it
- **Consent and disclaimer:** you must tick a consent box before anything is sent to Google, and every results list carries a notice that scores are suggestions
- **Content Security Policy:** the page only loads scripts from cdnjs and its own code, and only makes network calls to Google's Gemini API

## Privacy

Extracted resume text is sent to Google's Gemini API for analysis. Resumes contain personal data, so:

- Only use resumes you have the right to process
- Google's terms for the Gemini API differ between free and paid usage. Check the [current terms](https://ai.google.dev/gemini-api/terms) before using real candidate data
- Use fake or your own resumes when testing

## Limitations

- Not a production hiring system. There is no backend, audit trail, data-deletion process or access control
- AI scores can be inaccurate or biased, and rules on automated hiring tools vary by country and region
- The API key lives in the browser, which is fine for a bring-your-own-key demo but not for a hosted service that uses a shared key
- Scanned resumes need OCR before use
- Free-tier Gemini keys have per-minute and daily limits, so large batches may produce "Failed" cards. Wait a minute and re-run those files


## Notes for developers

- Gemini occasionally renames or retires model versions. If ranking or auditing stops working, check [ai.google.dev/gemini-api/docs/models](https://ai.google.dev/gemini-api/docs/models) and update the `MODEL` constant at the top of the script in `index.html`
- Limits (`MAX_FILES`, `MAX_FILE_MB`, `MAX_PAGES`, `MAX_CHARS`, `CONCURRENCY`) are constants at the top of the script
- `index.html` contains a Content Security Policy with a hash of the inline script. **If you edit the script, the hash no longer matches and the page will stop working.** Recompute the SHA-256 hash of the script and update the `sha256-...` value in the policy, or remove the policy while developing
