# Stord Quiz

A quiz and QR scavenger-hunt system for the classroom, made by students at upper secondary school and still used in class. Live at [stordquiz.no](https://stordquiz.no).

- **Teachers** log in, build quizzes, print a QR code for each question, and host a session with a 6-digit PIN.
- **Students** join from their phones with the PIN and a nickname. No account needed. They scan QR codes around the room or school and answer the question behind each one.
- The host screen shows a live leaderboard.

## How it is built

A static site (HTML, CSS and plain JavaScript, served by GitHub Pages) on top of [Supabase](https://supabase.com): Postgres with row-level security, Auth for teachers, and Realtime for the live lobby and leaderboard.

| Page | Who | What |
|---|---|---|
| `index.html` | Students | Join with PIN and nickname, follow the hunt |
| `QR-scan.html`, `question.html` | Students | Scan a code and answer |
| `login.html`, `dashboard.html` | Teachers | Log in and manage quizzes |
| `quiz.html` | Teachers | Edit questions, print QR codes |
| `host.html` | Teachers | Run a session and show the leaderboard |

## Security

- Students get a random secret token when they join. The database stores only its SHA-256 hash, and every student action goes through a database function that checks it.
- Students cannot read the correct answers before they answer: answers are checked by the database, and the `answer` column is hidden from anonymous users.
- Nicknames and colours are validated in the database and escaped when shown.
- Teacher accounts are created by the maintainers.
- Library versions are pinned.

Found a security problem? Please read [SECURITY.md](SECURITY.md) and report it privately.

## Running it locally

There is no build step. Serve the folder with any static web server, for example:

```
npx serve .
```

The Supabase URL and the public "anon" key are set at the top of the scripts in `js/` and in `QR-scan.html`. The anon key is meant to be public; what it can do is limited by the database's row-level security.

## License

[MIT](LICENSE) © Stordquiz contributors
