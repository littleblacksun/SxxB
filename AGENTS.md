# Repository Guidelines

## Project Structure & Module Organization

This repository currently contains product and technical planning documents for the SxxB WeChat Mini Program:

- `memory-bank/design-document.md`: product scope, pages, data model, and local-storage behavior.
- `memory-bank/tech-stack.md`: recommended implementation stack and local storage architecture.
- `memory-bank/implementation-plan.md`: step-by-step implementation plan for AI developers.
- `memory-bank/progress.md`: implementation progress log.
- `memory-bank/architecture.md`: architecture notes and milestone updates.

No application source code exists yet. When implementation starts, use the structure recommended in `memory-bank/tech-stack.md`:

```text
miniprogram/
  pages/
  components/
  services/
  utils/
```

Keep product decisions in `memory-bank/design-document.md` and implementation choices in `memory-bank/tech-stack.md`.

## Build, Test, and Development Commands

There are no build or test commands yet because this is a documentation-only repository.

When the Mini Program is added, document commands here, for example:

- `npm test`: run unit tests for utility and store modules.
- `npm run lint`: check JavaScript style.
- WeChat DevTools: preview, debug, and upload the Mini Program.

Do not add commands that are not actually available in the repository.

## Coding Style & Naming Conventions

Use concise Markdown with clear headings and numbered lists for product requirements. Prefer repository-specific statements over generic guidance.

For future Mini Program code:

- Use JavaScript, WXML, and WXSS unless the tech stack changes.
- Use kebab-case for page and component folders, such as `expense-form/`.
- Use camelCase for JavaScript functions, such as `createExpense`.
- Keep storage logic in `services/expense-store.js`, not in page files.
- Store money as integer cents using `amountCent`.

## Testing Guidelines

No tests exist yet. When source code is added, prioritize tests for:

- Money conversion and formatting.
- Date range calculation.
- Category validation.
- Local storage read/write behavior.
- Expense filtering, pagination, and statistics.

Name tests after the module under test, for example `money.test.js` or `expense-store.test.js`.

## Commit & Pull Request Guidelines

This directory is not currently a Git repository, so no commit history conventions are available.

When Git is initialized, use short, imperative commit messages, for example:

- `Add local storage design`
- `Update technology stack`
- `Implement expense store`

Pull requests should include a clear summary, affected files, test results, and screenshots for UI changes.

## Architecture Notes

The current approved direction is a local-only WeChat Mini Program. Do not introduce cloud development, cloud functions, cloud databases, login, `openid`, or traditional backend services unless the product documents are updated first.

## Important Notice:

Before writing any code, you must fully read `memory-bank/architecture.md`.

Before writing any code, you must fully read `memory-bank/design-document.md`.

Before completing any major feature or milestone, you must update `memory-bank/architecture.md` and `memory-bank/progress.md`.
