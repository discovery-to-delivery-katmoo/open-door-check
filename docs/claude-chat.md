# Using Open Door Check in the Claude chat

This guide is for the Claude chat, at claude.ai or in the Claude app. Use it only if your builder has no chat that can see your project, or a developer built your app. It's a partial check, though: Claude sees only the files you give it, not your live settings.

**Why you have to connect your project first.** In your builder, Open Door Check runs where your project already is. The Claude chat is separate and can't see inside your builder, so you have to give it your project. There are two ways:

- **Link it from GitHub (best).** GitHub is a free website that keeps a copy of your project's code. Once your project is on GitHub, Claude reads it straight from there, so it always sees your latest version.
- **Upload a zip file.** A zip is one file holding a copy of your project. Use it if your project isn't on GitHub, for example if it's on GitLab or Bitbucket, which Claude can't link to. A zip doesn't update, so make a fresh one each time.

**Way 1: link it from GitHub**

If your project isn't on GitHub yet: first make a free account at [github.com](https://github.com). Then connect your project to it: in Lovable, click the **GitHub** button at the top and follow the steps. In any other builder, look for **GitHub** or **Git** in its menus or settings. If a developer built your app, ask them whether it's on GitHub.

1. In Claude, go to **Customize**, then **Connectors**, select **GitHub Integration** and click **Connect**. You only do this once.
2. Start a new chat. Click the **+** at the lower left of the message box, choose **Add from GitHub**, pick your project and click **Add repository**.
3. Open the [Claude instructions](https://raw.githubusercontent.com/discovery-to-delivery-katmoo/open-door-check/main/start/claude-chat.md), copy all of it, paste it into the message box, and press **Enter**.

Claude reads your latest version every time you run it. If Claude says it can't see your project's files, use a zip instead.

**Way 2: upload a zip file**

1. In Claude, open **Settings**, then **Capabilities**, and switch on code execution and file creation. Claude needs this to open zip files.
2. Download your project as a zip file:
   - **Lovable, paid plans:** open the **Code** tab and click **Download codebase** at the bottom of the file list.
   - **Lovable, free plan:** downloading isn't available, so use Way 1 instead.
   - **Bolt:** click your project's name at the top left, then **Export**, then **Download**.
   - **Any other builder:** look for **Export** or **Download** in its menus. If a developer built it, ask them for the project as a zip file.
3. If the zip is too big to upload, unzip it, delete the folder called `node_modules`, and zip it again (on a Mac, right-click the folder and choose **Compress**; on Windows, right-click it and choose **Send to**, then **Compressed folder**). Leave any file whose name starts with `.env` in: Open Door Check looks inside it for secret keys in the wrong place. The zip goes only into your own Claude chat.
4. Start a new chat in Claude.
5. Click the **+** at the bottom left of the message box and upload the zip file.
6. Open the [Claude instructions](https://raw.githubusercontent.com/discovery-to-delivery-katmoo/open-door-check/main/start/claude-chat.md), copy all of it, paste it into the message box and press **Enter**.

Other AI chats, such as ChatGPT or Gemini, can read projects from GitHub on some plans, but Open Door Check hasn't been tested with them.

[Back to the README](https://github.com/discovery-to-delivery-katmoo/open-door-check#readme)
