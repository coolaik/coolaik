# CoolAik Privacy Policy

Effective date: 31 December 2026

CoolAik is a voice keyboard for Android. This policy explains what happens to your information when you use it.

## In short

- CoolAik uses the internet for **one thing only, and only if you set it up**: changing your text with an AI service
  that you choose and give your own API key for (OpenAI, Claude, Gemini, Mistral, Groq or OpenRouter). Unless you do that, CoolAik sends nothing
  anywhere. There is no account, no advertising and no analytics. The developers never receive anything you say or type.
- CoolAik keeps a **clipboard history** of your recent copies **on your phone only**. You choose how many, pin the ones to
  keep, or turn it off.
- Your speech is turned into text by **your phone's speech recognition service** (on most phones, Google's). That
  service may process your voice on its own servers, under its own privacy policy. Some languages it understands on the
  phone itself instead (see below).
- When you ask CoolAik to **change your text**, by voice or with a prompt you saved, the text is rewritten by
  **Gemini Nano on your phone**, Google's AI that is part of Android on some phones. If you chose an AI service on
  the internet instead, the text goes to that service and nowhere else.

## What CoolAik handles, and where it stays

| What | When | Where it goes |
|---|---|---|
| Your voice | Only while you hold or lock the mic (a tap locks it, another one stops it) | Passed to your phone's speech recognition service, which returns the text. In some languages, such as Persian, CoolAik records the sound itself to pass it on (see below). It never saves the sound, and never sends it over the internet itself. |
| Text in the field you're editing | While you use the keyboard | CoolAik reads the text around the cursor (up to 5,000 characters on each side) to delete words, add spaces between dictations, and find what Undo has to change. It remembers its own recent edits in memory so Undo and Redo work, from version 0.6.8 on for the last ten text fields you were in, also after you closed the keyboard. Edits in password fields are forgotten when you leave the field. That memory is never saved, and it is gone when Android ends the keyboard. |
| Text you ask to change | When you slide the mic sideways and say what to change, when you tap the key that applies an AI skill, each time you finish dictating unless you switched that off (to look for misheard words, too: see below), and, only if you switched that on, each time you finish a sentence | The text in the field, the part you selected, or the sentence you just dictated with up to 200 characters of the text right before it, goes with your instruction to Gemini Nano, the AI model on your phone, or to the AI service you chose in settings (see below), which returns the new text. The name the app gives the field, such as "First name", can be sent along with your text. CoolAik puts it in place of the old one and remembers the old one in memory, so Undo can bring it back. Nothing is saved. Text in password fields is never handed over. |
| The name of the field you are in | When your text goes to the AI, and only if you switched on "Read field names in more apps" and allowed it in Android's accessibility settings | Android's accessibility service tells CoolAik what the field is called, such as "First name", and whether it has several lines. The name goes to the AI with your text (see above). CoolAik uses nothing else from the screen, saves nothing of it and leaves password fields alone. You can switch it off in CoolAik's settings at any time. |
| Clipboard | When you tap Paste | The last thing you copied is inserted into the text field. |
| Clipboard history | When you copy text while CoolAik is your keyboard | Your last 50 copied texts (or the number you choose in CoolAik's settings, or none) are kept on your phone so you can paste them again. Copies that apps mark as sensitive, such as passwords from a password manager, are never kept. Nothing is sent anywhere. Removed when you clear the history, turn it off, clear the app's data or uninstall it. A copy you pin stays when you clear the history or turn it off, until you remove it, clear the app's data or uninstall it. |
| Your settings: speech language, recently used emoji, theme, the keys you chose and made, your own AI skills | When you change them | Saved on your phone only. Removed when you clear the app's data or uninstall it. |
| Your API key, if you add one | When you choose an AI service on the internet | Saved on your phone only, encrypted with a key that Android's keystore holds. Sent only to the service it belongs to, with each request. Removed when you delete it in settings, clear the app's data or uninstall the app. |
| The keyboards on your phone | When you use the key that switches to a keyboard with letters | CoolAik asks Android which other keyboards are switched on, to find one in the mic's language. The list isn't saved or sent anywhere. |

## Speech recognition by your phone

CoolAik uses Android's built-in speech recognition (`SpeechRecognizer`). On most phones that's provided by Google, which
may send your audio to Google to turn it into text. That processing is covered by the provider's privacy policy. For
Google, that's https://policies.google.com/privacy. CoolAik uses the speech service set
as the default in your phone's settings. If that one doesn't work, CoolAik tries the other speech services installed on
your phone, Google's first, and keeps using the one that works.

For some languages, Google's speech service can also turn speech into text on the phone itself (from version 0.6.6, on
Android 13 or newer). If such a language is on your phone, CoolAik asks that service to work without the internet for it.
If it can't, CoolAik uses the service's online recognition instead. If the language isn't on your phone yet, CoolAik
offers it once, and in its settings (Voice); Google's service downloads it only after asking you.

