# Fast Results — Exam Evaluation Interface

A lightweight web interface for submitting written answers to an exam-evaluation backend and viewing the returned evaluation workflow.

## Project Overview

This repository contains the browser-facing interface in `index.html`. The separate API and database implementation live in [Fast-Results-Backend](https://github.com/joyghatak/Fast-Results-Backend).

## Components

- **Frontend:** HTML, CSS, and browser JavaScript in `index.html`.
- **Backend:** Node.js and Express API in the companion repository.
- **Database:** MongoDB through Mongoose in the backend.

## Run Locally

Because this repository currently contains a standalone HTML entry point, you can open `index.html` in a browser or serve the directory with a local static server.

For example, with Python installed:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

The frontend needs the companion backend running and its API endpoint configured correctly for submission and ranking features to work. Review the frontend source and backend README for the current integration settings.

## Related Repository

- [Fast Results Backend](https://github.com/joyghatak/Fast-Results-Backend)

## Current Evaluation Logic

The companion backend currently uses a transparent keyword-matching heuristic for six answer fields. It counts configured keywords and caps each answer score at five marks. This is a prototype scoring approach, not a semantic evaluator or a validated automated grading model.

## Limitations

- Keyword presence does not establish whether an answer is correct, complete, or well reasoned.
- Synonyms, spelling variations, context, and negation may not be handled reliably.
- Do not use the current scoring logic for consequential academic decisions without human review and a validated assessment process.

## Development Notes

Keep API URLs and environment-specific settings out of hard-coded public source where possible. Do not commit credentials, student records, or private assessment data.
