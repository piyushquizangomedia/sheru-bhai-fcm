# Sheru Bhai – FCM notification kit

111 push notifications (title, body, image) plus a sender that runs **4 times a day, IST: 09:30, 13:30, 19:30, 21:30**.

## What's in here

| File | What it is |
|---|---|
| `sheru_bhai_trending_notifications.csv` | All 111 notifications (title, body, image file, image prompt) |
| `images_jpg/` | 111 images, 1024×512 JPG, under 170 KB each |
| `payloads.json` | FCM HTTP v1 payload for every notification, with its schedule rule |
| `build_payloads.py` | Rebuilds `payloads.json` (run after hosting the images) |
| `send_notifications.py` | Picks and sends the right notification for each slot |
| `requirements.txt` | `firebase-admin` |

## Setup (once)

1. **Host the images.** Upload `images_jpg/` to any public HTTPS host (Firebase Storage, S3, Cloudflare R2, your CDN).
2. **Rebuild the payloads** with that address:
   ```
   python build_payloads.py --image-base-url https://YOUR-CDN/push --topic all_users
   ```
3. **Install the SDK:** `pip install -r requirements.txt`
4. **Service account key:** Firebase console → Project settings → Service accounts → *Generate new private key*. Keep the file private, outside this folder.
5. **Subscribe users in the app** (Android):
   ```kotlin
   FirebaseMessaging.getInstance().subscribeToTopic("all_users")
   ```
6. **Test on your own phone first:**
   ```
   python send_notifications.py --slot 09:30 --credentials key.json --test-token <DEVICE_FCM_TOKEN> --force
   ```

## Running it 4 times a day

**Option A – daemon** (one long-running process, e.g. on a VPS):
```
python send_notifications.py --daemon --credentials /path/key.json
```

**Option B – cron (Linux server, server clock in IST):**
```
30 9,13,19,21 * * * cd /path/fcm && python3 send_notifications.py --slot auto --credentials /path/key.json >> cron.log 2>&1
```
If the server runs in UTC, use `CRON_TZ=Asia/Kolkata` on the line above, or these UTC times: `0 4,8,14,16 * * *`.

**Option C – Windows Task Scheduler** (one task per time):
```
schtasks /Create /TN "SheruBhaiFCM_0930" /SC DAILY /ST 09:30 /TR "python C:\path\fcm\send_notifications.py --slot auto --credentials C:\path\key.json"
```
Repeat with `1330`, `1930`, `2130`.

`--slot auto` sends only if it runs within 20 minutes of a slot time, and each slot is sent at most once a day, so a double trigger won't spam users.

## How notifications are picked

- **Rotation:** goes through the list in order (the original-dialogue notifications come first). No repeats until every notification has gone out, then it starts again. At 4 a day, one full cycle takes about 26 days.
- **Time-specific:** morning ones only at 09:30 (#12, #98), evening at 19:30 (#99), night at 21:30 (#55, #100).
- **Weekend-only:** #13 and #108 go out only on Saturday or Sunday.
- **Winter only:** #107 is sent in Dec–Feb.
- **Fixed dates** (they replace that slot's rotation pick):
  Christmas 25 Dec 09:30 (#105) · New Year's Eve 31 Dec 21:30 (#23) · 1 Jan 09:30 (#106) · Makar Sankranti 14 Jan 13:30 (#109) · Republic Day 26 Jan 09:30 (#110)
- **Win-back (#22, #95, #96, #97):** not in the rotation, because they'd be wrong for active players. They go to the `lapsed_users` topic:
  `python send_notifications.py --send-lapsed 95`
  For real targeting, use a Firebase Console campaign aimed at a Google Analytics audience of users inactive for 1, 3 or 7 days.

Progress is saved in `send_state.json`; each send is logged to `send_log.jsonl`. Add `--dry-run` to any command to see what would be sent without sending.

To change the rules, edit the dictionaries at the top of `build_payloads.py` and rebuild.
