# stepflag — Claude Code plugin for stepflag.com

Connects Claude Code to [StepFlag](https://stepflag.com) and lets it work from a board. You add
wishes as cards, Claude reviews them against your code, and it builds only the ones you approve.

```sh
claude plugin marketplace add vanami/claude-plugins
claude plugin install stepflag@vanami
```

Start `claude` in your repository, run `/mcp`, pick stepflag and authenticate. Then run
`/stepflag:setup` once per repository.

| Skill | What it does |
| --- | --- |
| `/stepflag:setup` | Creates or adapts the project, its statuses and tags, and adds a section to your CLAUDE.md |
| `/stepflag:board` | Reviews new cards, follows up on answers and builds the approved ones. "Check the board" does the same |

Claude acts as you in StepFlag, with your permissions, and every change is in the audit log. The skills
tell it never to set Approved or Done, and to check that a person approved a card before it builds.

Step-by-step guide: [stepflag.com/docs/mcp/claude-code-board](https://stepflag.com/docs/mcp/claude-code-board).
