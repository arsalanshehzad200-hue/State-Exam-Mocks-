# MedCBT — Medical MCQ Practice Website

A static, browser-only CBT practice site. It runs on GitHub Pages and stores the question bank and past attempts in IndexedDB on the device/browser being used.

## Files
- `index.html` — application page
- `styles.css` — responsive light/dark styling
- `app.js` — import, question bank, shuffle, continuous exam timer, scoring and review logic
- `sample-mcqs.json` — sample file using the supplied first-option-is-correct format

## Run locally
Open `index.html` in a modern browser. DOCX import loads Mammoth.js from the unpkg CDN, so an internet connection is needed for DOCX extraction. JSON import and the rest of the app work locally. GitHub Pages serves the site over HTTPS.

## Supported JSON format
```json
{
  "questions": [
    {
      "question": "Which organism causes typhoid fever?",
      "options": ["Salmonella Typhi", "Escherichia coli", "Shigella dysenteriae", "Vibrio cholerae"]
    }
  ]
}
```
The first item in `options` is the correct answer. The importer also accepts a top-level array and common keys (`q`, `statement`, `choices`, `answers`).

## DOCX layout and parsing note
For reliable DOCX extraction, put each question and each option in its own Word paragraph. Put the question on its own paragraph, followed immediately by 2–5 option paragraphs. A question line ending in `?` is used as the boundary marker. Keep a blank paragraph between question groups if possible. The parser retains the wording and order, and the first option becomes the correct answer before options are shuffled.

Because plain text cannot always distinguish a question from an option (especially if questions do not end in `?`), all imported items appear in a preview/editor before saving. If the source document has ambiguous boundaries, correct the question/option text there or use “Add question manually”. Warnings identify lines the parser could not confidently classify; it does not silently claim they were imported.

## Timer behavior
The examination duration is `number of selected questions × 15 seconds`. There is one deadline-based countdown for the whole exam. Navigating, selecting/changing answers, and skipping questions do not reset or pause it. Reaching zero triggers one automatic submission. There is no per-question timer and no timed auto-advance.

## Publish on GitHub Pages (iPad or desktop)
1. Sign in to GitHub and create a new **public** repository, for example `medical-mcq-cbt`.
2. Open the repository and choose **Add file → Upload files**.
3. Upload `index.html`, `styles.css`, `app.js`, `sample-mcqs.json`, and `README.md` (or upload the project ZIP and extract it before uploading; GitHub Pages needs the files at the repository root).
4. Commit the files to the `main` branch.
5. Open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select branch **main** and folder **/(root)**, then click **Save**.
8. Wait for GitHub to publish the site. The Pages URL will appear in Settings → Pages, typically `https://YOUR-USERNAME.github.io/medical-mcq-cbt/`.

## Privacy and limitations
Files are processed in the browser; no backend or paid API is used. Mammoth.js is loaded from a public CDN for DOCX support. The IndexedDB bank and results are local to that browser/device and are not automatically synced between users or devices. Anyone opening the public Pages link can use their own local bank. Do not upload sensitive or identifiable patient information.

## Build verification performed
A sample `.docx` containing two MCQs in the exact unlabeled format and a five-question `.json` sample are included. The JavaScript passed `node --check`; the sample JSON was parsed and checked; and a parser simulation using the sample DOCX paragraph text confirmed that both question groups were found and that the first option was retained as the correct answer. The browser UI and timer are implemented in the source; this environment did not provide a full real-browser end-to-end session, so please run the included sample files once after publishing.

On the dashboard, choose how many questions to include (1 through the full bank). The exam timer is calculated from that selected count, and the questions are sampled without repeats.
