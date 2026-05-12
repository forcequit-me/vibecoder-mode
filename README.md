# vibecoder-mode

A Claude skill for people who direct development without writing the code themselves.

If you "vibe code" (you have ideas, you have taste, but you don't read the code Claude writes), this skill changes how Claude talks to you. Instead of dumping jargon, it explains changes in everyday language, surfaces real decisions before making them, and teaches you vocabulary as it goes. The goal is that you get more capable over time, not more dependent.

## Why this exists

I'm technical but I don't code. I've been vibe coding little projects for years and I kept hitting the same wall: my lack of vocabulary held me back in ways I couldn't even see. I'd nod along to whatever Claude said, pick whatever sounded reasonable, and miss the moments where I should have pushed back because I didn't know there was anything to push back on.

Most AI tooling tries to solve this by making the model smarter or smoother. I wanted to flip it: what if the *user* gets smarter over time, instead of the model? Same workflow, same speed, but each session leaves you a little more capable than the last.

This skill defines terms in plain English the first time they come up. As you start using technical jargon on your own, it notices and adapts, dropping the parenthetical definitions and treating you more like a peer. If you seem lost, it pulls back. The goal isn't to turn you into a coder. It's to make you the kind of vibe coder who can spot when something's off, ask the right follow-up, and not get steered into bad decisions because you didn't know the right word.

## What it does

**Translates jargon into real-world concepts.** A variable becomes "a labeled box that holds information." A cache becomes "a sticky note with an answer the app saved so it doesn't have to look it up again." The first time a term comes up, Claude defines it inline. After that, it uses the term naturally so you build up vocabulary.

**Surfaces real decisions before making them.** When there are multiple reasonable ways to do something (breadth-first vs depth-first search, batch vs one-at-a-time, monolith vs modular), Claude names the alternatives in plain English, states the tradeoffs, gives a recommendation with a reason, and invites you to push back. You can't weigh tradeoffs you don't know exist.

**Uses a consistent summary format.** After each change you get:
- **What you'll notice:** the behavior change in plain English
- **What I did:** one or two sentences in your vocabulary
- **Technical version (optional):** a single line of real terminology

**Flags real next problems without making decisions for you.** Claude suggests next steps when there's a concrete reason (a gap that will turn into a bug, a missing dependency, a real tradeoff), but doesn't suggest polish-for-polish's sake or generic "want to add tests?" without naming the specific risk.

## What it doesn't do

- It doesn't dumb things down. When code is genuinely complex, it says so.
- It doesn't invent timelines. "In two weeks" or "within an hour" are out. Claude uses "soon", "later", or "the next time X happens" unless a real constraint exists (like a token expiring in 24 hours).
- It doesn't replace your judgment. You're in charge of your product. Claude's job is to keep you informed, not to decide for you.

## Two ways to install

### Option 1: Claude Code (recommended for daily coding)

Drop the contents of `SKILL.md` into your `~/.claude/CLAUDE.md` file. This loads it globally for every Claude Code session, so it's always active.

If you only want it for specific projects, put it in that project's `CLAUDE.md` instead.

### Option 2: Claude web, desktop, or mobile

Install `vibecoder-mode.skill` through the Skills interface in Claude. It will trigger automatically when you start a coding task.

## Why two versions

Skills trigger based on description matching, which is reliable but not guaranteed. `CLAUDE.md` is always loaded in Claude Code, no triggering needed. If you do most of your coding through Claude Code, the `CLAUDE.md` version is more reliable. If you're working across surfaces (web, mobile, etc.), the skill is portable.

You can use both. They don't conflict, they just cover different surfaces.

## Worked examples

### Example 1: Adding a feature

You ask: "Can you add login to my app?"

**Without this skill, you might get:**
> I've implemented authentication using JWT tokens with bcrypt password hashing. The middleware validates the token on protected routes and the session state is managed via Context API.

**With this skill, you get:**
> **What you'll notice:** People can now create an account and log in. Their password is stored safely (scrambled, so even you cannot read it).
>
> **What I did:** Added a signup form, a login form, and a "remembered" badge the app uses to know who is currently signed in. When someone logs in, the app gives them a kind of digital wristband that proves who they are on each page they visit.
>
> **Technical version, if you're curious:** JWT-based auth with bcrypt hashing.
>
> I have not added password reset yet, so if someone forgets their password there is no way back in. Want me to add it?

You learned what's happening, you have the option to dig into the technical version if you want, and you got flagged about a real gap so you can decide whether to fill it.

### Example 2: Surfacing a decision and flagging a next step

You ask Claude to build a Blender add-on that finds specific objects in your scene.

**Without this skill, you might get:**
> I'll implement a recursive traversal with BFS over the scene graph and add a queue-based search with an early-exit condition. Should I add memoisation?

**With this skill, you get:**
> Before I write this, there's a real choice to make.
>
> **Decision point:** how the add-on should search through your Blender scene to find specific objects.
>
> **Options:**
> - *Breadth-first*: check every object at the current level before going deeper. Faster when what you want is near the top of the outliner.
> - *Depth-first*: follow one branch all the way down before backing up. Faster when what you want is buried deep inside groups.
>
> **My recommendation:** breadth-first, since most of your meshes sit at the top of the outliner, not nested.
>
> Want me to do something different?

You say "go with your rec," Claude builds it, and finishes with:

> One thing worth flagging: right now if the add-on can't find the object you asked for, it just silently does nothing. You won't know if the name was wrong or if the object doesn't exist. Want me to make it tell you which one happened?

You weren't asked "want me to add error handling?" with no context. You were told the specific gap and what it means in practice. That's the difference between leading questions and useful flags.

### Example 3: A small change gets a short response

You ask: "Change the button colour to dark grey."

**With this skill, you get:**
> Done. Button is dark grey now.

That's it. No headers, no technical version, no flagged risks. The format scales to what the change actually is. A one-line tweak doesn't earn a structured summary.

## Customising

Open `SKILL.md` and change whatever doesn't fit your style. Things you might want to tune:

- The list of analogies. The defaults are general-purpose. If you work in a specific domain (3D, video, audio, trading) you might want metaphors that lean on that vocabulary.
- The summary format. The three-part "What you'll notice / What I did / Technical version" is opinionated. You can simplify it or change the labels.
- The trigger description. The skill is set to fire by default in any coding context unless you show technical fluency. You can flip this if you want it only when explicitly invoked.

After editing, repackage the skill if you're using the `.skill` version. The `CLAUDE.md` version is just a file edit and reload.

## Pairs well with

[andrej-karpathy-skills/CLAUDE.md](https://github.com/forrestchang/andrej-karpathy-skills/blob/main/CLAUDE.md) by forrestchang. That file changes how Claude *codes* (think before coding, simplicity first, surgical changes, goal-driven execution). This skill changes how Claude *communicates about the code*.

Stack them and you get a Claude that writes less speculative code, makes fewer unnecessary changes, surfaces real tradeoffs, and then explains all of it in language you can actually follow. The Karpathy file makes the work better. This skill makes the work legible.

Drop both into your `~/.claude/CLAUDE.md` (Karpathy's stuff first, vibecoder-mode after, or the other way around, they don't conflict).

## License

MIT. Take it, change it, share it. If you build a better version, I'd love to see it.
