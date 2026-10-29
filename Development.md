## Development workflow

```sh
docker compose up -d --build
docker compose exec ui python -m unittest discover -s tests -t .
```

Tests use a fake network (`httpx.MockTransport`), so they need no running stacks. The
UI follows the shared [UI style guide](https://github.com/pranjallk1995/Luna_Unia/blob/main/UI_STYLE_GUIDE.md); it has no navbar, which the
guide lists under "Known deviations".
