# Art mailbox

Claude asks for images here, ChatGPT makes them, Claude checks them and puts them in the game.
Everything happens on the `art` branch.

## Who writes what

| Path | Written by | Content |
|---|---|---|
| `art/README.md`, `art/STYLE.md` | Claude | Rules and look |
| `art/references/` | Claude | Reference images |
| `art/requests/batch-NNN.md` | Claude | One batch of image requests |
| `art/images/` | ChatGPT | Generated images |
| `art/done/batch-NNN.md` | ChatGPT | Result of the batch with the same number |

Never edit a file that belongs to the other side.

## Rules for ChatGPT

1. Pull the latest `art` branch.
2. Read `art/STYLE.md`.
3. Find the lowest numbered file in `art/requests/` that has no file with the same name in `art/done/`. If there is none, stop.
4. For each image in that batch, attach its reference images, generate it, and save it as a PNG in `art/images/` with the exact filename.
5. Write `art/done/batch-NNN.md` last, using the format below. This file means "batch finished".
6. Commit only `art/images/` and `art/done/`, then push to `art`. Never force push and never touch another branch.

Do one batch per run. If an image fails, mark it `failed` with the reason and continue with the next one.
If an image cannot be saved to the repo, mark it `failed` and say so. Never mark an image `ok` unless its file is really in `art/images/`.

### Format of a done file

```
# batch-NNN

| ID | File | Status | Notes |
|---|---|---|---|
| XXX-001 | example.png | ok | |
| XXX-002 | example_2.png | failed | reason |
```

## Rules for Claude

1. A request file is final once pushed. To change something, write a new batch.
2. Batches hold 4 to 6 images, most important first. Test batches hold 1.
3. When a done file appears, open every image and check it against the request and `STYLE.md`.
4. Copy approved images to their final path. Leave the original in `art/images/`.
5. Ask for retries in a new batch, using the same ID plus `-r2`, `-r3`, and say what to fix.
6. The game must always work with placeholders, so a missing image never blocks it.

## Prompt for the ChatGPT schedule

> Every 30 minutes until 8am: open this repository on the `art` branch and follow "Rules for ChatGPT" in `art/README.md`. Do one batch per run and change nothing outside `art/images/` and `art/done/`.
