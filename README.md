# Shikshak Java ☕

**Learn Java step by step, before you start DSA.**
100 practice questions, each taught in 4 levels, with a built-in code runner, an auto-grader and an optional AI tutor.

🔗 **Live demo:** [shikshak-java.onrender.com](https://shikshak-java.onrender.com/)
> Hosted on a free tier, so the first load after idle time can take ~30 seconds to wake up.

<!-- Add a screenshot or GIF here: ![Shikshak Java](docs/screenshot.png) -->

**Built with:** Java 17 · JDK `HttpServer` (no frameworks) · JavaScript · HTML/CSS · Docker · Render

---

## Why I built it
Many beginners jump into DSA before they are comfortable with Java basics such as methods, arrays and recursion. Shikshak Java teaches each problem in four levels first, then lets you solve it yourself and checks your answer automatically.

## Features

### Learning
- **4 levels per question:** Basics → Simple solution → Using methods → Advanced (recursion and smarter ideas).
- **Hints, one at a time**, ending with the full solution.
- **Common mistakes** for every topic, with wrong code and the fix.
- **Difficulty** (Easy / Medium / Hard) and **time / space complexity** on Level 4.
- **Roadmap** (topics in learning order), **daily streak** and **badges**.

### Code runner and auto-grader
- **Run button:** edit the code and run it on the server's JDK.
- **Practice mode with auto-check:** compiles your solution once and runs it against sample and hidden test cases. A wrong answer shows expected vs your output.
- **Safe execution:** runs in a separate process with strict limits (see [Security](#security)).

### AI Tutor (optional)
- **Ask a question:** basic Java answers.
- **Review my code:** a point-by-point list of what is wrong, with line numbers and a corrected version.
- Works with a free Gemini or Groq key, or a paid Claude key. Without a key, the rest of the site works normally.

### Quality of life
- Code editor with line numbers, auto brackets and a **Copy code** button.
- **Light / dark theme.**
- **Backup:** download or load your progress as a file, and add your own questions.

---

## How it works

```
Browser (HTML/CSS/JS, CodeMirror)
        │  REST (JSON)
        ▼
Java backend (com.sun.net.httpserver.HttpServer)
  ├─ /api/status   health check for the code runner
  ├─ /api/run      compile + run student code
  ├─ /api/check    compile once, run sample + hidden tests
  └─ /api/ai       AI tutor (optional)
        │
        ▼
CodeRunner: javac → separate JVM process (time, memory and output limits)
```

- The backend uses **only the JDK**: `HttpServer`, `ProcessBuilder` and `java.util.concurrent`, plus a small custom JSON reader/writer. No Spring, no external libraries.
- Student code is compiled with `javac` and run in its own JVM, so an infinite loop or crash cannot take down the server.

## Security
Because the Run button executes other people's code, the server limits what it can do:

| Protection | Limit |
|---|---|
| Time limit per run | 5 seconds (infinite loops are stopped) |
| Memory limit | Enforced per process |
| Output size | Capped |
| Blocked code | File, network and system-command access |
| Concurrent jobs | 4 at a time |
| Rate limit | 30 runs per minute per visitor |
| Environment | Clean environment, so no secrets reach student code |

---

## Run it on your computer
1. Install **JDK 17+** (e.g. Temurin from [adoptium.net](https://adoptium.net)). Nothing else is needed.
2. In this folder run `./run.sh` (Windows: `run.bat`). It compiles the backend and starts it.
3. Open http://localhost:3000

Optional: `mvn package` also works (see `pom.xml`), then `java -jar target/shikshak-java.jar`.

**Settings** (environment variables): `PORT` (default `3000`) and `PUBLIC_DIR` (default `public`).

## AI Tutor setup (optional)
Get a free key from **Gemini** ([aistudio.google.com](https://aistudio.google.com) → *Get API key*) or **Groq** ([console.groq.com](https://console.groq.com) → *API Keys*). No credit card is needed. Then run:

```bash
GEMINI_API_KEY=your-key ./run.sh        # Windows: set GEMINI_API_KEY=your-key, then run.bat
```

| Environment variable | Meaning | Default |
|---|---|---|
| `GEMINI_API_KEY` | Free Google Gemini key | none |
| `GROQ_API_KEY` | Free Groq key | none |
| `ANTHROPIC_API_KEY` | Paid Claude key | none |
| `AI_PROVIDER` | Force `gemini`, `groq` or `anthropic` (otherwise chosen from the key you set) | automatic |
| `AI_MODEL` | Model name. Change it if a provider retires a model | `gemini-2.5-flash` / `llama-3.3-70b-versatile` / `claude-haiku-5-5` |
| `AI_PER_MINUTE` | Questions per visitor per minute | `6` |
| `AI_DAILY_LIMIT` | Total AI questions per day for the whole site | `500` |

> ⚠️ Never commit an API key to GitHub. Use environment variables only.

## Deploy
- **Full app (working Run button):** deploy the whole folder to a host that runs Docker, such as Render. The included `Dockerfile` builds the Java backend on a JDK image.
- **Lessons only (free, fast):** deploy the `public` folder to Vercel. Run and Practice checks need the backend, so they show a friendly message there.

## Testing
- `npm test` (needs Node): compiles and runs all 200 lesson programs (50 questions × 4 levels) and checks the practice data.
- **Java self-test:** starts the server and checks 15 behaviors.
- **Playwright:** browser tests for the interface.

## Project layout

| Path | What it is |
|---|---|
| `src/main/java/shikshak/App.java` | Backend: web server, `/api/status`, `/api/run`, `/api/check`, safety limits |
| `src/main/java/shikshak/CodeRunner.java` | Compiles and runs student code in a separate JVM (time + memory limits) |
| `src/main/java/shikshak/Ai.java` | AI tutor: Gemini, Groq and Claude support, prompts, limits |
| `src/main/java/shikshak/Json.java` | Tiny JSON reader/writer (no libraries) |
| `public/questions1-5.js` | The 50 lessons (4 levels each) |
| `public/practice.js` | Generated practice tasks and tests |
| `public/meta.js`, `public/mistakes.js` | Difficulty / complexity and common mistakes |
| `public/app.js`, `style.css`, `index.html` | The interface |
| `tools/practice-spec.js` | Source of the practice tests (edit this, then rebuild) |

## Add a question
Easiest: use **+ Add my own question** in the app.
To add a lesson to the project, copy a block from `public/questions5.js`, give it a new `id`, and add its entries to `meta.js` and `tools/practice-spec.js`. Then run `npm run build-practice` to regenerate `public/practice.js`.

## Roadmap
- More questions and topics
- Saving progress to an account instead of only the browser
- Support for more languages

---

Built by **Anubhav Sharma** · [LinkedIn](https://linkedin.com/in/anubhav-sharma2211) · [LeetCode](https://leetcode.com/Anubhavsharma001)
