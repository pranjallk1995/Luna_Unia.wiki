## Start

Start [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia) first and wait until
its `auth` service is healthy; Unia needs no database. `../luna.sh start` starts Sentia,
every app, and Unia last.

Create a private `.env` from `.env.example`:

```dotenv
LUNAUNIA_ALLOWED_EMAILS=*
LUNAUNIA_URL_TEMPLATE=https://{app}.example.com
LUNA_SSO_URL=https://auth.example.com
LUNA_SSO_INTERNAL_URL=http://luna-sentia-auth:8000
```

- `LUNAUNIA_URL_TEMPLATE` is where the cards send the browser: `{app}` becomes `visia`,
  `vita`, `lumia`, `fiora`, `lexia`, or `vibia`. Leave it blank to open each app at its
  localhost port (18501 to 18506). `LUNA<APP>_URL`, such as `LUNAVIBIA_URL`, sets one
  app's address when it does not follow the pattern.
- Luna Sentia's card opens its user settings, `/admin` at `LUNA_SSO_URL`, and only the
  owner sees it. Its second link opens Adminer at `LUNASENTIA_URL` (default
  `http://localhost:19080`, which works only on the machine running Luna). To open it
  from other devices, route a public hostname to `127.0.0.1:19080` in your tunnel and
  set `LUNASENTIA_URL` to it. The link goes while Adminer is down.
- Sign-in goes through Luna Sentia's single sign-on, as in every Luna app; see
  [Single sign-on](https://github.com/pranjallk1995/Luna_Sentia#single-sign-on). With
  `SENTIA_AUTH_COOKIE_DOMAIN` set, Unia must be reached under that domain, like every
  app: route a public hostname such as `unia.example.com` to `127.0.0.1:42069` in your
  tunnel.

```sh
docker compose up -d
```

- UI: <http://127.0.0.1:42069>
