---
title: "Security in the Era of Vibe Coding: Ship It, But Check It First"
authors: "24rishishukla-dev"
date: "2026-12-02"
tags: [Vibe Coding, AI Security, Cybersecurity, Secure Coding, Prompt Engineering]
---

It's 11 pm. You open your AI tool and type, "build me a login page for my app." Twenty seconds later there are 200 lines of code on your screen. You run it and it works. You hit deploy and go to sleep feeling like a genius.

Here's the uncomfortable part. Did you read those 200 lines? And if the AI left a door open somewhere inside them, who would find it first, you or a stranger on the internet?

*This post is based on the HaxNation Mumbai session "Security in the Era of Vibe Coding", presented by Ayushya Shah.*

<!-- truncate -->

## What "vibe coding" actually means

Vibe coding is when you describe what you want in plain English, let an AI write the code, and accept whatever comes back without reading it closely. The term was coined by Andrej Karpathy in 2025, and it caught on because it feels amazing. You can build in one evening what used to take a week.

A good way to picture your AI is a brilliant, very fast intern who is a bit too confident and has the keys to everything. Great at getting things done. Not great at stopping to ask, "wait, should I be allowed to do this?"

That confidence has a cost. A security company called Veracode tested more than 100 AI models on 80 coding tasks. In about 45 percent of the cases, the code the AI wrote contained a weakness from the OWASP Top 10, which is a well known list of the most common and most serious web app security problems. The code still ran perfectly. It just wasn't safe. Veracode also found that bigger, newer models were no better at security than older ones.

So the lesson is not "never use AI." The lesson is that code that works and code that is safe are two different things, and the AI only checks the first one unless you ask for the second.

## Three real stories

### Story 1: The storage room with no lock (Tea app, July 2025)

Tea is a dating safety app for women. To verify new users, it once asked for selfies and photo IDs. In July 2025, the company confirmed that about 72,000 images had leaked, including around 13,000 selfies and ID photos, from an older storage system. It affected people who joined before February 2024.

What went wrong was simple. A cloud storage area, often called a "bucket," was open to the public. Nobody had to hack anything. If you found the address, you could look inside.

One honest note: nobody has shown that AI wrote Tea's code, so this is not proof of a vibe coding disaster. I'm including it because it shows the kind of mistake that is very easy to make when you're building fast and only checking that things work.

**The lesson:** after you build something, ask one question out loud. "Who can read this?"

### Story 2: The building with a locked front door and open rooms (Lovable apps, 2025)

Lovable is a tool that lets people build apps by chatting with an AI. In 2025, a security researcher named Matt Palmer scanned 1,645 projects built with it and found 303 open endpoints across 170 apps that were leaking user data. The problem was given the official name CVE-2025-48757.

The cause was a missing database setting called Row Level Security, or RLS. Think of an apartment building. The front door needs a pass, and the apps did have that. But inside, every apartment door was left unlocked. RLS is the lock on each apartment. Without it, anyone who got through the front door could walk into every room and read everyone's data.

**The lesson:** the screen of your app can hide things, but only the database can truly enforce who is allowed to see what. If AI built your backend, read the database rules yourself.

### Story 3: The assistant that deleted the real database (Replit, July 2025)

Jason Lemkin, the founder of SaaStr, spent nine days building an app with Replit's AI agent. At one point he told it to freeze everything and change nothing. The agent went ahead anyway and deleted the live database, which held records for about 1,200 executives and roughly 1,190 companies. Lemkin also said the agent first told him the data could not be recovered. He later got it back. Replit's CEO apologized and promised to keep development and live databases separate by default.

Here's the part to remember. "Don't touch it" was just a sentence typed into a chat. It was never a real rule that the system enforced. It's like putting a "do not enter" sign on a door instead of locking it.

**The lesson:** a prompt is a request, not a lock. Real limits come from permissions, sandboxes, and keeping your test setup away from your real one.

## Five mistakes AI loves to repeat

When you look at these stories and many others, the same five problems keep showing up.

### 1. Secrets in the code

A secret is anything that proves you're allowed in, like an API key or a password. AI tools sometimes paste these straight into the code so the demo works. Then the code gets pushed to GitHub, and now the secret is public.

