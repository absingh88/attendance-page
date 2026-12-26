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

## Files

- `index.html`: the whole page. It loads Telegram's own [Mini App script](https://core.telegram.org/bots/webapps) and nothing else.

The page is in Hindi and English. It is published with GitHub Pages.
