# github-actions-mcp

MCP-serveri GitHub Actions -integraatioon. Tarjoaa seuraavat työkalut:

| Työkalu | Kuvaus |
|---|---|
| `list_workflows` | Listaa repositorion kaikki workflow-tiedostot |
| `list_workflow_runs` | Listaa workflow-ajot (suodatus: branch, status, workflow) |
| `get_workflow_run` | Yksittäisen ajon tiedot ja status |
| `get_workflow_run_jobs` | Ajon jobit ja stepit statuksineen |
| `get_workflow_run_logs` | Lataa ja pura lokit tekstinä |
| `rerun_workflow` | Käynnistä ajo uudelleen (kaikki tai vain epäonnistuneet) |

## Asennus

```bash
cd github-actions-mcp
pip install mcp
```

## Käyttö (stdio)

```bash
export GITHUB_TOKEN=ghp_...
python server.py
```

## Claude Desktop / mcp-client konfiguraatio

`claude_desktop_config.json` tai vastaava:

```json
{
  "mcpServers": {
    "github-actions": {
      "command": "python",
      "args": ["/polku/github-actions-mcp/server.py"],
      "env": {
        "GITHUB_TOKEN": "ghp_..."
      }
    }
  }
}
```

## Tarvittavat GitHub token -oikeudet

- `actions:read` — workflow-ajot, jobit, lokit
- `actions:write` — rerun (valinnainen)
