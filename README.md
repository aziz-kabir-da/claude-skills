# claude-skills

A personal collection of [Claude](https://claude.ai) skills I've built and made public. Each skill lives in its own folder. Use them, fork them, modify them — the licence is permissive.

## What's a Claude skill?

A skill is a markdown file (`SKILL.md`) with a frontmatter description that tells Claude when to load it and what to do once loaded. When the description matches what the user is asking for, Claude reads the skill and follows its instructions for the rest of the conversation. Skills are how you give Claude consistent, reusable behaviour without retyping the same prompt every time.

## Skills in this repo

| Skill | What it does |
| --- | --- |
| [`belfast-shmick`](./belfast-shmick) | Adopts the persona of a North Belfast chancer — sweary, sharp-witted Hiberno-English spiv. Explicit summon required. |

More will be added over time.

## How to install a skill

Drop the skill's folder into your Claude skills directory — typically `~/.claude/skills/` for local setups, or the equivalent location in whichever Claude integration you're using.

```
~/.claude/skills/
└── belfast-shmick/
    └── SKILL.md
```

Claude picks the skill up the next time it loads. Each skill's `SKILL.md` documents its own triggers and behaviour at the top.

## Licence

MIT. See [LICENSE](./LICENSE). Use anything in here however you want, no need to ask.

## Contributing

These are personal skills, but if you spot a bug or have a sharper way of expressing something, pull requests are welcome.
