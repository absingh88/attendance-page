# Attendance page

A small page that opens inside Telegram. It lets a person give attendance with one button. This is a trial.

## How it works

1. The attendance bot sends a button in its private Telegram chat.
2. The person taps the button, and this page opens inside Telegram.
3. The page asks the phone to open its own lock (Face ID or fingerprint).
4. The page opens the front camera, and the person takes a photo of their face.
5. The page then reads the phone's location.
6. Telegram hands all of it to the bot in one message, and the bot answers in the chat.
7. The bot, on the office computer, compares the photo with the registered face of that person.

## Privacy

- The page holds no names, no attendance records and no keys.
- The page never receives the fingerprint or Face ID data. The phone only answers whether its lock was opened.
- The page keeps no photo. The face photo and the location go only to the bot that opened the page, through Telegram.
- The page does nothing when it is opened outside Telegram.

## Notes for later

- **Why this repository exists:** Telegram opens such a page only from a public https address. GitHub Pages gives one for free. The bot itself runs on the office computer and is not in this repository.
- **When it was made:** December 2026, as a trial of the Field-AI attendance bot.
- **Do not delete it or make it private while the bot uses the button.** The button would open an error page. Nothing else would break.
- **Web address:** https://absingh88.github.io/attendance-page/
- **Where the bot knows the address from:** the line `attendance_page` in the bot's `Settings.ini`. If the address changes, change that line. If the line is empty, the button is off.
- **To change the page:** edit `index.html` here. GitHub publishes the change after a minute or two.
- **To switch it off for good:** empty the line `attendance_page` first, then delete this repository.
- **Never put in this repository:** staff names, phone numbers, attendance records, the bot's token or any password. Everybody can read it.
- **Never put face photos here either.** Registered faces are kept only in the bot's data folder on the office computer.
- **Why the photo is so small:** Telegram takes at most 4096 bytes from such a page, so the photo is shrunk to about 128 x 128 points. That is enough for the comparison.
- **Two different face checks:** Face ID is the phone's own lock and accepts every face saved on that phone. The face match is done by the bot and accepts only the registered person.
- **What it cannot prove:** a good photo or video held before the camera may pass, close relatives can look alike, and a fake GPS app or a changed Telegram app can still give a false location.
- **Version:** the page and the bot must fit together. The number after `v:` in `index.html` is `PAGE` in the bot's `app/onetap.py`.

## Files

- `index.html`: the whole page. It loads Telegram's own [Mini App script](https://core.telegram.org/bots/webapps) and nothing else.

The page is in Hindi and English. It is published with GitHub Pages.
