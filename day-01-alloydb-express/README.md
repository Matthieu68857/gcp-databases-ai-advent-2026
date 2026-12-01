# Day 01: AlloyDB Express

![AlloyDB Express](./assets/alloydb-express.png)

Links and agent skill setup for AlloyDB Express (Preview, PostgreSQL 18).

## Docs

- [AlloyDB Express overview](https://docs.cloud.google.com/alloydb/docs/express-overview) (capabilities, free tier, regions, preview limits)
- [Create and manage AlloyDB Express clusters](https://docs.cloud.google.com/alloydb/docs/create-manage-express-clusters)
- [AlloyDB release notes](https://docs.cloud.google.com/alloydb/docs/release-notes)

## Official Google agent skill

Google ships an `alloydb-express` skill inside [GoogleCloudPlatform/alloydb-plugin](https://github.com/GoogleCloudPlatform/alloydb-plugin) (built on [MCP Toolbox](https://github.com/googleapis/mcp-toolbox)):

- [skills/alloydb-express](https://github.com/GoogleCloudPlatform/alloydb-plugin/tree/main/skills/alloydb-express)

Install in Google Antigravity (IDE or CLI):

```bash
agy plugin install https://github.com/GoogleCloudPlatform/alloydb-plugin
```

Install in Claude Code:

```text
/plugin install alloydb@claude-plugins-official
```

Install in Codex:

```bash
codex plugin marketplace add GoogleCloudPlatform/data-cloud-plugins
codex plugin add alloydb@data-cloud-plugins
```

Other [Agent Plugins (v1)](https://github.com/agentplugins/agent-plugins-spec) clients (VS Code, Cursor, GitHub Copilot, Kiro) can install directly from `https://github.com/GoogleCloudPlatform/alloydb-plugin`.

## Related

- [GoogleCloudPlatform/data-agent-kit-plugin](https://github.com/GoogleCloudPlatform/data-agent-kit-plugin)
- [googleapis/mcp-toolbox](https://github.com/googleapis/mcp-toolbox)