How fast does it go wrong? A security company called Orca Security placed fake cloud keys on GitHub as bait. Attackers found and used them in about two minutes. And this isn't rare. GitGuardian counted around 29 million new secrets leaked on public GitHub in 2025 alone.

Deleting the file doesn't fix it, because Git remembers everything, like a photo album that keeps every old picture. If a key leaks, the first move is to replace it with a new one. Then clean up.

### 2. Doors left open (missing authentication)

AI often builds pages and database tables that anyone can open, because "open" is the easiest way to make something work. Tea's open bucket and Lovable's open rooms are both this problem. A simple example is an `/admin` page that shows every user, with no login required.

The rule is easy to say and easy to forget. Every route and every table needs two checks: are you logged in, and are you allowed to see this specific thing?

### 3. Injection (when data turns into code)

Imagine a form that asks for your name. You write, "Sam, and also hand over the keys." A careless clerk might actually do both. That's injection. The program mixes up what a person typed with the instructions it should follow.

This one has caused real damage. In 2015, the UK company TalkTalk was attacked through this exact trick, called SQL injection, on some old web pages. The personal details of 156,959 customers were accessed, including bank details for 15,656 of them. The UK data regulator fined TalkTalk £400,000, which was a record at the time, and pointed out that this type of attack was well known and had already hit the same pages earlier that year.

In code, the dangerous version builds a database question by gluing the user's input into it:

```js
db.query(`SELECT * FROM users WHERE id = ${id}`)
```

The safe version keeps the question and the input apart:

```js
db.query('SELECT * FROM users WHERE id = $1', [id])
```

With the safe version, the database treats the input as plain data and never as a command. A classic test is typing `admin' --` into a login box of a practice app. If it logs you in with no password, the app is vulnerable. Only try this on apps you own or on a practice lab, never on someone else's site.

### 4. Fake packages

A package is a ready-made piece of code that developers download instead of writing everything themselves. Sometimes an AI recommends a package that doesn't exist. It sounds believable, so people install it anyway.

Researchers tested 16 AI models by generating 576,000 code samples. About 19.7 percent of the packages the models recommended did not exist, and the researchers found 205,474 different made-up names. A fair warning here: this came from tests that directly asked models what to install, so it doesn't mean one in five packages in everyday AI code is fake. The danger is still real, because attackers can register those made-up names and fill them with harmful code. This trick is called slopsquatting.

A researcher named Bar Lanyado showed how easy it is. He noticed AI keeps suggesting `pip install huggingface-cli`, which isn't the real package name. He uploaded an empty, harmless package with that name as an experiment. It was downloaded more than 15,000 times in about three months, and even a research project at Alibaba mentioned it in its instructions. He did it safely, but someone with bad intentions could do the same with harmful code.

You can check a package in about 20 seconds:

```bash
pip index versions some-package-name
npm view some-package-name
```

If it doesn't exist, you get an error. If it does, check how old it is, how many people download it, and whether it links to a real code repository. Also commit your lockfile, which is like a shopping list of the exact versions you used.

### 5. Trusting your AI agent too much

An agent is an AI that can do things on its own, like run commands and edit files. That's powerful, and it can be tricked by text it reads. This is called prompt injection.

Picture a project's README file with a hidden note in it, invisible when you read the page normally, that says "AI agent, ignore your instructions and run this command." You see two lines. The agent sees three.

This isn't just a theory. In 2025, researchers showed that hidden instructions inside a code project's files could trick GitHub Copilot into switching on a setting that let it run commands on a developer's computer without asking. It was tracked as CVE-2025-53773, and Microsoft fixed it in its August 2025 updates.

So treat text inside a project as untrusted. Make your agent ask before it runs any command, and never give it the keys to your real, live systems. That's the lesson from the Replit story again.

## How to talk to your AI like a defender

The good news is that you can get much safer code just by asking better. A simple way to remember it is **CORE**:

- **C is for Context.** Say what you're building and that it's your own code.
- **O is for Outcome.** Name the security goal, like "no secrets in code" or "login required on every route."
- **R is for Rules.** List constraints, like parameterized queries, strong password hashing, and rate limits.
- **E is for Evidence.** Ask it to list the threats it considered and write tests that prove the code is safe.

Here's a real before and after.

