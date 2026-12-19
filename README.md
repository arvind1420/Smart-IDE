# Smart IDE

Smart IDE is VS Code with an AI assistant called **Smart AI** built in. It chats about your code, edits it in place, and runs agent tasks that change files and run commands for you, with whichever model you choose: Claude, OpenAI, Gemini, OpenRouter, or models that run on your own computer with Ollama. Everything you know from VS Code still works, including your extensions and settings.

> **Early beta.** Smart IDE is for individual developers, for personal and non-commercial use only, until 30 June 2027. Commercial use of any kind, including work for an employer, a client or any business, is strictly prohibited. By downloading or using it you agree to the [Smart IDE Early Beta License](LICENSE.txt).

## Download

**[Download Smart IDE for Windows](https://github.com/arvind1420/Smart-IDE/releases/latest/download/SmartIDESetup.exe)** (64-bit, about 300 MB)

**[Download Smart IDE for Mac](https://github.com/arvind1420/Smart-IDE/releases/latest/download/SmartIDE-darwin-arm64.zip)** (Apple silicon: M1 and later, about 300 MB). *New: the Mac version hasn't been widely tested yet.*

These links always get the newest version. Older versions are on the [Releases](https://github.com/arvind1420/Smart-IDE/releases) page.

You need Windows 10 or 11, 64-bit, or a Mac with Apple silicon.

## Install on Windows

1. Run `SmartIDESetup.exe`.
2. If Windows shows **Windows protected your PC**, click **More info**, then **Run anyway**. The installer isn't code-signed yet, so Windows doesn't recognise it.
3. Click through the installer. It installs for your user only, into `%LOCALAPPDATA%\Programs\Smart IDE`, so you don't need administrator rights.
4. Smart IDE starts when it's done. You'll also find it in the Start menu.

## Install on Mac

1. Double-click `SmartIDE-darwin-arm64.zip` to unzip it, and drag **Smart IDE** into your **Applications** folder.
2. Open it. The Mac version isn't signed with an Apple developer certificate yet, so the first time macOS says it can't check the app. Right-click **Smart IDE** in Applications, choose **Open**, then **Open** again. On newer macOS versions, if there's no **Open** button, go to **System Settings > Privacy & Security**, scroll down, and click **Open Anyway** next to Smart IDE.

## Get started

The first time you open Smart IDE, a message in the bottom-right corner asks you to connect a model:

- **Set API Key** if you use a hosted model (Claude, OpenAI, Gemini, OpenRouter and so on). Your key is kept in Windows Credential Manager or the macOS Keychain, never in a settings file.
- **Use Ollama (Local)** if you run models on your own computer with [Ollama](https://ollama.com).

Then open the chat and ask something about your code.

## Updates

On Windows, Smart IDE keeps itself up to date. It checks for a new version when it starts and then every hour, and downloads it in the background. When it's ready, an **Update** button appears at the top right of the window; click it when it suits you. To check now, click the gear at the bottom left and choose **Check for Updates...**.

The Mac version doesn't update itself yet. To update, download the new zip and replace the app in Applications; your settings, extensions and keys stay.

---

*This branch also serves Smart IDE's update feed from https://arvind1420.github.io/Smart-IDE. The `api/` folder and `releases.json` are read by the built-in updater; please don't edit them by hand.*
