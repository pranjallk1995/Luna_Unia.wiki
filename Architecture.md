## Architecture

### Luna ecosystem

![Luna ecosystem architecture](https://github.com/pranjallk1995/Luna_Unia/raw/main/docs/luna-ecosystem.svg)

Every Luna app but Luna Socia is a React UI plus a FastMCP service on Luna Sentia's
`luna_sentia_network`; Socia, the owner's chat with Luna, is one service with no MCP
server. Each app's data lives in Sentia's PostgreSQL, people sign in through Sentia's
`auth`, and model calls go through Sentia's model monitor, which times each one, samples
the GPU and keeps Socia's chat model resident, to its Ollama. Socia's pictures come from
Sentia's ComfyUI, which takes turns with Ollama on the GPU. Visia's SigLIP 2, Vibia's CLAP
and Lexia's Docling run inside those apps instead, each in a process that exits when idle.
Orange lines are Visia image URLs that other apps use: food images for Vita, room images
for Lumia, and cover art for Vibia. Grey dashed lines are planned: links into Fiora (tax
details from Lexia, transaction image and icon URLs from Visia). Luna Unia is the one home
for the other apps, on port 42069: it checks which Luna stacks are running and opens each
one with the shared sign-in. The purple line is the mood and beats of the track Vibia
plays, which Lumia's lights follow.

| Component | Technology | Purpose |
| --- | --- | --- |
| UI (`luna-unia-ui`, `:42069`) | React + TypeScript (Vite), served by a Starlette gateway | App cards with live status; each running app's card opens it |
| Sign-in | Luna Sentia's `auth` | The shared `luna_sso` session, plus Unia's own allowlist |

## How detection works

Unia joins `luna_sentia_network` and asks every stack's services, all at once, whether
they answer (2 seconds at most each):

| Stack | Checks | Card opens |
| --- | --- | --- |
| Visia, Vita, Lumia, Fiora, Lexia, Vibia | `http://luna-<app>-ui:8501/_stcore/health` (kept by the React apps as an alias of `/health`), then `http://luna-<app>-mcp:8000/health` | The app's UI |
| Socia | `http://luna-socia-ui:8501/health`; it has no MCP server | The chat, for the owner only |
| Sentia | Adminer (`luna-sentia-adminer:8080`), sign-on (`luna-sentia-auth:8000/health`), models (`luna-sentia-ollama:11434/api/version`), the model monitor (`luna-sentia-monitor:8000/health`), and ComfyUI (`luna-sentia-comfyui:8188/system_stats`) | Its user settings, with links to Adminer, the model monitor, and ComfyUI |

- **Running:** every check answers. The card opens the app.
- **`MCP not responding`** (or another service): the UI answers but a service behind it
  does not. The card still opens the app, which may show errors until that service is up.
- **Not running:** the UI does not answer. The card is dimmed and does not open.

The grid checks again every 15 seconds while the page is open; **Check again** checks
at once. Unia finds stacks by these network aliases, so it needs no Docker socket and
sees nothing else on the host. The list of stacks, their descriptions, and their
localhost ports is `LUNA_APPS` in `ui/config.py`; add a new app there.

## Who sees what

Unia shows each person only the apps they can use. Apps the owner has hidden at Luna Sentia's `/admin` do not appear, within about a minute, and only the owner sees Sentia's services. Set `LUNAUNIA_ALLOWED_EMAILS` to `*` for everyone with a Luna account, or to a comma-separated list. Unia keeps no data of its own; see [Users and separate storage](https://github.com/pranjallk1995/Luna_Sentia#users-and-separate-storage).
