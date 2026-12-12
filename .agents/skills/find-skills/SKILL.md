---
name: find-skills
description: Helps users discover and install agent skills when they ask questions like "how do I do X", "find a skill for X", "is there a skill that can...", or express interest in extending capabilities. This skill should be used when the user is looking for functionality that might exist as an installable skill.
---

# Find Skills

1. Identify the user's domain and task. Check the [skills.sh leaderboard](https://skills.sh), then search with `npx skills find [query] [--owner <owner>]`. Try synonyms or an official publisher when needed.
2. Check the publisher, install count, and source repository before recommending a skill. Prefer reputable sources and 1,000 or more installs. Treat fewer than 100 installs or repository stars with caution.
3. Present each suitable skill's name, purpose, publisher, install count, skills.sh link, and install command. With user approval, run `npx skills add <owner/repo@skill> -g -y` for a global, noninteractive install.
4. If the search finds no suitable skill, offer to help directly or suggest `npx skills init <name>` to start a new skill.

Use `npx skills update` to update installed skills.
