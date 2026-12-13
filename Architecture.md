## Architecture

### Luna ecosystem

![Luna ecosystem architecture](https://github.com/pranjallk1995/Luna_Unia/raw/main/docs/luna-ecosystem.svg)

<!-- luna-models:start -->
**Which app uses which model.** All of them run on Luna Sentia, which keeps Socia's chat model on the GPU and lets the others visit; see its [Models](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#models) and [Changing a model](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#changing-a-model).

| Model | Served by | Used by | Before changing it |
| --- | --- | --- | --- |
| `huihui_ai/qwen3-vl-abliterated:8b-instruct` (Qwen3-VL 8B, uncensored) | Ollama, at 16k context for every app; in Socia's chat model's place while Luna looks at a photo | Lexia (`DOCUMENT_MODEL`), Visia (`VISION_MODEL`), Vibia (`CAPTION_MODEL`), Fiora (`OLLAMA_MODEL`), Socia's photo replies (`LUNASOCIA_VISION_MODEL`) | `model_checks/check_model.py`, then Lexia's, Visia's and Vibia's `model_evaluations/` and Socia's cat game |
| `huihui_ai/qwen3-abliterated:8b` (Qwen3 8B, uncensored) | Ollama, resident at `SENTIA_RESIDENT_CONTEXT` | Socia's chat (`LUNASOCIA_CHAT_MODEL`) | `model_checks/check_model.py --context 8192`, then Socia's `model_evaluations/` |
| `qwen3-embedding:0.6b` (Qwen3-Embedding 0.6B) | Ollama, resident beside Socia's chat model (1 GB, at 4k) | Lexia's semantic search and Scientia's search (`EMBEDDING_MODEL` in each); what Socia remembers by herself, and the lines of her memory a message is about (`LUNASOCIA_EMBED_MODEL`) | Re-embed with Lexia's `reindex_semantic_search`; train Socia's neurons again (her notebook 03, Part B) |
| Qwen-Image 2.1 Turbo (4-bit text encoder, int8 diffusion model) | Sentia's imagegen (diffusers), GPU, one picture at a time | Socia's pictures of Luna; pictures drawn on request in Vita (food), Vibia (covers), Visia (new images) and Scientia (entries) | A few pictures by hand |
| SigLIP 2 (`google/siglip2-base-patch16-224`) | Visia itself, GPU only | Visia's meaning search | Pinned in Visia's image; `backfill_metadata` re-embeds |
| CLAP (`laion/clap-htsat-unfused`) | Vibia itself, GPU or CPU | Vibia's listening and search | Pinned in Vibia's image; every track is heard again |
| Docling (layout, tables, OCR) | Lexia itself, GPU or CPU | Lexia's page reading | Pinned in Lexia's image |
| Whisper `large-v3-turbo`, Kokoro 82M | Socia itself, GPU (about 1.5 GB, and 0.2 GB for CUDA, loaded at start) or CPU | Socia's voice messages and Luna's voice (`LUNASOCIA_STT_MODEL`, `LUNASOCIA_TTS_VOICE`, `LUNASOCIA_VOICE_DEVICE`) | Listen to a few replies; downloaded on first use |
| InsightFace `buffalo_l` (SCRFD, ArcFace) | Socia itself, GPU (about 0.4 GB, loaded with the vision model for a photo) or CPU | Whose faces are in a photo, Luna's or the owner's, told to her vision model | Socia's `model_evaluations/self_recognition.py`; non-commercial licence |
<!-- luna-models:end -->

Every Luna app but Luna Socia is a React UI plus a FastMCP service on Luna Sentia's
`luna_sentia_network`; Socia, the owner's chat with Luna, is one service with no MCP
server of its own. Each app's data lives in Sentia's PostgreSQL (Lexia's documents and their extracted details in
Sentia's Neo4j graph), people sign in through Sentia's
`auth`, and model calls go through Sentia's model monitor, which times each one, samples
the GPU and keeps Socia's chat model resident, to its Ollama. Socia's pictures come from
Sentia's image service (Qwen-Image 2.1 with diffusers), which takes turns with Ollama on the GPU. Visia's SigLIP 2, Vibia's CLAP
and Lexia's Docling run inside those apps instead, each in a process that exits when idle.
Orange lines are Visia image URLs that other apps use: food images for Vita, room images
for Lumia, and cover art for Vibia. The rose line is lab reports: Vita reads the health reports Lexia stores,
with their results and PDFs, for its Health reports page. Grey dashed lines are planned: links into Fiora (tax
details from Lexia, transaction image and icon URLs from Visia). Luna Unia is the one home
for the other apps, on port 42069: it checks which Luna stacks are running and opens each
one with the shared sign-in. Luna Scientia keeps
chapters of AI conversations: a LangGraph workflow asks the assistant for each part over MCP, and
Sentia's embedding model makes them searchable by meaning. The purple line is the mood and beats of the track Vibia
plays, which Lumia's lights follow. The green line is Socia using the other apps' MCP tools (Scientia's not yet)
and Sentia's, as the owner: it signs in to them with OAuth like any MCP client, so Luna can
play music, dim the lights or find a photo from the chat.

| Component | Technology | Purpose |
| --- | --- | --- |
| UI (`luna-unia-ui`, `:42069`) | React + TypeScript (Vite), served by a Starlette gateway | App cards with live status; each running app's card opens it |
| Sign-in | Luna Sentia's `auth` | The shared `luna_sso` session, plus Unia's own allowlist |

## Data model

Unia has no database tables and no volume, so it has no database diagram. Its one piece of data is the list of Luna
apps in [`ui/config.py`](https://github.com/pranjallk1995/Luna_Unia/blob/main/ui/config.py) (`LUNA_APPS`): each app's
name, what it does, its address, and where its health is checked. Who you are comes from Luna Sentia's sign-in, and
whether each app is running from its health check, every time the page asks; nothing is kept between checks. Each
app's own data is in its wiki's Data model section, and the sign-in's in
[Luna Sentia's](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture).

## How detection works

Unia joins `luna_sentia_network` and asks every stack's services, all at once, whether
they answer (2 seconds at most each):

| Stack | Checks | Card opens |
| --- | --- | --- |
| Visia, Vita, Lumia, Fiora, Lexia, Vibia, Scientia | `http://luna-<app>-ui:8501/_stcore/health` (kept by the React apps as an alias of `/health`), then `http://luna-<app>-mcp:8000/health` | The app's UI |
| Socia | `http://luna-socia-ui:8501/health`; it has no MCP server | The chat, for the owner only |
| Sentia | Adminer (`luna-sentia-adminer:8080`), the graph (`luna-sentia-graph:7474`), sign-on (`luna-sentia-auth:8000/health`), models (`luna-sentia-ollama:11434/api/version`), the model monitor (`luna-sentia-monitor:8000/health`), the image service (`luna-sentia-imagegen:8000/health`), and SonarQube (`luna-sentia-sonarqube:9000/api/system/status`) | Its user settings, with links to Adminer, Neo4j Browser (Graph), the model monitor and SonarQube |

- **Running:** every check answers. The card opens the app.
- **`MCP not responding`** (or another service): the UI answers but a service behind it
  does not. The card still opens the app, which may show errors until that service is up.
- **Not running:** the UI does not answer. The card is dimmed and does not open.

The grid checks again every 15 seconds while the page is open; **Check again** checks
at once. Unia finds stacks by these network aliases, so it needs no Docker socket and
sees nothing else on the host. The list of stacks, their descriptions, and their
localhost ports is `LUNA_APPS` in `ui/config.py`; add a new app there.

## Who sees what

Unia shows each person only the apps they can use. Apps the owner has hidden at Luna Sentia's `/admin` do not appear, within about a minute, and only the owner sees Sentia's services and Luna Socia. Set `LUNAUNIA_ALLOWED_EMAILS` to `*` for everyone with a Luna account, to a comma-separated list, or leave it blank (the default) for Sentia's owner only. Unia keeps no data of its own; see [Users and separate storage](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#users-and-separate-storage).

