# Attendance page

A small page that opens inside Telegram. It lets a person give attendance with one button. This is a trial.

## How it works

1. The attendance bot sends a button in its private Telegram chat.
2. The person taps the button, and this page opens inside Telegram.
3. The page asks the phone for a fingerprint or face check.
4. The page then reads the phone's location.
5. Telegram hands the result to the bot, and the bot answers in the chat.

## Privacy

- The page holds no names, no attendance records and no keys.
- The page never receives the fingerprint or face. The phone only answers whether the check passed.
- The location goes only to the bot that opened the page, through Telegram.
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
- **What it cannot prove:** anybody whose finger or face is saved on the phone can pass the check, and a fake GPS app can still give a false location.

## Files

- `index.html`: the whole page. It loads Telegram's own [Mini App script](https://core.telegram.org/bots/webapps) and nothing else.

The page is in Hindi and English. It is published with GitHub Pages.
