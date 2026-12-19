# Local Account Manager

> **Status: planning stage. There is no working code yet. This project is experimental, so do not trust it with real accounts. Keep using a well-tested password manager for important accounts until this one has been tested thoroughly.**

A private password manager and account assistant that runs on your own hardware. It saves and retrieves passwords for any account, catches account alerts from email, SMS and phone apps, tracks subscriptions against a budget, and shows what is happening through a friendly animated mascot.

## Planned features

### Password manager for any account
- Works with any website, app or service, such as GitHub, Spotify, a bank, a school portal, Google, Samsung or iCloud
- Encrypted vault unlocked by one master password
- **Create:** say "create a GitHub password" and the app generates a strong random password, names the entry, and saves it immediately as "not confirmed yet". The old password stays in history until you confirm the change worked
- **Save:** say "save this GitHub password" and enter it in a secure box, never in a chat
- **Show or copy:** ask for a password, confirm with your master password, and it appears masked with Show and Copy buttons
- **Search:** find an account by typing or saying part of its name
- Each entry can hold a name, username or email, password, website link, category, notes, recovery codes, and access tokens or API keys
- Password generator options: length, with or without symbols, for sites with strict rules
- Password history for every entry
- One-time import from other password managers using an exported CSV file (delete the file right after importing)
- Planned to use the standard KeePass file format underneath, so your data is never trapped and any compatible app can open it in an emergency

### Autofill
- **Laptop, apps and websites:** an auto-type shortcut types your username and password into the window you have open
- **Android:** an autofill service offers your saved logins inside apps and browsers
- **Browser extension:** fills login pages in Chrome, Edge and Firefox (built last, since it is the most work)
- Fills only on the exact matching website, so look-alike phishing pages get nothing
- Never uses the clipboard for filling
- The vault auto-locks after a few minutes of inactivity

### Security around passwords
- A separate confirmation pop-up every time a password is revealed
- Revealed passwords are masked, hide after a few seconds, and the clipboard is cleared automatically
- Lockout after three wrong master passwords, plus an access log
- Panic lock: one tap locks the vault and hides all alerts

### Password updates and reminders
- Tell the app "I updated my password", then enter the new one in a secure box
- If an email says a password was changed, the app flags the account and asks for the new password the next time you open it
- Reminders for old or flagged passwords, with choices: 5 minutes, 1 hour, tomorrow, pick a time, or done
- If you did not make a password change, the app raises a security alert
- The app never opens reset links from emails on its own

### Alerts
- Sorts security alerts, one-time verification codes and app messages such as WhatsApp
- Codes and message contents appear only after you confirm
- Optional breach check and new-device warnings

### Subscriptions and budget
- Tracks paid subscriptions, renewal dates and a monthly total in your own currency
- Converts foreign prices with an exchange rate you set
- Flags subscriptions you have not used in a while

### Mascot
- A cartoon character shown from the head to the torso, with no legs
- Reacts to every event: smiles when the master password is correct, shows an X when it is wrong, turns a key when the vault locks, looks worried at security alerts
- Pop-up boxes disappear when the mascot finishes reacting
- A status strip under the mascot shows what is happening, in general words only

### Backups, with any storage
The vault file is encrypted, so it is safe on any storage. You can use several destinations at once:
- Any folder synced by a cloud service (Dropbox, OneDrive, Mega, iCloud Drive, Nextcloud, Google Drive and others)
- WebDAV or SFTP
- USB drive or SD card
- Another device such as your phone

### Devices
- **Server:** holds the vault, alert sorter and budget. Can run portably from a USB drive
- **Android phone client:** mascot, dashboard, alerts and confirmations
- **Raspberry Pi desk device:** a touchscreen that shows the mascot and confirms sensitive actions
- **Connections:** encrypted over the local Wi-Fi, or through a private tunnel when away from home

### Optional assistant link
- The vault works fully on its own
- It can also be linked to a personal voice assistant. The assistant can only send a few approved requests and receive status updates such as "prompt shown", "approved", "denied", "timed out" and "closed"
- The assistant never sees or speaks passwords or verification codes, and it cannot type your PIN

### Nice extras (ideas)
- Password health score for weak, repeated or old passwords
- Morning briefing and weekly report
- Mascot personality, outfits, sounds, and badges for good habits
- Home-screen widget and dark mode

## Design principles

1. **Local first:** your data stays on your own devices.
2. **Trusted encryption:** only well-tested libraries, never homemade encryption.
3. **The master password is never stored, uploaded or shared.**
4. **No AI ever sees passwords.** The vault shows them directly on screen.
5. **Confirmation happens outside any AI,** in a pop-up or device that an AI cannot answer.
6. **Every access is logged.**
7. **The vault works on its own,** with or without any assistant.

## Roadmap

1. Save, search, show and copy passwords, with the master password pop-up and auto-hide
2. Create passwords, password history, clipboard clearing, lockout and access log
3. Backups to any storage
4. Password update flow and reminders
5. Auto-type shortcut on the laptop
6. Alert sorter and dashboard
7. Subscription tracker and budget
8. Mascot animations
9. Android phone client, remote connection and Android autofill
10. Raspberry Pi desk device
11. Optional assistant link
12. Browser extension

## Security warning

Never upload your vault file, master password, exported password files, API keys or login tokens to this repository. The included `.gitignore` file helps keep them out, but always double-check before you commit.

## Contributing

Ideas and suggestions are welcome through the Issues tab. Please do not post any real passwords or private data there.

## License

Not chosen yet. Until a license is added, all rights are reserved.
