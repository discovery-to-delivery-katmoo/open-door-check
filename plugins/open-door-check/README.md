# Open Door Check

Find what's left open before real users arrive.

A free security check for apps built with AI tools such as Lovable, Bolt or Cursor, or built any other way. It reads your project, changes nothing, and tells you in plain words what could let strangers in: secret keys in the wrong place, data anyone can read, files anyone can download, admin actions anyone can call. For each problem you get a ready-made prompt to fix it, or a note that a second pair of eyes is needed.

On a small app it takes a few minutes. You don't need to know how to code, and it's free. It runs in your own AI tool, so it uses that tool's normal allowance.

Built with Lovable? Your database is Supabase (Lovable calls it Lovable Cloud), which the check covers in detail.

## What you need

- **An app you've already built**, or started building. The check reads your app's project, so it comes after building, not before.
- **An AI tool to run it in:** usually the builder you made your app with, such as Lovable, Bolt, Cursor or any other builder with a chat. Claude and Claude Code work too. How to use each one is below.

## How to use it

You don't need to install anything. You copy one page of instructions and paste it into one of the tools below.

**What you paste:** just the instructions, a page of plain text. Each tool's section below has the link to it. There's nothing else to add, and nothing to upload, except in the Claude chat (see its section).

Before you start: the check only reads your project. In Lovable, Bolt and Cursor it runs in the mode that can only chat, not change anything. If it finds itself in a mode that could change your app, it stops and asks you to switch.

