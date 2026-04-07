# High School Software Engineering Exercise

Welcome to this hands-on project! Here, you will learn the core practices of modern software development: Version Control (Git), Continuous Integration (CI), and Quality Assurance (QA).

## Part 1: Version Control with Git

In this project, you will use Git to track changes to a JavaScript calculator program.

**Instructions:**

1. **Initialize Git:** Open your terminal in this folder and run `git init`.
2. **First Commit:** Stage the files (`git add .`) and commit them (`git commit -m "Initial commit"`).
3. **Branching:** Create a new branch for a feature (`git branch add-power-function` then `git checkout add-power-function`).
4. **Develop:** Add a new function in `src/calculator.js` (e.g., `power(a, b)`).
5. **Commit:** Stage and commit your new changes on your branch.

## Part 2: Continuous Integration (CI)

We have provided a GitHub Actions workflow in `.github/workflows/ci.yml`.

**Instructions:**

1. Push your repository to GitHub.
2. Go to the "Actions" tab in your GitHub repository.
3. Every time you push a commit or open a Pull Request, GitHub will automatically create an environment, install dependencies, and run your tests!
4. Try breaking the code to see how the CI pipeline lets you know the build failed (red X), and then fix it to see it pass (green check mark).

## Part 3: Quality Assurance (QA)

We use `Jest` for unit testing and `ESLint` for linting/style checking.

**Instructions:**

1. Install dependencies locally: `npm install`.
2. Check your code style (Linting): Run `npm run lint`. Fix any formatting issues it reports to write clean code!
3. After adding your new `power(a, b)` function to the calculator, open `tests/calculator.test.js`.
4. Write a new unit test for your function (e.g., `test('calculates power', () => { ... });`).
5. Run your tests locally: `npm test`.
6. Commit your new tests and push them to GitHub. Ask a peer to review your code through a Pull Request!

## Submission Instructions

Submit a GitHub link with:

- **Version Control:** Submit the project repository, demonstrating the use of Git for version control, including branching and merging.
- **CI Pipeline:** Submit the configuration for the CI pipeline that automatically runs tests and builds.
- **QA Report:** Submit a brief report outlining the unit tests written, any code style issues detected by the linter, and a summary of code reviews conducted.

## Short Reflection Report (200–300 words)

What challenges did you face while learning Git, CI, and QA tools?
How did the CI pipeline help streamline the development process?
How did version control and QA practices improve the collaboration and quality of your code?
