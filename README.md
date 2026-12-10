# bot-absensi

A Telegram group bot that takes attendance: one message with an inline "Absen Sekarang" button, and a tap records the day's attendance for that person.

## Run it

```bash
python3 -m venv .venv
.venv/bin/pip install python-telegram-bot==21.*
# provide credentials.json (Google service account) and your bot token, then:
.venv/bin/python bot.py
```

It expects a group chat id in `bot.py` (`GROUP_CHAT_ID`) and keeps names in `data_karyawan.json`.

## Security notice

`credentials.json` — a Google service-account key with a private key — was committed to this public repository. It has been untracked and gitignored now, but it remains in the commit history and **must be treated as compromised**:

1. Revoke the key in Google Cloud Console → IAM → Service accounts → Keys.
2. Issue a new key and keep it outside the repo.
3. If you want the old file gone from history too, the single commit has to be rewritten (force push) — deleting it from the tip only is not enough.

## Known limits

- Attendance state lives in a module-level dict: restarting the bot loses the day's data.
- No persistence, no database, no timezone handling beyond `datetime.now()`.
- The bot token is expected in the environment; do not hard-code it.
- No tests.

## License

Not declared.
