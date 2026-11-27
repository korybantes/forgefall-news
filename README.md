# Forgefall news

`mails.json` in this repo is Forgefall's online mailbox. The game's main menu downloads it
(`MAIL_URL` in the game's `scripts/menu_extras.gd` points here) and shows every mail in the in-game
mailbox, newest first, with an unread count on the mailbox icon.

## Sending a mail

Add an entry to the array in `mails.json` and commit it to `main`:

```json
{
	"id": "news-2026-12-01-winter-update",
	"date": "2026-12-01",
	"title": "Winter update is out",
	"body": "New items, new foes and a frozen dungeon. See you below."
}
```

- `id` must be unique and never reused: it is how the game remembers which mails a
  player has read. A new id shows as a new, unread mail.
- `date` is `YYYY-MM-DD`; mails are sorted by it, newest first.
- `title` and `body` are plain text.
- Keep the file valid JSON (commas between entries, no trailing comma). If the file
  does not parse, players keep seeing the last copy they downloaded.

GitHub can take a few minutes to serve the new file. Players see it the next time the
main menu opens.

Mails that ship inside the game live in `data/mails.json`; they show even offline.
