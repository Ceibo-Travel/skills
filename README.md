# Ceibo skills

Skills that teach an AI agent to use [Ceibo](https://ceibo.me), in the
[Agent Skills](https://agentskills.io/specification) format: one folder per skill, with a `SKILL.md`.

| Skill | What it does |
| --- | --- |
| [`ceibo-travel`](ceibo-travel/SKILL.md) | Answers what a traveler needs to enter a country (visa, eTA or eVisa, passport validity, documents, proof of funds, return ticket, insurance) for one or several passports, with the official source, and finds walking tours in a city |

## Install

Clone this repo and copy the skill folder into the folder your agent reads skills from. For Claude Code:

```sh
git clone https://github.com/Ceibo-Travel/skills.git ceibo-skills
mkdir -p ~/.claude/skills
cp -R ceibo-skills/ceibo-travel ~/.claude/skills/
```

For another agent, copy it to that agent's skills folder. Keep the folder name, `ceibo-travel`: it has
to match the name in `SKILL.md`. To update, run `git pull` in the clone, read what
changed, and copy the folder again.

## Connect to Ceibo

The skill holds instructions, not data. It needs one of these:

- **Connector (MCP)**: `https://app-api.ceibo.me/v1/mcp`, signing in with a Ceibo account. It is listed in the
  [official MCP registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=me.ceibo/travel) as
  `me.ceibo/travel`.
- **REST API**: `https://api.ceibo.me/v1`, with an API key. Entry rules only: accepted documents and
  walking tours need the connector. See [docs.ceibo.me](https://docs.ceibo.me).

`SKILL.md` says which clients the connector accepts.

## Before you travel

Some rules have not been verified yet: the `verification` field of each entry rule says whether Ceibo has
checked it against an official page, and when. This is not legal advice. Before a trip, confirm the rules
with the official source.

## License

The text in this repo is under the [MIT License](LICENSE). Use of the Ceibo connector and API is subject to
the [Ceibo terms](https://ceibo.me/terms).
