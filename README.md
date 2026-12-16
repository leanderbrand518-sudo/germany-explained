# Germany Explained — Prototype 1

A small, free, browser-based English-language interactive learning site.

## Open on your Mac (no installation)

1. Unzip the downloaded `germany-explained-prototype.zip`.
2. Open the `germany-explained` folder.
3. Double-click `index.html` (or right-click > Open With > Firefox / Safari / Chrome).
4. Start Chapter 1. Complete the 4-question warm-up, play the sample audio, answer the five final questions. At least **4 of 5** correct unlock Chapter 2.
5. Close the browser and reopen the same file. Progress is stored locally in the browser using `localStorage` (in some privacy modes/file URL configurations storage may be cleared or restricted).

## Current status

- Five themed chapter cards appear on the homepage.
- Chapter 1 is fully interactive: warm-up quiz, sample audio episode, learning materials, five-question final assessment, instant feedback, scored result and level unlocking.
- Chapters 2–5 are clearly marked as **Coming soon**. Completing the first level unlocks the Chapter 2 preview, **not** its still-unwritten lessons.
- English audio is currently a **synthetic demo** and must be replaced with your own recording for the language-learning project.
- No login, database, analytics, external JavaScript, paid hosting or personal information required.
- Completion threshold = **80%** of the five-question graded quiz.
- Progress is on a *per-browser, per-device* basis and is not tamper-proof. There is no central instructor grading or cross-device synchronization.

## Replace podcast

Replace `audio/chapter-01-demo.mp3` with your own MP3 recording of the same name. The HTML player will load it automatically. A possible script is in `audio/chapter-01-demo-script.txt`, but adapt it into your own spoken English.

## Publish free using GitHub Pages

1. Create a free GitHub account at https://github.com/signup .
2. Go to https://github.com/new and make a **public** repository, e.g. `germany-explained`.
3. Upload the **contents** of the `germany-explained` folder (index.html, audio folder, README.md, .nojekyll), not the containing folder itself, into the repository root. Commit your changes.
4. Open `Settings` > `Pages` > `Build and deployment`. Choose `Deploy from a branch`, select `main` and `/(root)`, then **Save**.
5. Once GitHub has deployed it, your URL should look like `https://YOUR-USERNAME.github.io/germany-explained/`.
6. Test on a phone and in a private browser window. Remember: progress is stored on each browser separately, and the repository/site are public.

Official documentation: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Sources for pilot chapter

- German Bundestag — https://www.bundestag.de/en/parliament/function-197608
- German Bundestag (legislation) — https://www.bundestag.de/en/parliament/function/legislation
- Federal Government — https://www.bundesregierung.de/breg-en/federal-government/structure-and-tasks-470508

These sources support the teaching content. This is an introductory educational resource, not official government information.

## Next development steps

1. Replace synthetic sample with your voice.
2. Write questions and podcasts for Chapters 2–5.
3. Extend the `CHAPTERS`, `PRE`, `POST` data and per-chapter rendering logic in `index.html`, replacing their placeholder modules. Only Chapter 1 has full learning logic today.
4. Consider a transcript and accessibility improvements, user testing with international students, and anonymous pre/post feedback.


## Version 2 – Interactive challenges

The warm-up now has multiple choice, short text, matching and ordering. The final test has six questions across all four types, with a five-out-of-six pass threshold. For ordering use the up/down arrows; matching uses drop-down choices. Exact short answers allow common forms but do not attempt to judge arbitrary prose.

To replace the demo narration, export your recording as `audio/chapter-01-demo.mp3`. All quiz questions must be checked against the actual recorded podcast before publishing.
