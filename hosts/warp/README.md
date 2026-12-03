# Warp Terminal

| Field | Value |
|---|---|
| **eko status** | `docs` |
| **Domain** | distribution pointer only |
| **Upstream** | https://github.com/eko-im/multi-agent-os |
| **Compat matrix** | [MULTI-HARNESS-COMPAT.md](../../docs/MULTI-HARNESS-COMPAT.md) |

## Discovery install (best-effort)
```bash
npx skills add eko-im/multi-agent-os -g -a '*' -y
```
Warp’s third-party “plugin mall” surface is thin vs Claude/Pi/OpenCode. eko keeps short discovery notes only — no fabricated Warp marketplace format.

When skills CLI gains a stable Warp agent id, pin it in `registry/catalog.json` `providers.warp.install` and here.