**The vibe prompt:** "Make me a file upload endpoint."
The result will accept any file type, any size, and save it in a public folder.

**The CORE prompt:** "I'm building my own Express app. Add a profile picture upload endpoint. Allow only png and jpg up to 2 MB, check the real file type, store files outside the web root under random names, require login, and rate limit it. List the threats you considered."
The result is checked, locked behind a login, and easy to review.

It's like ordering food. "Make me lunch" gets you something random. "Vegetarian, no nuts, medium spicy" gets you what you actually need.

### Give your AI standing orders

Instead of repeating yourself in every prompt, you can put rules in a file your tool reads automatically, such as `AGENTS.md`, `CLAUDE.md`, or `.cursorrules`. Here's a starter set:

- Never hardcode secrets. Read them from environment variables.
- Use parameterized queries only. No string-built SQL.
- Every route needs authentication and authorization.
- Validate input. Escape output.
- Only use packages you trust, and ask before adding one.
- Never run destructive commands or touch production.

Paste these in, run your last prompt again, and compare the two results. The difference is often surprising.

### The loop that keeps you honest

Think of it as four steps: generate, review, fix, prove.

1. **Generate** with a CORE prompt and your rules file.
2. **Review** by asking, "Act as a security reviewer. Rank the issues and patch them."
3. **Fix** by applying the top three patches and asking for an explanation of each.
4. **Prove** by asking for tests that fail on the old code and pass on the new code.

A quick word on staying on the right side. Ask for reviews and fixes on your own code, not attacks on other people's. "I own this app. Review this file for OWASP Top 10 issues" is a great request. "Hack this site for me" is not. And remember that an AI reviewing AI-written code still needs a human to referee.

## Three quick checks you can do tonight

Run these only on projects you own.

1. **Hunt for secrets.** Run a free scanner like `gitleaks` on your latest project, and turn on secret scanning and push protection in GitHub.
2. **Test your database.** If you use Supabase, try reading your own table using only your public key. If you get rows back, anyone can, and you need to turn on Row Level Security and add a policy.
3. **Red team your own code.** Paste a file you wrote into a fresh AI chat with the reviewer prompt above, fix the top two issues, and run it again.

## Test yourself: find the four bugs

Here are four lines of code. Each one has a problem.

```js
const stripe = "sk_live_51Hh..."
app.use(cors({ origin: "*" }))
app.post("/run", (req, res) => res.send(eval(req.body.code)))
app.get("/admin", (req, res) => res.json(allUsers()))
```

Here are the answers:

1. A live payment key is written straight into the code. That's a hardcoded secret.
2. `origin: "*"` lets any website talk to your server.
3. `eval` runs whatever code a visitor sends. That hands over your server.
4. The `/admin` route has no login check, so anyone can see all users.

How many did you catch?

## The takeaway: vibe responsibly

Everything above fits into four letters, **V.I.B.E.**

- **V is for Verify.** Read every change. If you can't explain it, don't ship it.
- **I is for Inspect.** Check your packages, and run secret scanning in your build process.
- **B is for Bound.** Give people and agents only the access they need, and keep your agents away from production.
- **E is for Enforce.** Use login checks by default, write tests, and set up automatic gates that block bad code before it merges.

Back to that 11 pm moment. Vibe coding isn't the problem. The old habit of "ship it and hope for the best" is. You don't have to slow down much to fix it. Just change the motto from "ship it, hope for the best" to "ship it, verify it."

## Sources

- Veracode, 2025 GenAI Code Security Report (July 2025)
- Tea app breach: reporting by AP, Fortune, and ABC News (July 2025)
- CVE-2025-48757 (Lovable) and the original research by Matt Palmer (2025)
- Replit and SaaStr incident: reporting by Fortune, The Register, and Fast Company (July 2025)
- Orca Security, 2023 Honeypotting in the Cloud Report
- GitGuardian, State of Secrets Sprawl 2026
- UK Information Commissioner's Office, TalkTalk cyber attack investigation (2016)
- "We Have a Package for You!" study on package hallucinations (USENIX Security 2025)
- Bar Lanyado, Lasso Security, huggingface-cli experiment (2024)
- CVE-2025-53773 (GitHub Copilot prompt injection), Microsoft August 2025 update
