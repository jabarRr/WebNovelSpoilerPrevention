# Spoiler-Safe Web Novel Wiki

A wiki for web novels, starting with *Shadow Slave*, that only shows what has been revealed by the chapter you're on.

**Status:** planning. There is no app to run yet.

## How it works

1. You set your current chapter.
2. The server looks up only the facts revealed by that chapter.
3. Later facts are never sent to your browser, so they aren't hidden in the page either.

Every fact has the chapter it's revealed in and, optionally, the chapter it's replaced in. For example, a character might be "unknown" from chapter 10, an "ally" from 50 and a "traitor" from 200.

This prevents accidental spoilers. It doesn't stop anyone from skipping ahead on purpose.

## Planned for version 1

- One novel, with about 10 characters and 60 facts
- Character list and character pages
- Chapter slider that asks before moving to a later chapter
- Spoiler-safe search
- Guest use without an account, with optional login to save progress

## Planned stack

Next.js, TypeScript, Tailwind, Postgres on Neon, Prisma, Clerk and Vercel.

## Design diagrams

Open these at [excalidraw.com](https://excalidraw.com) or with the Excalidraw extension for VS Code.

1. [System overview](docs/diagrams/01-system-overview.excalidraw)
2. [One page request](docs/diagrams/02-page-request.excalidraw)
3. [How facts change over time](docs/diagrams/03-facts-over-time.excalidraw)
4. [Data model](docs/diagrams/04-data-model-option-a.excalidraw) (proposed)
5. [Changing chapter and logging in](docs/diagrams/05-changing-chapter-and-login.excalidraw)
6. [How leaks are caught](docs/diagrams/06-leak-tests.excalidraw)

## Content

Facts will be written in my own words, with no text copied from the novel or other wikis and no official artwork. This is an unofficial fan project.
