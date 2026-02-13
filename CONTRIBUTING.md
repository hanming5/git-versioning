# Contributing to git-versioning

Thank you for your interest in contributing!

## Development Workflow

1.  **Fork** the repository on GitHub.
2.  **Clone** your fork locally.
3.  Create a **Feature Branch** (`git checkout -b feature/improved-calculation`).
4.  Make your changes.
5.  **Test** your changes (`npm run build`).
6.  **Push** to your fork and submit a **Pull Request**.

## Coding Standards

- **Language**: TypeScript.
- **Commits**: MUST follow [Conventional Commits](https://www.conventionalcommits.org/). This is critical as this tool itself uses these commits to calculate versions.
- **Logic**: Keep version calculation logic pure and separate from file system operations where possible.

## Project Structure

- `src/`: TypeScript source code.
- `commands/`: Gemini CLI slash command definitions.
