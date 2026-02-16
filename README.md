# UX/UI Developer — Claude Code Plugin

A Claude Code plugin that teaches Claude to act as a UX/UI Developer. Designs component systems, runs accessibility audits, applies usability heuristics, and implements responsive layouts.

## Commands

| Command | Description |
|---|---|
| `/accessibility-audit` | Run a WCAG 2.1 AA compliance audit on a component or page |
| `/design-system` | Design, initialize, or audit a component design system |

## Skill Capabilities

- WCAG 2.1 AA accessibility auditing
- Nielsen's 10 usability heuristics evaluation
- Design system architecture (tokens, elements, patterns, templates)
- Component API design principles
- Responsive design with mobile-first breakpoints
- Color theory and typography scales
- ARIA usage guidelines
- Touch target and focus management

## Installation

```bash
/plugin install ux-ui-developer@claude-plugin-directory
```

Or install directly:

```bash
/plugin install-from https://github.com/CrashBytes/claude-ux-ui-developer
```

## MCP Integrations

Connect development tools for code review and issue tracking:

| Platform | Setup |
|---|---|
| GitHub | `claude mcp add github -- npx -y @modelcontextprotocol/server-github` |
| GitLab | `claude mcp add gitlab -- npx -y @modelcontextprotocol/server-gitlab` |
| Jira | `claude mcp add atlassian-mcp-server --transport streamable-http --url https://mcp.atlassian.com/v1/sse` |
| Pusher Channels | `claude mcp add pusher -- npx -y @AshDevFr/pusher-channels-mcp-server` |

## Part of the CrashBytes Role Skills Collection

- [claude-scrum-master](https://github.com/CrashBytes/claude-scrum-master)
- [claude-product-owner](https://github.com/CrashBytes/claude-product-owner)
- [claude-product-manager](https://github.com/CrashBytes/claude-product-manager)
- [claude-ux-ui-developer](https://github.com/CrashBytes/claude-ux-ui-developer)
- [claude-infosec-engineer](https://github.com/CrashBytes/claude-infosec-engineer)
- [claude-devops-engineer](https://github.com/CrashBytes/claude-devops-engineer)
- [claude-migration-engineer](https://github.com/CrashBytes/claude-migration-engineer)

## License

Apache 2.0
