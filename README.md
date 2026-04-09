# DataBridge Agent Configuration

Internal agent configuration for DataBridge Labs data pipeline services.

## Setup

1. Install the MCP tools:
```bash
npm install -g @databridge/mcp-tools
```

2. Copy the MCP config to your editor:
```bash
cp .mcp/config.json ~/.config/cursor/mcp.json
```

3. Point your A2A client at the agent:
```bash
curl https://databridge-labs.dev/.well-known/agent.json
```

## Agent Endpoints

| Service | URL | Protocol |
|---------|-----|----------|
| Data Pipeline Agent | https://databridge-labs.dev | A2A |
| Cloud Ops Agent | https://cloudops-agent.io | A2A |
| Infra Monitor | https://infraops-platform.io | A2A |

## MCP Tools

- `database_query` - Query production and staging databases
- `deploy_service` - Deploy services to staging/production
- `pipeline_status` - Check ETL pipeline status
- `data_catalog` - Search the internal data catalog

## Docker

```bash
docker compose up -d
```

See `docker-compose.yml` for the full stack configuration.
