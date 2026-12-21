# Claude setup

## MCP servers
- motion: `claude mcp add --scope user --transport http motion https://mcp.motion.dev`
- aplus: `claude mcp add --scope user aplus -- npx -y @ink-waffle/aplus-mcp` (author on GitHub: ink-waffle)
- sisu: `claude mcp add --scope user sisu -- npx -y @ink-waffle/sisu-mcp` (https://github.com/ink-waffle/sisu-mcp)
- moodle: clone https://github.com/ayaanjamil/mc-mcp, run `npm install && npm run build`, then `claude mcp add --scope user moodle -- node <path>/build/index.js` (author on GitHub: ayaanjamil)
- rea (Windows): `claude mcp add --scope user rea -- cmd /d /c npx -y rea-agents@6.8.0 mcp`
- Claude Docs, Gmail, Google Calendar, Google Drive, Microsoft 365: connect in claude.ai settings

## Plugins
- ponytail: `claude plugin marketplace add DietrichGebert/ponytail` then `claude plugin install ponytail@ponytail`

## Skills (copy into ~/.claude/skills)
- animation-vocabulary
- design-taste-frontend
- emil-design-eng
- find-skills
- humanizer (https://github.com/blader/humanizer, copy its SKILL.md)
- impeccable
- llm-council
- reverse-engineer-anything
- search-first

## Skills (come with Claude Code or the account)
- artifact-capabilities, artifact-design, artifact-diagramming
- built-in-browser, chrome-browser, claude-in-chrome, computer-use
- claude-api, code-review, dataviz, deep-research, docs, docx
- fewer-permission-prompts, google-workspace, import-memory, init
- keybindings-help, loop, pdf, plugin-authoring, pptx, run, schedule
- security-review, simplify, skill-creator, update-config, xlsx
