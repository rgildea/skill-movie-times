# movie-times

An [Agent Skill](https://agentskills.io) that finds current movie showtimes for any theater or location.

## Usage

```
/movie-times Providence Place Mall tonight
/movie-times Boston Common
/movie-times AMC 30 Providence
```

## Install

**With the `skills` CLI** (recommended):
```bash
npx skills add rgildea/skill-movie-times --skill movie-times -g -a claude-code -y
```

**Manually (Claude Code)**:
```bash
mkdir -p ~/.claude/skills/movie-times
curl -o ~/.claude/skills/movie-times/SKILL.md \
  https://raw.githubusercontent.com/rgildea/skill-movie-times/main/movie-times/SKILL.md
```

## How it works

The skill instructs the agent to:
1. Search for the theater or location
2. Fetch showtimes from reliable sources (Atom Tickets, Moviefone) in preference order
3. Present results as a clean table with movie, rating, runtime, and showtimes

Fandango is intentionally skipped — it uses dynamic JavaScript that prevents reliable fetching.

## Compatibility

Works with any [Agent Skills-compatible](https://agentskills.io/clients) agent that has web search and fetch capabilities, including Claude Code, OpenCode, Cursor, and others.

Requires internet access.

## License

MIT
