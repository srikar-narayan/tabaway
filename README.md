# tabaway
Tab summarizer for productivity.

Tabaway turns your open tabs into a to-do list, so you can close them without forgetting what you meant to do.

## Features
- Groups tabs into named tasks
- Suggests existing tasks for new tabs
- Combine, move, rename and reorder, with undo and redo
- Counts duplicate tabs and skips pages already saved

## Install
1. Download or clone this repo.
2. Go to `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select the `code` folder.
4. Click the Tabaway icon, then **Turn my tabs into tasks**.

The first run downloads the AI model, which can take a few minutes.

## Requirements
Chrome 138+, macOS 13+, Windows 10+ or Linux, about 22 GB of free disk space, and hardware that supports Chrome's built-in AI.

## Limitations
Tabaway runs on Gemini Nano, a small on-device model, so task names can sometimes be vague or inaccurate. In exchange, it's free, needs no API key, and never sends your tabs to an AI server. This is an MVP: a more capable cloud model would likely improve the results enough to make it a practical everyday extension, though with added cost and less privacy.
