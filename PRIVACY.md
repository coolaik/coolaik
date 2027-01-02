# CoolAik Privacy Policy

Effective date: 2 January 2027

CoolAik is a voice keyboard for Android. This policy explains what happens to your information when you use it.

## In short

- CoolAik uses the internet **only if you set it up**: to change your text with an AI service that you choose and give
  your own API key for (OpenAI, Claude, Gemini, Mistral, Groq or OpenRouter), or, from version 0.8, for a CoolAik
  account. Unless you do one of these, CoolAik sends nothing anywhere. There is no advertising and no analytics.
- **No account required.** An account is optional. If you sign in with Google (from version 0.8), we keep your **name and email address**,
  your plan, how many AI changes you used, and your backup if you make one. If you then choose CoolAik AI, your
  text goes through our server to the AI, and we don't keep it. You can delete the account in the app at any time
  (see "Your CoolAik account").
- CoolAik keeps a **clipboard history** of your recent copies **on your phone only**, unless you switch on that the
  backup in your account includes it. You choose how many, pin the ones to keep, or turn it off.
- Your speech is turned into text by **your phone's speech recognition service** (on most phones, Google's). That
  service may process your voice on its own servers, under its own privacy policy. Some languages it understands on the
  phone itself instead (see below).
- When you ask CoolAik to **change your text**, by voice or with a prompt you saved, the text is rewritten by
  **Gemini Nano on your phone**, Google's AI that is part of Android on some phones. If you chose an AI service on
  the internet instead, the text goes to that service and nowhere else. If you chose CoolAik AI, it goes through
  our server to the company that runs the AI.

## What CoolAik handles, and where it stays

