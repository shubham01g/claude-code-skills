# SKILLS: the skill that finds other skills for you

You commented "SKILLS," so here's the setup.

**The skill:** [find-skills on skills.sh](https://skills.sh/vercel-labs/skills/find-skills) (by Vercel, free, open source)

find-skills is the number one skill on [skills.sh](https://skills.sh/), with 4.4 million installs. Tell your agent what you're trying to do. It searches the open skills directory for the best match and installs it for you. No more hunting through GitHub.

It works with Claude Code, Codex, Cursor and dozens more agents.

## Setup

You need Node.js 22.20 or later. Then run this in your project:

```
npx skills add https://github.com/vercel-labs/skills --skill find-skills
```

Add `-g` to make it available in every project.

## Try it

Just ask Claude Code in plain words:

```
Find a skill for writing LinkedIn posts.
```

```
How do I make better slide decks? Is there a skill for that?
```

It runs the search, shows you the best matches and installs the one you pick.

## Prefer to browse yourself?

```
npx skills find
```

Or scroll the leaderboard at [skills.sh](https://skills.sh/).

## Good to know

- A skill is just instructions (and sometimes scripts) your agent will follow. Glance at a skill's page before you install it, the same way you would with any app.

---

Made by [@shubham_gunjal_ai](https://instagram.com/shubham_gunjal_ai). I'm not affiliated with Vercel.
