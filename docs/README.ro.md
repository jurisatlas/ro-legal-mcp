[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | **Română**

# Cercetare juridică oficială pentru asistentul dvs. AI — România (`ro-legal-mcp`)

Acest server Model Context Protocol (MCP) gratuit, în modul doar citire, conectează aplicația dvs. AI (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) la Portalul Legislativ (`legislatie.just.ro`), ReJust (`rejust.ro`) și Înalta Curte de Casație și Justiție (`scj.ro`) pentru **România**.

**Gratuit & Open Source (MIT) · Doar citire de pe portaluri oficiale · Fără chei API · Nu atinge fișierele personale · Dezinstalare cu 1 clic**

---

## Instalare simplă (Fără programare, fără ZIP)

> [!TIP]
> **Instalator dintr-un singur fișier (Fără extragere ZIP):** Descărcați doar fișierul de mai jos și faceți dublu clic — descarcă automat toate fișierele necesare de pe GitHub în fundal și deschide fereastra de configurare. Arhiva ZIP completă (`<> Code` → `Download ZIP`) rămâne disponibilă opțional.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/ro-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/ro-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Aveți nevoie de mai multe țări? Folosiți **[Instalatorul unificat multi-țară (jurisatlas/cli)](https://github.com/jurisatlas/cli)** sau **[jurisatlas-mcp](https://github.com/jurisatlas/jurisatlas-mcp)**.

1. **Descărcați 1 fișier:** Faceți clic pe linkul Windows (`.bat`) sau macOS (`.command`) de mai sus (sau opțional ZIP complet).
2. **Dublu clic pentru lansare:** Lansatorul descarcă automat fișierele necesare de pe GitHub în fundal și deschide asistentul vizual.
3. **Conectarea aplicațiilor AI:** Verificați aplicațiile detectate automat (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), apăsați **Install to Selected AI Clients** și reporniți aplicația AI.

**Notă pentru ChatGPT Desktop / Web & Claude Web:** Aceste aplicații folosesc un URL HTTPS MCP la distanță (`--transport streamable-http`, vedeți mai jos).

### Conectare prin link MCP sau JSON

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `ro-legal-mcp` via `https://github.com/jurisatlas/ro-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `ro-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Apare un avertisment Windows SmartScreen sau macOS Gatekeeper? (Normal și sigur)</b></summary>

- **Windows (SmartScreen):** Faceți clic pe **Mai multe informații (More info)** → **Rulați oricum (Run anyway)**.
- **macOS (Gatekeeper / Sequoia):** Deschideți **Configurări sistem → Confidențialitate și securitate** și apăsați **Deschideți oricum (Open Anyway)**.

</details>

**Securitate & Dezinstalare cu 1 clic:** Funcționează exclusiv în modul doar citire pe portaluri oficiale publice și nu accesează documentele dvs. personale. Pentru dezinstalare, redeschideți instalatorul și apăsați **Uninstall / Remove**.

---

## Încercați acum: 3 exemple de prompturi

1. > Verifică referința `ECLI:RO:ICCJ:2024:001 or Legea nr. 287/2009` în registrele oficiale pentru România și rezumă norma sau soluția pronunțată.
2. > Caută legislația aplicabilă și jurisprudența relevantă din România pentru o problemă juridică concretă, cu linkuri oficiale.
3. > Prezintă gradele de jurisdicție din România și găsește hotărâri recente ale Curților de Apel.

---

## Gradele de jurisdicție și sursele oficiale

| Grad de jurisdicție | Instanțe acoperite |
|:---|:---|
| **Fond (Judecătorii și Tribunale)** | 176 Judecătorii (Local District Courts) & 42 Tribunale (County Courts in first instance) |
| **Apel (15 Curți de Apel)** | 15 Curți de Apel (București, Cluj, Iași, Timișoara, Constanța, Brașov, Craiova, Galați, Ploiești, Pitești, Suceava, Bacău, Oradea, Alba Iulia, Târgu Mureș) & Curtea Militară de Apel |
| **ÎCCJ și Curtea Constituțională** | Înalta Curte de Casație și Justiție (ÎCCJ — scj.ro) & Curtea Constituțională a României (CCR) |

- **Portalul Legislativ (legislatie.just.ro):** [https://legislatie.just.ro](https://legislatie.just.ro) (`legislatie.just.ro`, `cdep.ro`)
- **ReJustCSM (rejust.ro — Over 35 Million Judgments from all Judecătorii, Tribunale & Curți de Apel) + ÎCCJ:** [https://www.rejust.ro](https://www.rejust.ro) (`rejust.ro`, `scj.ro`, `ccr.ro`, `portal.just.ro`)

---

<details>
<summary><b>Referință tehnică pentru dezvoltatori (6 instrumente MCP, 3 prompturi, uvx, JSON manual & Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in Romania. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for Romania, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Courts of Appeal (Curți de Apel), `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for Romania. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every Romania citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/ro-legal-mcp/archive/refs/heads/main.zip ro-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/ro-legal-mcp/archive/refs/heads/main.zip ro-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "ro-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/ro-legal-mcp/archive/refs/heads/main.zip",
        "ro-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

**VS Code (`Code/User/mcp.json` — uses `"servers"` + `"type": "stdio"`):**

```json
{
  "servers": {
    "ro-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/ro-legal-mcp/archive/refs/heads/main.zip",
        "ro-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

</details>

---

> **Nu constituie consultanță juridică:** JurisAtlas este un instrument de cercetare. Verificați întotdeauna sursele oficiale. Doar `VERIFIED_OFFICIAL_RECORD` provine dintr-un API oficial. ([MIT License](../LICENSE))