| What | When | Where it goes |
|---|---|---|
| Your voice | Only while you hold or lock the mic (a tap locks it, another one stops it) | Passed to your phone's speech recognition service, which returns the text. In some languages, such as Persian, CoolAik records the sound itself to pass it on (see below). It never saves the sound, and never sends it over the internet itself. |
| Text in the field you're editing | While you use the keyboard | CoolAik reads the text around the cursor (up to 5,000 characters on each side) to delete words, add spaces between dictations, and find what Undo has to change. It remembers its own recent edits in memory so Undo and Redo work, from version 0.6.8 on for the last ten text fields you were in, also after you closed the keyboard. Edits in password fields are forgotten when you leave the field. That memory is never saved, and it is gone when Android ends the keyboard. |
| Text you ask to change | When you slide the mic sideways and say what to change, when you tap the key that applies an AI skill, each time you finish dictating unless you switched that off (to look for misheard words, too: see below), and, only if you switched that on, each time you finish a sentence | The text in the field, the part you selected, or the sentence you just dictated with up to 200 characters of the text right before it, goes with your instruction to Gemini Nano, the AI model on your phone, or to the AI you chose in settings (see below), which returns the new text. The name the app gives the field, such as "First name", can be sent along with your text. CoolAik puts it in place of the old one and remembers the old one in memory, so Undo can bring it back. Nothing is saved. Text in password fields is never handed over. |
| The name of the field you are in | When your text goes to the AI, and only if you switched on "Read field names in more apps" and allowed it in Android's accessibility settings | Android's accessibility service tells CoolAik what the field is called, such as "First name", and whether it has several lines. The name goes to the AI with your text (see above). CoolAik uses nothing else from the screen, saves nothing of it and leaves password fields alone. You can switch it off in CoolAik's settings at any time. |
| Clipboard | When you tap Paste | The last thing you copied is inserted into the text field. |
| Clipboard history | When you copy text while CoolAik is your keyboard | Your last 50 copied texts (or the number you choose in CoolAik's settings, or none) are kept on your phone so you can paste them again. Copies that apps mark as sensitive, such as passwords from a password manager, are never kept. Nothing is sent anywhere, unless you have an account and switched on "Include the clipboard" for its backup (see below). Removed when you clear the history, turn it off, clear the app's data or uninstall it. A copy you pin stays when you clear the history or turn it off, until you remove it, clear the app's data or uninstall it. |
| Your settings: speech language, recently used emoji, theme, the keys you chose and made, your own AI skills | When you change them | Saved on your phone only, unless you make a backup of them in your account (see below). Removed from the phone when you clear the app's data or uninstall it. |
| Your CoolAik account, if you sign in (from version 0.8) | When you tap "Sign in with Google" | Kept on our server until you delete the account: see "Your CoolAik account". |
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
up yourself or with CoolAik AI (next sections); otherwise no text is handed over.

From version 0.6.8, CoolAik also hands Gemini Nano the last sentences you dictated each time you finish, up to 600
characters, to find words that the microphone may have misheard, to put a line under them and to offer you others. This happens only with
Gemini Nano, on the phone itself, never with an AI on the internet, and not in password fields. Nothing is
saved. It stops when you turn off "Change text with AI" in settings.

## Changing text with an AI service on the internet (optional)

In CoolAik's settings you can choose OpenAI, Claude (Anthropic), Gemini (Google), Mistral, Groq or OpenRouter instead
of Gemini Nano, and enter an API key of your own for it. From version 0.8.1 you can add several services, also others by
their own address, and choose for each skill which of them gets the text. This is off until you do. Then, each time text is changed as
described above, CoolAik sends that text and your instruction straight from your phone to the service you chose (also
by itself when you finish dictating, unless you switched that off), over an encrypted connection, together with your
API key, and gets the new text back. The service also gets an instruction you write in settings, to find an emoji for
it, and the words of the voice commands, to translate them into your phone's other languages: when you tap the button
for that and, from version 0.8.2, once by itself for each language. Nothing of this goes to the developers of CoolAik,
and nothing is sent at any other time. Text in password fields is never sent.

What the service does with the text is covered by its own terms and privacy policy, and by your account with it:
OpenAI (https://openai.com/policies/privacy-policy), Anthropic (https://www.anthropic.com/legal/privacy), Mistral
(https://mistral.ai/terms), Google (https://ai.google.dev/gemini-api/terms), Groq
(https://console.groq.com/docs/your-data), OpenRouter (https://openrouter.ai/privacy). With a free Gemini key,
Google uses what is sent to improve its products, and people there may read it; with a paid key, it doesn't.
OpenRouter passes your text on to the company that runs the model you chose; some of them, mostly for free models,
learn from it, which you can forbid in your OpenRouter privacy settings. Paid keys are billed by the service for
each request. To stop, choose "Gemini Nano, on this phone" in the same place, or delete the key.

## Your CoolAik account (optional, from version 0.8)

Everything in CoolAik works without an account, except CoolAik AI and the backup. To use those, you sign in with Google,
in Google's own window. Google then tells our server your name, your email address, and a number that stands for your
Google account. We never see your password. Google also sends the address of your profile picture, which we don't keep.

**What our server keeps, and what for:**

- **Your name, email address and the number from Google:** to know you when you sign in, to find your account when you
  write to us or when we give you something, such as free Plus or a discount, and to write to you about the account
  itself.
- **Your plan and until when you have it**, the day you first signed in, and a mark for each phone that is signed in.
- **How many AI changes you used this month**, and in which month the last one was: each plan has a limit.
- **What you bought**, if you buy Plus or Ultra on Google Play (from version 0.8.1): which plan, until when it is paid,
  and the number Google Play gave the purchase. See "Buying a plan" below.
- **Your backup**, if you tap "Sync now" ("Back up now" before version 0.8.3): your settings, the keys you made, your replacements and your AI skills.
  Your clipboard history and pinned copies are part of it only if you switch on "Include the clipboard" (from version
  0.8.1; it is off at first). The next one after you switch it off no longer has them. API keys are never part of it.
  From version 0.8.3, the backup then stays up to date by itself: about once a day, CoolAik sends what you changed on
  this phone, and takes over what you changed on another phone with your account. This starts when you tap "Sync now"
  on a phone, or choose there which settings you want, and ends when you sign out there or no longer have Plus.
- **Whether you want news and offers by email**, and since when. We send you some only if you switch this on, and you can
  switch it off at any time.

Like any server, ours gets your phone's internet address (IP address) with each request. It keeps no record of requests;
only when something fails may the address be noted with the error, for up to two weeks.

**CoolAik AI:** if you choose it, CoolAik connects to our server when the keyboard opens. Each time text is changed
as described above (also by itself when you finish dictating, unless you switched that off), the text and your
instruction go to our server over an encrypted connection. The server passes them on to Cloudflare, the company that runs
the AI model, without your name or email address, and sends the new text back to you. In
the same way it translates the voice commands and finds an emoji for a skill you write; each counts as one change. If
several skills run on a text, each of them counts. Our
server doesn't save or log your texts. Cloudflare says that it doesn't keep them after it has answered, and that it doesn't train AI with them. It may
process them outside your country and outside the EU. Text in password fields is never sent.

**Buying a plan:** you pay Google Play, not us. We never see your card or your bank account. When you look at your account
in CoolAik, the app asks Google Play on your phone for the prices and for what you bought here. If you buy, the app gives
Google Play a code made from your account's number, which says nothing about you, so that the plan reaches the right
account. Our server then asks Google whether the purchase is paid, and again about once a day while you use CoolAik.
Google Play also tells us about the sale itself, such as the country, the price and the order number.

**How long, and your rights:** we keep all this until you delete the account, in CoolAik's settings (Account, "Delete
account"). Then all of it is deleted from our server, backup included, and your subscription on Google Play isn't renewed. "Sign out" only ends it on that phone. If you no
longer have the app, write to us and we delete it for you. You can also ask us what we have about you, get a copy of it,
have it corrected, and complain to a data protection authority. We use your data to provide the account you asked for;
for news by email, with your consent. We don't sell it or show it to anyone else.

Signing in with Google is covered by Google's privacy policy, too: https://policies.google.com/privacy.

## Emoji

To show the newest emoji, the emoji panel may ask Google Play services on your phone for an up-to-date emoji font.
That request contains no text you type.

## Permissions

- **Microphone**: for dictation, used only while the mic is held or locked.
- **Internet**: only to reach the AI service you chose, if you chose one, and our server, if you signed in or are signing
  in. Android grants this permission to apps
  without asking, so CoolAik can't ask for it only then; it is not used for anything else.
- **Accessibility service** (from version 0.5.0): only if you switched on "Read field names in more apps", to see what the field you are in is for. It is off until you
  allow it in Android's settings, and it is not used for anything else.

## Android's keyboard warning

When you turn on any keyboard that isn't built into your phone, Android warns that it "may be able to collect all text
you type". CoolAik doesn't store what you type or say. The only text it keeps is your clipboard history and the copies
you pinned, on your phone, and it sends text nowhere, unless you chose an AI on the internet (see above). If you make a
backup, your settings and AI skills are kept on our server, too, and your copies if you switched that on.

## Links you open

The app's About screen links to GitHub, for bug reports, the wishlist and the project's page. If you open them, GitHub's
privacy policy applies. A new bug report is pre-filled with the app version, Android version and phone model, which you
can change or delete before you send it.

## Children

Without an account, CoolAik collects no personal information from anyone, including children. The account isn't meant
for children under 16. If your child has made one, write to us and we delete it.

## Changes

If this policy changes, the new version will be published at this address with a new effective date.

## Contact

Open an issue at https://github.com/coolaik/coolaik/issues, or email the developer address shown on CoolAik's Google
Play page.
