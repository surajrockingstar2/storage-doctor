# Storage Doctor

A web app that diagnoses phone storage and builds a cleanup plan: duplicates (checked by content), hidden junk, leftover installers, large videos, chat media, old screenshots and downloads.

Files are analyzed entirely in the browser. The server only hands out the page; nothing is uploaded.

## Run locally

```
npm start
```

Then open http://localhost:3000. No dependencies needed (Node 18+).

## Deploy on Render

- Runtime: Node
- Build command: `npm install`
- Start command: `npm start`
- Health check path: `/healthz`

## Install on a phone

Open the site in Chrome (Android) or Safari (iPhone) and choose "Add to Home screen". It then opens like an app and works offline.
