# Smart IDE

Smart IDE is VS Code with an AI assistant called **Smart AI** built in. It chats about your code, edits it in place, and runs agent tasks that change files and run commands for you, with whichever model you choose: Claude, OpenAI, Gemini, OpenRouter, or models that run on your own computer with Ollama. Everything you know from VS Code still works, including your extensions and settings.

## Download

**[Download Smart IDE for Windows](https://github.com/arvind1420/Smart-IDE/releases/latest/download/SmartIDESetup.exe)** (64-bit, about 300 MB)

This link always gets the newest version. Older versions are on the [Releases](https://github.com/arvind1420/Smart-IDE/releases) page.

You need Windows 10 or 11, 64-bit.

## Install

1. Run `SmartIDESetup.exe`.
2. If Windows shows **Windows protected your PC**, click **More info**, then **Run anyway**. The installer isn't code-signed yet, so Windows doesn't recognise it.
3. Click through the installer. It installs for your user only, into `%LOCALAPPDATA%\Programs\Smart IDE`, so you don't need administrator rights.
4. Smart IDE starts when it's done. You'll also find it in the Start menu.

## Get started

The first time you open Smart IDE, a message in the bottom-right corner asks you to connect a model:

- **Set API Key** if you use a hosted model (Claude, OpenAI, Gemini, OpenRouter and so on). Your key is kept in Windows Credential Manager, never in a settings file.
- **Use Ollama (Local)** if you run models on your own computer with [Ollama](https://ollama.com).

Then open the chat and ask something about your code.

## Updates

Smart IDE keeps itself up to date. It checks for a new version when it starts and then every hour, and downloads it in the background. When it's ready, an **Update** button appears at the top right of the window; click it when it suits you. To check now, click the gear at the bottom left and choose **Check for Updates...**.

---

*This branch also serves Smart IDE's update feed from https://arvind1420.github.io/Smart-IDE. The `api/` folder and `releases.json` are read by the built-in updater; please don't edit them by hand.*
