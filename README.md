# How to choose how to learn

The website at https://learning.karasevych.com: a book on learning techniques, a six-session guide to it, a planner, practice cases and an audiobook.

- `public/index.html`: planner, audiobook player, techniques
- `public/guide/`: the six-session guide
- `public/book/`: the whole book as web pages
- `public/*.pdf`: the book, and the guide and book in one linked file
- `public/audio/`: one MP3 per chapter, and `book.json` with the text and timings

Static files. Vercel downloads this repository when it builds, so after a push, redeploy the `learning` project in Vercel. To make that automatic, connect the project to this repository in Vercel under Settings, Git.
