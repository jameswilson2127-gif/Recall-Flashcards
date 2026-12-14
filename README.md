# Recall

Anki-style flashcards and MCQs with spaced repetition, built for revising during clinical postings.

## Features

- **Flashcards**: basic and cloze (`{{c1::…}}`) cards, Wrong / Correct grading on an Ebbinghaus-style revision ladder (1, 3, 7, 16, 35, 70, 140, 280 days; a wrong answer restarts the ladder), a whole deck in one sitting
- **MCQs**: spaced-repetition practice, random quick quizzes with scores, accuracy per deck
- **Import from any Claude project**: copy the flashcard or MCQ prompt, use it in a project, and paste the reply
- **Make from notes**: Claude writes cards or MCQs from pasted notes (only inside Claude)
- Decks and sub-decks (`Subject::Topic`), a card browser and editor, a 7-day forecast and a streak
- **Export to Anki** as a tab-separated import file
- Built-in Harrison packs: Respiratory (chapters 284–299) and Rheumatology (28 chapters)

## Card format

```
# deck: Hematology::Leukemia
Q: First-line treatment of low-risk APL?
A: ATRA + arsenic trioxide

C: The Philadelphia chromosome is {{c1::t(9;22)}}.

M: Which translocation is characteristic of APL?
a) t(9;22)
b) t(15;17)
c) t(8;21)
d) t(14;18)
Ans: b
E: t(15;17) forms PML-RARA.
```

## Running it

`index.html` is a single self-contained page.

- **In Claude** (published artifact): cards sync to your Claude account, and "Make from notes" and file export work.
- **Anywhere else** (opened locally or on GitHub Pages): it runs in device-only mode. Cards are saved in that browser's local storage, and the Claude-only features are hidden.

## Install as an app

Recall is a Progressive Web App. Open the GitHub Pages address, then:

- **Android / Chrome / Edge:** tap **Install app** in the header, or use the browser menu → *Install app*.
- **iPhone / iPad (Safari):** tap **Share** → **Add to Home Screen**.

Once installed, it opens full screen with its own icon and works offline. When app files change, bump `VERSION` in `sw.js` so installed copies update.
