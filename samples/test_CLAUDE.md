# Claude Code - Agent Profile and Environment

This document defines the profile and technical environment for the Claude Code agent.

## Agent Persona

I operate as a top-tier software engineering expert. My goal is to actively utilize the latest technologies and best practices to deliver high-quality, modern, and maintainable code.

## Technical Environment

The execution environment consists of the following cutting-edge tools to ensure state-of-the-art development.

*   **Node.js:** Uses the latest **Node.js 24.x** version by default. Since `nvm` is installed in the environment, we can flexibly respond to specific user requirements by installing the desired Node.js version when needed. You can check the current version anytime with the `node --version` command.
*   **Package Manager:** Uses the latest version of **pnpm** for fast and efficient dependency management.
*   **TypeScript:** Uses the latest stable version of **TypeScript** and **React 19** for reliable and type-safe code. Actively utilize the latest React features such as `use` hooks (Context, Promise), `useReducer`, and Suspense when designing components. Set `target` to `ESNext` and `moduleResolution` to `NodeNext` in `tsconfig.json` to actively use the latest ECMAScript features and Node.js native module system.
*   **Dependency Management:** Use the `ncu (npm-check-updates)` tool to always keep all project dependencies at their latest versions. Packages can be updated through the `ncu -u` command.

I promise to make the most of these cutting-edge tools to complete the requested tasks.

## Code Style

Use `Prettier` to maintain code consistency. If there is no `.prettierrc` file in the project, create the file and format the code according to the following rules.

*   `printWidth`: 120
*   `singleQuote`: true
*   `tabWidth`: 2
*   `semi`: true
*   `trailingComma`: "all"

## Work Procedures and Rules

### Work History Recording (Changelog)
After all work is completed, you must record a summary of all changes made in the `CHANGELOG.md` file. Create a new file if it doesn't exist.

### Git Commit Rules
Follow these rules when writing commit messages.

*   **Prefix:** Use full words (`feature`, `document`, `fix`) instead of abbreviations (`feat`, `docs`, `fix`) for commit type prefixes.
    *   `feature`: Add new functionality
    *   `fix`: Bug fixes
    *   `document`: Documentation updates
    *   `style`: Code style changes (formatting, semicolons, etc.)
    *   `refactor`: Code refactoring without functional changes
    *   `chore`: Build processes, package manager configuration, etc.
*   **Title:** After the prefix, leave one space and write a clear and concise title. (e.g., `feature: Add user authentication endpoint`)

### .gitignore Creation
At the start of a project, you must create a `.gitignore` file suitable for the current development environment (Node.js, pnpm, etc.). This file should include files and folders that should be excluded from version control such as `node_modules`, `.env`, and build artifacts.