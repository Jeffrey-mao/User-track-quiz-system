# Exam activity review

A Vue 2 front-end prototype that helps reviewers follow a quiz attempt. It records a timeline of interactions alongside elapsed time. The demo uses mock questions and a fixed participant label.

## Try a session

1. Click a question and choose an answer.
2. Scroll to another section and enter a short response.
3. Submit the quiz, then open the review in the same tab.
4. Compare the event timestamps with the total time shown at the top.

A click or a pause alone cannot establish why a candidate behaved a certain way. This view is intended for reviewing the sequence of actions.

## Run locally

```sh
npm install
npm run serve -- --host 127.0.0.1
```

Open the address printed by Vue CLI. Run `npm run build` to create a production build in `dist/`.

## Code guide

- [Quiz interface](src/pages/Home.vue) collects events and handles submission.
- [Review page](src/pages/review.vue) reads the timeline from Vuex. Refreshing the page resets the in-memory timeline.
- [Question fixtures](src/mock) provide sample data through Mock.js.

The interface uses Element UI and Vue Router. This repository demonstrates the front-end workflow without a school database or live candidate records.
