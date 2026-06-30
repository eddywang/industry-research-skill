# Industry Research — Local Setup Notes (2026-06-28)

## researcher CLI Build

The `researcher` binary is a Go CLI that must be compiled locally:

```bash
# Requires Go 1.22+
brew install go  # macOS

git clone https://github.com/geekjourneyx/industry-research.git /tmp/industry-research
cd /tmp/industry-research/researcher
go build -o researcher ./cmd/...

# Install to PATH
cp researcher ~/bin/researcher
chmod +x ~/bin/researcher
```

Verify: `researcher version` → "researcher dev"

## Provider Configuration

Config location: `~/.config/researcher/config.yaml`

```yaml
providers:
  bocha:
    enabled: true
    api_key: <BOCHA_API_KEY>
    endpoint: https://api.bocha.cn/v1/web-search
  volcengine:
    enabled: true
    api_key: <ARK_API_KEY>  # per-use key, NOT Agent Plan key
    model: doubao-seed-2-0-lite-260215
    endpoint: https://ark.cn-beijing.volces.com/api/v3/responses
```

## Critical Pitfall: ARK Key Types

火山方舟 has TWO incompatible key/endpoint systems:

| System | Base URL | Key | Billing |
|---|---|---|---|
| Agent Plan (套餐) | `/api/plan/v3` | Agent Plan key | AFP 预付额度 |
| 后付费 API | `/api/v3/responses` | Per-use API key | 按量计费 |

**researcher and tanso use the 后付费 API** (`/api/v3/responses`). Do NOT replace their key with an Agent Plan key — it will return `AuthenticationError`.

The keys shared with tanso (`~/.config/tanso/config.yaml`) are the same 后付费 keys.

## Relationship with Tanso

- **Tanso** = lightweight search tool (single queries, quick signals)
- **Industry Research** = full research pipeline (multi-agent, evidence ledger, red/blue team)
- They share the same Bocha and Volcengine keys
- They are complementary, not overlapping

## researcher CLI `run` Behavior

`researcher run` generates the workspace structure (question.json, claim_graph.json, trace_plan.json, etc.) but does NOT automatically perform web searches or fill evidence. The Agent must:
1. Read the trace plan
2. Perform searches using available tools (web_search, tanso, browser)
3. Fill the evidence ledger
4. Run multi-agent review (blue/red team)
5. Write final report

For quick research needs where the full pipeline is overkill, consider using tanso + web_search directly instead.
