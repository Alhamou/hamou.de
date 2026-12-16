---
title: How Mousify opens files, clicks and types on your Mac by voice
short_title: Mousify
seo_title: Mousify brings English and Arabic voice control to the Mac
description: Mousify is an open-source Mac app that takes voice commands in English and Arabic. It reads the active window, clicks, types and shows answers in a small panel.
kicker: Open source tool
dek: “Open the latest screenshot on my desktop.” Then, once it appears, “Show me the one before that.” Mousify remembers which file it just opened, so you can keep going without saying the filename. A second pointer shows where it clicks, and its answers appear in writing.
keywords: Mousify, Mac voice control, Arabic voice commands, Syrian Arabic, macOS Accessibility, Swift, Gemini, OpenAI
product_line: An open-source voice assistant for Mac that reads the active window and acts on English or Arabic commands using your own Google or OpenAI API key.
requirements: macOS 14 or later · Apple silicon · Gemini or OpenAI API key · Microphone and Accessibility permissions · MIT license
---

## Which screenshot is “the one before that”?

Imagine taking a dozen screenshots while testing an app. You want the one just before an error appeared. The filenames all look alike, but you remember the order.

Tap the right `⌥ Option` key once and ask Mousify to open the latest screenshot on your desktop. Pause, and it gets to work. Tap again and say “Open the one before that.” Mousify keeps a short record of what you asked, what it did and where it ended up. That gives it a reference point for “before.”

You can also ask a question about the window in front of you. On a page listing several products, try “Which one is cheapest?” If Mousify can read the names and prices, it can show the answer in a small panel you can drag anywhere on screen. Even when you speak, the reply stays in writing.

## What Mousify can see

Mousify uses the macOS Accessibility API to build a text description of the active window. It might contain a filename in Finder, the label on a button and the position of a text field. Mousify assigns each item a number so the model can select a button by its ID.

When the model chooses a button, Mousify first tries to press it through Accessibility. A black arrow with a white outline glides to the target so you can follow along. If an action requires a simulated mouse click, the app puts your pointer back where it was.

That approach has limits. Mousify can find a photo by its filename and date without knowing what the photo shows. If another app draws its own buttons and supplies no labels, Mousify may have trouble telling them apart.

## When does it ask for permission?

The shield menu offers four confirmation modes. In the default **Balanced** mode, Mousify asks for approval when it recognizes an action such as sending a message, moving a file or deleting it. **Careful** adds prompts for actions such as saving and closing windows.

If it picks the wrong file, tap the right `⌥` key or the stop button in the panel to interrupt the task. You can then narrow your request to a particular filename or time.

## What leaves your Mac?

According to the [project documentation](https://github.com/Alhamou/mousify#privacy), Mousify sends your voice while listening and a text description of the window to Google or OpenAI, depending on the engine you select. It uses your own API key, and your provider may charge for usage.

That text can include filenames and messages. When you ask Mousify to read a page, it can also retrieve text beyond the part currently in view. Keep that in mind before using it with private documents.

## Installation and a first command

Download the DMG from [GitHub Releases](https://github.com/Alhamou/mousify/releases/latest) and drag Mousify into Applications. It runs on Apple silicon Macs with macOS 14 or later. Follow the instructions in the repository to configure a Gemini or OpenAI key, then grant Microphone and Accessibility access.

For a first try, say “Open Notes,” then “Type a shopping list.” Watch the pointer and the panel to see where the text will go. Emad Alhamou publishes the [Swift source code](https://github.com/Alhamou/mousify) under the MIT license.

<!-- faq -->
## Frequently asked questions

### Does Mousify understand Syrian Arabic?

Yes. It supports commands in English and Arabic, including Syrian expressions such as “سكّرها” (close it) and “اللي بعدها” (the next one). You can choose the interface language from the menu bar.

### Can I type a request?

Yes. Select the keyboard icon in the panel, type a request and press Return. The answer appears in the same panel.

### Does Mousify work offline?

It needs an internet connection and your own API key. You can switch between Gemini Live, Gemini Flash and OpenAI Realtime in the shield menu.

### How does Mousify differ from Haki?

[Haki](/articles/haki/) transcribes your words at the cursor. Mousify interprets them as a request. It can open an app and type in it, or answer a question about the active window.
