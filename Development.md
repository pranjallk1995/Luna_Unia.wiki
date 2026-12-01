## Development workflow

```sh
docker compose up -d --build
docker compose exec ui python -m unittest discover -s tests -t .
```

Tests use a fake network (`httpx.MockTransport`), so they need no running stacks. The
UI follows the shared [UI style guide](https://github.com/pranjallk1995/Luna_Unia/blob/main/UI_STYLE_GUIDE.md); it has no navbar, which the
guide lists under "Known deviations".

## Code quality

[Luna Sentia's SonarQube](https://github.com/pranjallk1995/Luna_Sentia/wiki/Operations#sonarqube-code-quality)
analyses this repository as the project `luna-unia`: each night, and through GitHub Actions on every push to `main`
(`.github/workflows/sonar-scan.yml`, which calls Sentia's shared workflow). Each analysis runs the tests under coverage
in the app's own images first, so the dashboard shows test coverage beside bugs, vulnerabilities and code smells. Run
it by hand from the **Actions** tab, or locally with `./Luna_Sentia/luna.sh sonar unia`.