Usually the speech service listens to the microphone itself. In some languages it misses parts of longer dictations.
In Persian, and in any other language where CoolAik notices this, CoolAik (from version 0.4.13, on Android 13 or newer)
records the sound itself, only while the mic is held or locked, and passes it to that same speech service in short
pieces. The sound is held only in the phone's memory, is never saved to a file, and goes nowhere else.

## Changing text with AI (Gemini Nano)

On phones that have it, CoolAik can rewrite your text when you say what to change. It uses Gemini Nano, an AI model
that Google provides as part of Android (a system service called AICore) and that runs on the phone itself. CoolAik
hands it the text and your instruction, and gets the new text back. The instruction itself is heard like any other
dictation, by your phone's speech recognition service (see above).

You can also write instructions of your own (AI skills) in CoolAik's settings, such as "fix the grammar and
punctuation". They are saved on your phone. A key on the keyboard hands your text and one of them to Gemini Nano in
the same way. When you write such an instruction, or tap "Pick with AI", Gemini Nano also gets it, to find an emoji
that fits it. From version 0.5.3, your text is also changed by itself each time you finish dictating, in every app
except in password fields: CoolAik hands over the text in the field with your default instruction, at first the one
that comes with CoolAik, which cleans up dictated text. If you don't want that, take away the tick at "When the mic
stops" under "Run ticked skills automatically" in settings (AI). If you tick "After each sentence" there, it happens
with every sentence you dictate, too.
(Up to version 0.6.1, these were two switches, "Apply it when the mic stops" and "Check each sentence while I talk".)
A single sentence is handed over with up to 200 characters of the text right before it, so that the AI
understands it better. You can turn all AI features off in settings. Google's privacy policy applies to Gemini Nano:
https://policies.google.com/privacy. On phones without Gemini Nano this feature works only with an AI service you set
up yourself (next section); otherwise no text is handed over.

From version 0.6.8, CoolAik also hands Gemini Nano the last sentences you dictated each time you finish, up to 600
characters, to find words that the microphone may have misheard, to put a line under them and to offer you others. This happens only with
Gemini Nano, on the phone itself, never with an AI service on the internet, and not in password fields. Nothing is
saved. It stops when you turn off "Change text with AI" in settings.

## Changing text with an AI service on the internet (optional)

In CoolAik's settings you can choose OpenAI, Claude (Anthropic), Gemini (Google), Mistral, Groq or OpenRouter instead
of Gemini Nano, and enter an API key of your own for it. This is off until you do. Then, each time text is changed as
described above, CoolAik sends that text and your instruction straight from your phone to the service you chose (also
by itself when you finish dictating, unless you switched that off), over an encrypted connection, together with your
API key, and gets the new text back. The service also gets an instruction you write in settings, to find an emoji for
it, and the words of the voice commands when you tap the button that translates them. Nothing goes to the developers
of CoolAik, and nothing is sent at any other time. Text in password fields is never sent.

What the service does with the text is covered by its own terms and privacy policy, and by your account with it:
OpenAI (https://openai.com/policies/privacy-policy), Anthropic (https://www.anthropic.com/legal/privacy), Mistral
(https://mistral.ai/terms), Google (https://ai.google.dev/gemini-api/terms), Groq
(https://console.groq.com/docs/your-data), OpenRouter (https://openrouter.ai/privacy). With a free Gemini key,
Google uses what is sent to improve its products, and people there may read it; with a paid key, it doesn't.
OpenRouter passes your text on to the company that runs the model you chose; some of them, mostly for free models,
learn from it, which you can forbid in your OpenRouter privacy settings. Paid keys are billed by the service for
each request. To stop, choose "Gemini Nano, on this phone" in the same place, or delete the key.

## Emoji

To show the newest emoji, the emoji panel may ask Google Play services on your phone for an up-to-date emoji font.
That request contains no text you type.

## Permissions

- **Microphone**: for dictation, used only while the mic is held or locked.
- **Internet**: only to reach the AI service you chose, if you chose one. Android grants this permission to apps
  without asking, so CoolAik can't ask for it only then; it is not used for anything else.
- **Accessibility service** (from version 0.5.0): only if you switched on "Read field names in more apps", to see what the field you are in is for. It is off until you
  allow it in Android's settings, and it is not used for anything else.

## Android's keyboard warning

When you turn on any keyboard that isn't built into your phone, Android warns that it "may be able to collect all text
you type". CoolAik doesn't store what you type or say. The only text it keeps is your clipboard history and the copies
you pinned, on your phone, and it sends text nowhere, unless you chose an AI service on the internet (see above).

## Links you open

The app's About screen links to GitHub, for bug reports, the wishlist and the project's page. If you open them, GitHub's
privacy policy applies. A new bug report is pre-filled with the app version, Android version and phone model, which you
can change or delete before you send it.

## Children

CoolAik doesn't collect personal information from anyone, including children.

## Changes

If this policy changes, the new version will be published at this address with a new effective date.

## Contact

Open an issue at https://github.com/coolaik/coolaik/issues, or email the developer address shown on CoolAik's Google
Play page.
