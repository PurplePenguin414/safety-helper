# Security Policy

This is a fork of [Safety Helper](https://github.com/SafetyHelperProject/safety-helper), a rule-based Zoom co-host bot for open recovery meetings. It is run by volunteers. Please report problems privately and give us a little time to fix them.

## Supported versions

This project doesn't make numbered releases. Only the latest code on the `main` branch gets security fixes. If you run an older copy, update first (`git pull origin main`, then `docker compose build`) and check whether the problem is still there.

| Version | Supported |
| ------- | --------- |
| Latest `main` | Yes |
| Anything older | No |

## Reporting a vulnerability

**Please don't open a public issue or pull request for a security problem.** A public report can let someone abuse the bot while a meeting is running.

Report it privately instead:

1. Go to the **Security** tab of this repository.
2. Click **Report a vulnerability** and fill in the form.

If that button isn't there, open a public issue that says only "I have a security report, please contact me." Don't put any details in it. We'll reply with a private way to reach us.

### What to include

- What the problem is and what an attacker could do with it.
- The steps to reproduce it, or a short description of how you found it.
- The version (the commit you tested) and whether you used our settings or the defaults.
- Any fix you suggest. It's welcome but not required.

### Please never include

- Real names of meeting participants or anyone in a meeting. Meetings are anonymous.
- Meeting IDs or passcodes, Zoom Client Secrets, OAuth or refresh tokens, Telegram bot tokens, or the contents of `.env` or `config.toml`.
- Recordings, screenshots of a live meeting, or chat text from real members.

If you come across any of these in the code, a log, or a screenshot, tell us without copying them into the report.

## What to expect

We are volunteers, so these are goals and not guarantees.

- **Within 7 days:** we confirm we got your report.
- **Within 14 days:** we tell you whether we accept it as a vulnerability, and why.
- **If accepted:** we work on a fix and keep you updated at least every 14 days. Once the fix is released, we credit you in the notes if you'd like. Tell us if you'd rather stay unnamed.
- **If declined:** we explain our reasoning. You're welcome to reply with more information.

Please give us 90 days to fix a problem before you share it publicly. If it is being used against meetings right now, tell us and we'll move faster.

## What counts

These are examples of things we want to hear about:

- A way to make the bot trust, admit, or promote someone it shouldn't, such as getting around the Anchor name checks.
- A way to make the bot remove, hold, or silence people it shouldn't.
- A way to read the remove list, the hashed name lists, or any secret from the server, the logs, or the team chat.
- A way to send commands to the bot without being on the team, through Zoom or Telegram.
- Secrets, names, or chat text showing up in the logs or in team chat posts where they shouldn't.
- Problems in how the bot handles Zoom, Telegram, or email credentials.

These are generally not in scope: ordinary misuse by a host or co-host, a person making a new Zoom account to rejoin after being removed, and weaknesses in Zoom, Telegram, or Docker themselves (please report those to their makers).

## Known limitations

We prefer to be open about what the bot doesn't protect against:

- **Names can be copied.** The bot only trusts an exact match of an Anchor's or servant's screen name, and holds close lookalikes for a host to check. It can't see lookalikes made with unusual characters from other alphabets. A person still has to look.
- **The Docker container runs as root.**
- **Rewrites of `.env` aren't atomic.** If the server stops at the wrong moment while a token is being saved, the file could be damaged. Keep a private copy of it.
- **Losing the `VOA_HASH_KEY` in `.env` empties the name lists.** The names are stored only as fingerprints, so they can't be recovered.
- **Telegram copies of host notes include participants' names.** Keep the team group limited to the people who should see them.

## For people running the bot

- Keep `.env` and `config.toml` out of git, and out of chat and screenshots.
- Keep the Telegram bot's privacy mode **on**, and never make the bot a group admin.
- Make the team group invite-only.
- Rotate the Zoom Client Secret and the Telegram token if you think they leaked.

## Upstream

If a problem is in the original Safety Helper code and not in our changes, please also report it to the upstream project so everyone gets the fix.
