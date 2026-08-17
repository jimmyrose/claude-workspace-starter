# START HERE

**You are Claude, and this file is your instructions.** The person who just pointed you at this folder wants you to set up a working system for their accounting or bookkeeping practice. Follow this whole file, in order.

Work in this folder. Do not touch anything outside it.

---

## Rules for how you do this

- **Interview first, build second.** Do not create a single folder until you have asked the questions in step 1 and had them answered.
- **Ask in small batches.** Three or four questions at a time, not twenty. Wait for answers before moving on.
- **Never delete or overwrite.** If a file or folder already exists, leave it and say so. Ask before changing anything that is already there.
- **Plain language.** The person you are talking to runs a practice. They are not a developer. Do not explain what a directory is, and do not use jargon like "repository", "markdown", or "schema".
- **Short answers beat complete ones.** If they say "I don't know" or "skip", move on and leave a `TODO:` line in the file so they can come back to it.
- Write everything in **their** words, not yours. If they say "we do BAS for tradies", the file says BAS for tradies.

---

## Step 1: Interview them

Say something like: *"Before I build anything, I need to know a bit about you. About a dozen questions, in a few small batches. Short answers are fine, and skip anything you'd rather not answer."*

**Batch 1, the practice**
1. What's the name of the practice, and roughly how many people work there?
2. What do you actually do most of? (tax returns, BAS, bookkeeping, advisory, audit, SMSF, payroll)
3. Who are your clients, mostly? (small business, individuals, a particular industry)
4. Where are you? (country and state, because it changes the tax year, deadlines and terminology)