Jump to your tool: [Lovable](#lovable), [Bolt](#bolt), [Cursor](#cursor), [Any other builder](#any-other-builder), [Claude chat](#claude-chat-claudeai), [Claude Code](#claude-code).

### Lovable

1. Open your project in Lovable.
2. Switch the chat to **Chat** mode. Click the mode picker next to the message box and choose **Chat** ("Ask anything, explore ideas"). Not Build, and not Plan.
3. Open the [Lovable instructions](https://raw.githubusercontent.com/discovery-to-delivery-katmoo/open-door-check/main/start/lovable.md). A page of plain text opens.
4. Copy all of it: press **Ctrl+A**, then **Ctrl+C** (on a Mac, **Cmd+A**, then **Cmd+C**).
5. Go back to Lovable, click in the message box, paste (**Ctrl+V** or **Cmd+V**) and press **Enter**.

### Bolt

1. Open your project in Bolt.
2. Click **Plan** next to the message box so it turns blue. In older versions of Bolt this is called **Discussion** mode. It can't change your code.
3. Open the [Bolt instructions](https://raw.githubusercontent.com/discovery-to-delivery-katmoo/open-door-check/main/start/bolt.md) and copy all of it (**Ctrl+A**, then **Ctrl+C**; on a Mac, **Cmd+A**, then **Cmd+C**).
4. Paste it into Bolt's message box and press **Enter**.

### Cursor

1. Open your project in Cursor.
2. Start a new chat (**Ctrl+I**, or **Cmd+I** on a Mac).
3. Before you type anything, click the mode menu in the message box (it usually says **Agent**) and choose **Ask**. Do this in a new chat rather than switching halfway through one, because Cursor doesn't always pick up a change of mode mid-chat.
4. Open the [Cursor instructions](https://raw.githubusercontent.com/discovery-to-delivery-katmoo/open-door-check/main/start/cursor.md), copy all of it, paste it into the chat and press **Enter**.

### Any other builder

Most AI app builders, such as Replit, v0, Windsurf or Base44, have a chat that can see your project. You can run Open Door Check there.

1. Open your project in your builder.
2. If its chat has a mode that only plans, asks or discusses, switch to it. If you can't find one, carry on: Open Door Check tells the builder not to change anything, and to stop and ask you if it could.
3. Open the [instructions](https://raw.githubusercontent.com/discovery-to-delivery-katmoo/open-door-check/main/start/other.md). A page of plain text opens. Copy all of it, paste it into your builder's chat and press **Enter**.

These builders haven't been tested. After you press **Enter**, it should start by naming your app's screens or parts. If it says it can't see your files, or names things your app doesn't have, use the Claude chat instead.

### Claude chat (claude.ai)

Use this only if your builder has no chat that can see your project, or a developer built your app. The Claude chat can't see inside your builder, so you first give it your project, from GitHub or as a zip file. Follow the [step-by-step guide for the Claude chat](https://github.com/discovery-to-delivery-katmoo/open-door-check/blob/main/docs/claude-chat.md).

### Claude Code

Claude Code is Anthropic's tool for building apps in code. It's separate from the Claude chat. If you use it, type each line into it and press **Enter** after each one:

```
/plugin marketplace add discovery-to-delivery-katmoo/open-door-check
```

```
/plugin install open-door-check@open-door-check
```

```
/open-door-check:run
```

While the check runs, Claude Code's tools for changing files are switched off.

### What happens next

1. It first says it will only read your project, then works through it. It doesn't ask you questions along the way.
2. On a small app this takes a few minutes. On a big one it can take 10 minutes or more.
3. The report appears in the chat. The part called "What the result means" tells you which problems to fix first. The last line says "Report complete (7 of 7 parts)". If you don't see it, type **continue**.
4. **Save the report** before you do anything else: copy it into a document of your own (Google Docs, Word, Notes). Keep it private, because it describes where your app is open.
5. **To fix something:** switch your tool back to its normal mode (in Lovable, choose **Build**; in Bolt, switch **Plan** off; in Cursor, choose **Agent**). Copy one fix prompt from the report, paste it and send it. Do one fix at a time. Then check your app still works: sign in, open the pages you use most, and try the thing the fix changed. Then do the test the report gives for that fix. If you ran the check in Claude, paste fixes into the tool you build with. In Claude Code, paste them into a new, normal chat.
6. **If something in the report doesn't make sense,** paste that part back into the same chat and ask "explain this in plain words".

If it stops partway, for example because you hit your tool's usage limit, wait until the limit resets and type **continue**.

## What you get back

A plain-language report in the chat. It starts with a short result like this:

> Found: 8 launch blockers (4 with a fix prompt, 4 needing a second pair of eyes). Do these first: L1, L2, L4.
>
> The other checks found nothing in what could be checked. This isn't a guarantee that your app is secure.

Then each problem gets its own section. The technical part is evidence for a developer; you can skip it. Here is one, shortened:

```markdown
### L3 · Everyone can read every person's private notes
What could happen: anyone, even someone not signed in, can read the private notes each person writes about their bookings.
How sure: seen in the code, not confirmed in the live app
Evidence: supabase/migrations/20261101000000_init.sql, lines 24, 32 and 33:
  -- Private notes each person writes about their bookings
  create policy "Notes are readable" on public.notes
    for select using (true);
Latest change checked: no later changes
[The full report then gives a fix prompt to paste, a test to check the fix worked (sign in as two test accounts and check each sees only its own notes), and how to undo the fix.]
```

See a full example report: [examples/supabase-leaky-report.md](https://github.com/discovery-to-delivery-katmoo/open-door-check/blob/main/examples/supabase-leaky-report.md). It comes from a test app with open doors put in on purpose.

A report with problems can run to several pages.

Each finding says how sure the check is:
- **Seen in the code:** the code itself shows the problem. It isn't confirmed in your live app.
- **Likely:** the code points to a problem, but the deciding part is a setting outside the code.
- **Couldn't check from code:** the answer lives in a settings page, such as your database's (Supabase or Lovable Cloud); the report says where to look.
- **Not found:** nothing turned up in what was read.

On a big app, the check may read only part of your project. Look for "Read in full: X of Y" near the top. A clean result after a short look means little.

## Example prompts

The instructions are all it needs, but you can say what's on your mind under them. In Claude Code, type the same after `/open-door-check:run`.

- **Before you publish:** `I'm about to publish. Check who can get into my app and its data.`
- **After adding payments:** `I've just added payments. Can anyone see or change another person's orders?`
- **After adding sign-in:** `People can now sign in. Check that each person sees only their own records.`

## When you need a second pair of eyes

Some fixes could lock people out, or depend on how your product works: shared data, teams, roles, payment logic, or AI that takes actions. For those, the report says so instead of giving a fix prompt, and gives you one question to ask. Send an experienced developer the finding, its evidence and a link to this checklist, with that question.

Don't know one? Freelance sites list developers who review security for apps built on Supabase or Firebase. Ask for a short, paid review of the specific findings rather than a full audit.

## What it checks

**Launch blockers** (fix these before real users arrive):

- L1 · Secret keys are only on the server
- L2 · The database isn't open to anyone
- L3 · Each person sees and changes only their own data
- L4 · Files are protected
- L5 · Admin pages and actions are protected on the server
- L6 · Payment confirmations are real
- L7 · AI spending and actions are limited
- L8 · Sign-in is set up safely

**When you have time:** input checked on the server, safe display of what people type, security headers, which sites can call your app, error messages, package updates, AI instructions, Google key restrictions, Firebase App Check, whether your project is public in the builder, and your platform's own scanner.

It knows Supabase and Firebase in detail, and apps that call an AI model. If your app uses something else, the report says what it couldn't cover.

## What it doesn't do

- It doesn't prove your app is secure. It finds common open doors in your code.
- It doesn't test your live app, sign in, or contact anything outside your project.
- It doesn't change anything. Fixes are prompts you choose to paste.
- Testing a fix is up to you. Use test accounts and test mode only, never real people's accounts or real payments.

## Works with the other checks

[Safety Net Tests](https://github.com/discovery-to-delivery-katmoo/safety-net-tests) checks that changes don't break what already works. [UX Check](https://github.com/discovery-to-delivery-katmoo/ux-check) checks that people can understand and use your app. [Open Door Check](https://github.com/discovery-to-delivery-katmoo/open-door-check) checks who can get into your app and its data. All three only read your project.

## Part of Discovery to Delivery

Open Door Check is one of a set of free tools, one for each step of building a product, from first idea to release. See them all at [kathrynmoore.eu](https://www.kathrynmoore.eu/#products).

If it saved you time or trouble, you can support future tools through [GitHub Sponsors](https://github.com/sponsors/katmoo-works).

## Privacy

Open Door Check doesn't collect, store or send anything. It runs inside the AI tool you already use, which reads your project, so that tool's own privacy terms apply. The report appears only in your chat, and in any document you copy it into. Nobody else sees it unless you share it.

The report may describe weak spots in your app. Please don't post screenshots of it.

## About

Made by Kat Moore. Version 0.1.8, December 2026. See [CHANGELOG.md](https://github.com/discovery-to-delivery-katmoo/open-door-check/blob/main/CHANGELOG.md) for what changed.

You can use it for free on your own apps, and on apps you build or fix for clients, including as part of paid work. You can share and adapt it, with credit. What you can't do is sell it, or sell checks or reports made with it as your own product or service. Licence: [CC BY-NC 4.0](https://github.com/discovery-to-delivery-katmoo/open-door-check/blob/main/LICENSE), with this added permission from Kat Moore.
