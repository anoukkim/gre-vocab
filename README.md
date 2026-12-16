# GRE vocab flashcards

Every word has two example sentences: one on the flashcard and a different one used in tests and quizzes.

**Live app:** https://anoukkim.github.io/gre-vocab/

A single-page flashcard app for 1,024 essential GRE words. Each word has its part of speech, a plain-English meaning and an example sentence.

The app runs in 7-day cycles. A skipped day pushes the plan back one day; it doesn't follow the weekday calendar.

- **Days 1 to 5, learn:** flip through 20 new flashcards in rounds ("I knew it" removes a card; "Still learning" keeps it for the next round) until you know them all, then take a 10-question test. You pass with 10/10. Otherwise you review the missed words and take a new test.
- **Day 6, quiz on all words:** every word from the 5 batches (100 words), picking the word that fits each sentence. Missed words are marked weak and come back later in the quiz.
- **Day 7, use the words:** 20 questions, weak words first, rotating between explaining a sentence, writing your own sentence, and picking the word. In the Claude version, Claude checks your written answers. On GitHub Pages, you compare with the example and mark yourself.
- **Practice:** free fill-in-the-blank practice at any time.
- **Words:** search and filter all words (new, learning, learned, weak).
- **Progress:** day streak, a monthly calendar of learn and quiz days, past batches you can relearn, and settings.

Progress is saved in your browser (localStorage).

## Host it on GitHub Pages

1. Put `index.html` at the root of the repository.
2. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Open `https://anoukkim.github.io/gre-vocab/`.

GitHub Pages is free for public repositories; private repositories need a paid plan.

`gre-words.csv` has the full word list if you want to import it into Anki or another tool.
