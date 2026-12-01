# Assignment 4 — JavaScript Console Quiz

**Student:** Ankit Mohanty

This quiz asks five questions, gives immediate feedback after each answer, and shows the final score out of five.

## How to run in the browser console

1. Open a browser tab and select **Developer Tools → Console**.
2. Copy the entire contents of `quiz.js` into the console.
3. Press Enter to start the quiz.
4. To play again, enter `runQuiz()` in the same console.

If you have the optional `index.html`, keep it beside `quiz.js` and open it in your browser. The quiz starts automatically, and the **Play again** button restarts it.

## How it works

- The `quizQuestions` array stores each question and its correct answer.
- The `runQuiz()` function uses a `for` loop to ask each question with `prompt()`.
- `trim()` removes spaces at the start and end of an answer, and `toLowerCase()` makes the comparison case-insensitive.
- A correct answer earns one point. An incorrect or skipped answer shows the correct answer.
- `alert()` displays feedback and the final score.

## Example checks

- Enter `  PARIS  ` for the first question. It should count as correct.
- Enter `Venus` for the Red Planet question. The quiz should show `Mars` as the correct answer.
- Click **Cancel** to skip a question and continue.
- Answer all five questions correctly to score **5 out of 5**.
