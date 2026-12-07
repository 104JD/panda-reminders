# panda-reminders

Online reminder list for the Panda Dost app. The app reads `reminders.json` when it opens, after a restart, and every 3 hours (internet only).

Each reminder:

```json
{"key": "water", "time": "21:00", "title": "Drink water", "line": "Time to drink water!", "daily": true, "hindi": false}
```

- `key`: unique name (changing anything else updates the alarm; removing the entry removes it from the phone)
- `time`: 24-hour, India time
- `daily`: true = every day; false = once (add `"date": "2026-12-10"`)
- `hindi`: true = Panda speaks Hindi, false = English
