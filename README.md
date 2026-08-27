# Spelling & Story Coder

A single-file, no-backend scoring tool for the spelling/story-retention study, modeled on
the "Trial Coder" example. Everything runs client-side in the browser — data is stored in
`localStorage`, and you export CSV/JSON when you're ready.

## What it captures

- **Participant ID** — load or start a record for this ID
- **Participant Details** (shown after loading) — Control Participant ID and Story Order
  (High Preference → Control, or reverse). The control ID is stored as a field on the
  participant's record, not as a separate participant.
- **Pre-Spelling Test:** 0/1 score for each of the 12 words (listed alphabetically), with
  presentation order recorded automatically as the sequence in which you score each word
- **Story 1:** "Shown Target Words" (2) and "Story Target Words" (4), picked from the word list
- **Story 2:** same, for the second story
- **Post-Spelling Test:** same as Pre-Spelling Test

A "Participants saved in this browser" panel lists every participant ID currently in
storage, so you can confirm nothing has gone missing before exporting.

## Publishing to GitHub Pages

1. Create a new GitHub repo (or a folder in an existing one).
2. Add `index.html` to it (rename if you like, e.g. `spelling-story-coder.html`).
3. In the repo settings, enable **GitHub Pages** for the `main` branch (root folder).
4. Your tool will be live at `https://<your-username>.github.io/<repo-name>/`
   (or `.../index.html` if you didn't name it `index.html`).

## Using it

1. Enter a Participant ID and click **Load / start participant** — this creates or resumes
   that participant's record in the browser.
2. Fill in Control Participant ID and Story Order.
3. Score each spelling word as it's presented (Correct/Incorrect) — order is tracked for you.
4. Check off the target words for each story.
5. Export:
   - **Export this participant (CSV)** — one row for the current participant
   - **Export ALL participants (CSV)** — one row per participant, all combined
   - **Download full backup (JSON)** — everything in browser storage, for safekeeping
   - **Restore from backup** — reload a JSON backup (e.g. on a new device/browser)

## Notes / things you may want to tweak

- All data lives only in the browser it was entered in, **tied to the exact URL you use**.
  Always enter data through your one published GitHub Pages link — if you instead open
  downloaded copies of `index.html` from your Downloads folder, different copies can be
  treated as separate storage and data can appear to "go missing." Use the "Participants
  saved in this browser" panel any time you want to double check what's stored.
- If you're coding across multiple computers, use the JSON backup/restore to move data
  between them, or export CSV after each session.
- The word list (12 words) is hardcoded at the top of `index.html` in the `WORDS` array —
  edit it there if it ever changes. Display order is alphabetized automatically.
- There's currently no check preventing the same word from being selected in both stories,
  or in both the "Shown Target Words" and "Story Target Words" lists for the same story —
  let me know if you'd like that validation added.
