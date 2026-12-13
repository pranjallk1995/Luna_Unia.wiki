## Quickstart

On one machine you need no `.env`. Clone Unia and the apps you want beside
[Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia), then start everything:

```sh
git clone https://github.com/pranjallk1995/Luna_Sentia.git
git clone https://github.com/pranjallk1995/Luna_Unia.git
git clone https://github.com/pranjallk1995/Luna_Visia.git        # and any other Luna_<App> you want
./Luna_Sentia/luna.sh start
```

`start` pulls the release images, starts Sentia and waits until it is healthy, then starts
every cloned app, with Unia last. Once each stack is up, it deletes the images its new ones
replaced. Open <http://localhost:42069> and sign in as Sentia's owner with one click: a card
appears for each app that is running. To run your local code instead, use
`./Luna_Sentia/luna.sh start --build`. Before giving Unia a public address, set your own
values as described in [Start](https://github.com/pranjallk1995/Luna_Unia/wiki/Getting-Started#start). Every option of `luna.sh` is in
[Start everything](https://github.com/pranjallk1995/Luna_Sentia/wiki/Getting-Started#start-everything).

<p align="center">
  <a href="https://github.com/pranjallk1995/Luna_Sentia/blob/main/assets/luna-sh-demo.mp4"><img src="https://raw.githubusercontent.com/pranjallk1995/Luna_Sentia/main/assets/luna-sh-demo.webp" alt="A terminal running luna.sh: starting Sentia and every app, showing one app's containers, stopping and starting Lumia alone, listing every app's containers, then watching Lumia while a saved file syncs and restarts its UI" width="900"></a>
</p>

<p align="center"><em>Start everything, check one app, stop and start it alone, list every app, then
develop with <code>--watch</code>. Select it for the sharper video.</em></p>

## Releases

Each release is on the [Releases page](https://github.com/pranjallk1995/Luna_Unia/releases), with what changed and how to
upgrade. The `docker-compose.yaml` on `main` names the images of the latest release, so
`git pull`, then `./Luna_Sentia/luna.sh start`, updates to it. When a release needs a newer
Luna Sentia, its notes say so: upgrade Sentia first. The release of every Luna app is
listed in [Luna Sentia's Releases](https://github.com/pranjallk1995/Luna_Sentia#releases).

## Start

Start [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia) first and wait until
its `auth` service is healthy; Unia needs no database. `../luna.sh start` starts Sentia,
every app, and Unia last.

A fresh clone needs no `.env`: `luna.sh start` runs Unia with localhost defaults, where only Luna Sentia's owner may use it. To change that, create a private `.env` from `.env.example`:

```dotenv
LUNAUNIA_ALLOWED_EMAILS=*
LUNAUNIA_URL_TEMPLATE=
LUNA_SSO_URL=http://localhost:19001
LUNA_SSO_INTERNAL_URL=http://luna-sentia-auth:8000
```

- `LUNAUNIA_URL_TEMPLATE` is where the cards send the browser: `{app}` becomes `visia`,
  `vita`, `lumia`, `fiora`, `lexia`, `vibia`, `scientia`, or `socia`. Leave it blank to open each app at its
  localhost port (18500 to 18508). With a tunnel, set it, for example
  `https://{app}.example.com`, and `LUNA_SSO_URL` to Sentia's public sign-on address. `LUNA<APP>_URL`, such as `LUNAVIBIA_URL` or `LUNASCIENTIA_URL`, sets one
  app's address when it does not follow the pattern.
- Luna Sentia's card opens its user settings, `/admin` at `LUNA_SSO_URL`, and only the
  owner sees it. Beside them are links to Adminer at `LUNASENTIA_URL` (default
  `http://localhost:19000`, which works only on the machine running Luna), to Neo4j Browser for the shared graph
  at `LUNASENTIA_GRAPH_URL` (default `http://localhost:19474`), to the
  model monitor at `LUNASENTIA_MONITOR_URL` (default `http://localhost:19002`), and to SonarQube, every app's
  code quality, at `LUNASENTIA_SONAR_URL` (default `http://localhost:19003`). To open
  them from other devices, route public hostnames to those ports in your tunnel and set
  the addresses to them; the monitor signs in through Sentia, so its address must be
  under `SENTIA_AUTH_COOKIE_DOMAIN`. Each link goes while its service is down.
- Luna Socia's card, also for the owner only, opens the chat.
- Sign-in goes through Luna Sentia's single sign-on, as in every Luna app; see
  [Single sign-on](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#single-sign-on). With
  `SENTIA_AUTH_COOKIE_DOMAIN` set, Unia must be reached under that domain, like every
  app: route a public hostname such as `unia.example.com` to `127.0.0.1:42069` in your
  tunnel.

```sh
docker compose up -d
```

- UI: <http://127.0.0.1:42069>

> **On one machine, no `.env` is needed.** With no allowlist only Sentia's
> owner may sign in. Clone this repository beside `Luna_Sentia` and run `./Luna_Sentia/luna.sh start`.
> Set your own values, as below, before reaching Unia through a tunnel: `luna.sh` refuses a
> public address that still uses a default.