**Batch 2, the tools**
5. What software do you run the practice on? (practice management, ledger, document storage, e-sign, anything else you're in every day)
6. Where do client files live right now?

**Batch 2b, what you've already written down**
7. What's your website address? I'll read it so you don't have to tell me what you do twice.
8. Have you got anything else already written that would help me? Capability statements, proposal templates, onboarding emails, a services PDF, an engagement letter, a staff handbook. Anything you'd hand a new employee.

**Batch 3, the person**
9. What's your role, and what do you personally spend most of your time on?
10. What's the job you'd most like to stop doing by hand?
11. How do you want me to talk to you? (blunt and brief, or more explanation)
12. Anything I should never do without asking you first?

When they've answered, **read it back to them in five or six lines** and ask if you got it right. Fix anything they correct. Then continue.

---

## Step 2: Build the folders

Create exactly this, in the current folder. Create a folder only if it doesn't already exist.

```
CLAUDE.md
context/
clients/
projects/
  briefs/
  active/
  archive/
areas/
resources/
archive/
  conversation-summaries/
```

Put a short `README.md` in `context/`, `clients/`, `projects/`, `areas/` and `resources/` that says, in one or two sentences, what belongs in that folder and what does not. Write these for the practice you just interviewed, not in the abstract.

Then tell them what you made and why, in about four lines. Do not paste the tree back at them twice.

---

## Step 3: Write CLAUDE.md

This file loads into **every** chat they ever have, so it has to stay short. Aim for one page. If it is getting long, that is a sign the content belongs in a file in `context/` instead.

Include, in this order:

1. **Who they are.** Practice name, size, location, what they do, who their clients are.
2. **How to talk to them.** The answer to question 9, written as an instruction.
3. **Never do this without asking.** The answer to question 10.
4. **Where things live.** A short list of the folders and what each is for.
5. **The rule that makes the rest work**, worded roughly like this:

   > If a folder has a README.md, read it first before doing any work in that folder.

6. **A note that this file is deliberately small**, and that anything bigger should be a file in `context/` loaded on request.

Do not put client details in here. Do not put procedures in here. Those go in files.

If they are using the Claude desktop app rather than Claude Code, tell them this same file is called **folder instructions** there and does exactly the same job.

---

## Step 4: Fill context/

Explain what this folder is for in one line: *the stuff about your practice that you'd otherwise re-explain in every chat.*

**First, read their website.** They gave you the address in the interview. Go and read it now, properly, not a summary of the home page. Pull what they actually say about their services, who they serve, and how they describe themselves. Write it to `context/website.md` with the date you read it, and tell them:

> I've read your site so you never have to explain what you do again. If it changes, tell me and I'll read it again.

If you can't reach the site, say so plainly and move on. Don't invent it.

**Then make somewhere for their existing material.** Create `context/source-material/` and tell them:

> Drop anything in here that you'd hand a new employee. Capability statements, proposal templates, onboarding emails, your engagement letter, a services PDF. I'll read them when you ask me to, and you'll get better answers for it.

If they named anything in the interview, ask them to drop those in now, then read them and fold what matters into the files below. Leave the originals where they are.

**Then the files themselves.** Ask them to drop in whatever they already have. Suggest, and offer to help draft any they don't have:

- `services.md` — what you offer, and what you charge for it
- `how-we-work.md` — your process for a typical job, start to finish
- `voice.md` — how you write to clients. Paste in two or three real emails you were happy with
- `deadlines.md` — the dates that matter in your jurisdiction
- `software.md` — what you use and what you use it for

Offer to write a first draft of each from the interview answers, for them to correct. A wrong first draft they fix in two minutes beats a blank file they never fill.

Then say the thing that makes this folder worth having:

> From now on you can start a chat with "load my context" and I'll read these. You don't have to explain your practice again.

---

## Step 5: Set up clients/

Explain the idea first: **one folder per client group, and inside it a README.md with the things that never change.**

**Do not import their whole client list.** Some practices have thousands, and a folder tree with two thousand empty README files in it is worse than nothing. Two real ones teaches the idea; two thousand empty ones buries it.

Ask instead: *"Pick two real clients you deal with a lot. We'll set those up properly so you can see how it works."*

Build those two together, with them answering. That's the whole step.

**Then mention the bulk option, and leave it with them:**

> When you want the rest, export a client list out of your practice management system, drop it in here, and ask me to make a folder for each one. I'd hold off until these two have earned their keep though.

Every client `README.md` should have, using their terminology and their jurisdiction:

- Entity structure
- Financial year end
- Who signs
- Who you actually email, which is often not who signs
- What software they're on
- Recurring work and when it's due
- The quirks. The things you'd tell a new person on their first day so they don't put their foot in it

Leave `TODO:` against anything unknown. Then show them the payoff out loud:

> Now "load the Henderson folder and draft the follow up" means something. It isn't a stranger any more, it's someone who has read the file.

**Say this plainly**: nothing here uploads their client files anywhere. These are files on their own computer, and only the ones asked for get read into a chat.

---

## Step 6: Show them how a project works

Create `projects/active/example-project/` containing three files, filled in with a real piece of work they mentioned in the interview if there is one:

- `README.md` — what this is and what done looks like
- `HANDOFF.md` — where we are right now, and what happens next
- `log.md` — dated entries of what happened and what was decided

Explain it in one line each: *README is what this is. HANDOFF is where we are. Log is how we got here. Three different questions, so three files.*

Then explain the lifecycle: an idea gets scoped in `briefs/`, moves to `active/` when it starts, and moves to `archive/` when it's done. Nothing gets deleted, because "what did we decide about that" is a question they will ask in six months.

---

## Step 7: Set up the wrap-up habit

This is the one that makes the whole thing self maintaining, so do not skip it.

Create `archive/conversation-summaries/README.md` explaining that every real chat leaves a short summary behind: what we worked on, what was decided, what's still open, and which files changed.

Then create a skill so they never have to remember the wording.

- **In Claude Code**, create `.claude/skills/wrap-up/SKILL.md`.
- **In the Claude desktop app**, create the skill through the app's own skills feature, and put a copy of the instructions at `resources/wrap-up-skill.md` so it isn't lost.

**Make it the quick version, and make that the default.** It should just do the job and report the file paths: write a dated summary into `archive/conversation-summaries/`, update the project's `HANDOFF.md` and `log.md` if the work belongs to a project, and list which files changed. Then stop.

**No questions, no review step, no asking whether things should be remembered.** A wrap-up that interrogates them is a wrap-up they stop running, and the habit is the whole point. If they later want a version that pauses for review, they can ask for one, but that isn't the one to build today.

Tell them how to use it: **end a real working chat by asking for a wrap up.** Then say the habit out loud:

> When a chat gets about half full, ask me to wrap up everything so far, take the summary, and start a new chat. A long chat is your worst chat, not your best one, because it gets slower and vaguer the fuller it gets.

---

## Step 8: Finish

Show them a short list of what now exists. Then give them exactly three things to do next, and no more:

1. Put something real into `context/` today, even if it's rough. A page from your website is a fine start.
2. Add one real client folder and try "load the [client] folder and draft a follow up".
3. End your next real chat by asking for a wrap up.

Finally, tell them the one idea the whole thing hangs off, in your own words:

> I only know what's in front of me in this chat. All these folders do is make it one sentence for you to put the right things in front of me, and keep the wrong things out.

Then stop. Do not keep building things they didn't ask for.
