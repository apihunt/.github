<a href="https://apihunt.io"><img src="https://raw.githubusercontent.com/apihunt/.github/main/profile/banner.png" alt="API Hunt: find the tool and see what it costs" width="100%"></a>

[API Hunt](https://apihunt.io) is a directory of APIs, MCP servers, AI products and skills. Search by the job you need done, like "send a text", and see how each tool works, whether it connects to Claude, and what it costs where we've checked.

| Looking for | Go to |
| --- | --- |
| An API | [apihunt.io/apis](https://apihunt.io/apis/) |
| An MCP server run by the company itself | [apihunt.io/mcp](https://apihunt.io/mcp/) |
| Skills for Claude Code and other agents | [apihunt.io/skills](https://apihunt.io/skills/) |
| Tools that work well together | [apihunt.io/stacks](https://apihunt.io/stacks/) |
| Somewhere to host | [apihunt.io/categories/hosting](https://apihunt.io/categories/hosting/) |
| Breaches, shutdowns and price changes | [apihunt.io/news](https://apihunt.io/news/) |

## Add a skill with one command

```bash
npx apihunt/cli add anthropics/skills -s pdf
```

It checks the skill for hidden text and risky commands before it installs. [See what we look for](https://apihunt.io/skills/audits/), or [read the code](https://github.com/apihunt/cli).

## Use the directory from your agent

Search API Hunt from Claude Code:

```bash
claude mcp add --transport http apihunt https://apihunt.io/api/mcp
```

Or call the API. It's free for 1,000 calls a day, with no key:

```bash
curl "https://apihunt.io/api/v1/search?q=send+a+text"
```

The full description is at [apihunt.io/openapi.json](https://apihunt.io/openapi.json).

## List your product

[Paste your link](https://apihunt.io/submit/). We read your site and write the listing, and you check it. It's free. Paid places are always marked, and paying never changes a score.

Found a mistake? Email [hi@apihunt.io](mailto:hi@apihunt.io).
