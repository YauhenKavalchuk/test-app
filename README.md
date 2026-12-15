# Quiz CLI

Quiz CLI is an interactive terminal quiz game for learning and reviewing JavaScript, Node.js, and general programming concepts. Choose a category and question count, answer multiple-choice questions, and review your results and any incorrect answers.

## Features

- Three quiz categories: JavaScript Basics, Node.js Fundamentals, and General Programming.
- Five questions in each category, with answer choices and explanations.
- Select all questions in a category, or choose 3 or 5 when available.
- Shuffled question order, a progress indicator, score and performance summary, and review of incorrect answers.
- Interactive terminal input and ANSI-colored output, implemented using Node.js built-ins without external package dependencies.
- Option to play another round.

## Requirements

- Node.js 18 or newer.
- An interactive terminal for answering prompts.

## Getting started

Clone or download the repository, then run the game from the project root:

```sh
npm start
```

You can also start it directly with Node.js:

```sh
node index.js
```

No package installation step is required; the project declares no external dependencies.

## Playing

Follow the prompts in the terminal to:

1. Choose a quiz category.
2. Choose the number of questions.
3. Enter the number corresponding to each answer choice.
4. Review your score, explanations, and any incorrect answers.
5. Choose whether to play again.

## Project structure

```text
.
├── data/
│   └── questions.json   # Categories, questions, choices, answers, and explanations
├── src/
│   ├── colors.js        # ANSI terminal color and style helpers
│   ├── input.js         # Interactive prompts using Node.js readline
│   └── quiz.js          # Question flow, scoring, progress, and results
├── index.js             # Application entry point
└── package.json          # Project metadata and npm scripts
```

## Testing

The package defines `npm test` as `node --test`:

```sh
npm test
```

No test files are currently listed in the repository, so this command does not represent an existing test suite.

## License

This project declares the MIT license in `package.json`.
