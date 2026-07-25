# MCP Server — Publishing Steps (do these to actually appear in directories)

Everything technical is deployed and the local git repo is committed. These are the
**account-owned / interactive** steps only you can run. Do them in order; #1 and #2
are what make you discoverable.

Replace `YOURUSER` with your GitHub username everywhere below.

---

## 1. Push to GitHub → unblocks Glama + GitHub MCP Registry

The repo is already committed locally on branch `main`. Create the remote and push.

**a. Create an empty PUBLIC repo** at https://github.com/new
   - Name: `pops4-mcp-catalog`
   - Public, **do NOT** add a README/license (we already have them)

**b. Push:**
```bash
cd Projects/pops4-mcp-catalog
git remote add origin https://github.com/YOURUSER/pops4-mcp-catalog.git
git push -u origin main
```

**c. Add the discovery topic** (this is how Glama finds it):
   On the repo page → gear icon next to "About" → Topics → add: `mcp-server`
   (also add: `mcp`, `model-context-protocol`, `cloudflare-workers`)

> ⚠️ Before pushing, remember the repo is PUBLIC. `worker.js` is included. It contains
> only a public Google site-verification token (safe) and a KV namespace id (an
> identifier, not a secret). Nothing sensitive — but give it a glance if you want.

---

## 2. Publish to the Official MCP Registry → propagates to PulseMCP, etc.

This is the single highest-leverage step. Uses `server.json` (already valid).

**a. Install `mcp-publisher`** (Windows binary) from:
   https://github.com/modelcontextprotocol/registry/releases
   Put the `.exe` somewhere on your PATH.

**b. Prove namespace ownership + publish.** Current name is `com.huanggoodman.pops4`
   (branded, needs a DNS-TXT record):
```bash
cd Projects/pops4-mcp-catalog
mcp-publisher login dns --domain huanggoodman.com
#   ^ prints a TXT record. Add it in Cloudflare DNS for huanggoodman.com, then it verifies.
mcp-publisher publish
```

   **Faster alternative (no DNS):** switch the name to your GitHub namespace and prove
   via GitHub instead. Tell me and I'll edit `server.json` to
   `io.github.YOURUSER/pops4-mcp-catalog`, then:
```bash
mcp-publisher login github
mcp-publisher publish
```

---

## 3. Smithery

Go to https://smithery.ai/new and paste the remote URL:
```
https://mcp.pops4.com/mcp
```

---

## 4. mcp.so

Submit via their GitHub issue/PR form with the same URL:
```
https://mcp.pops4.com/mcp
```

---

## 5. Watch the logs over the weekend (optional)

Stream live MCP traffic to see if anyone hits the server:
```bash
cd Projects/pops4-mcp-catalog
wrangler tail pops4-mcp-catalog --format pretty
```

---

## Status snapshot (already done — no action needed)

- [x] Worker deployed, 10 tools live at `https://mcp.pops4.com/mcp`
- [x] SEP-1649 server-card live
- [x] SEP-1960 manifest live (`auth: none`)
- [x] Rich manifest (10 tools + vendor offer card) live
- [x] `server.json` created + schema-valid
- [x] Local git repo initialized + committed on `main` (README, LICENSE, .gitignore)
