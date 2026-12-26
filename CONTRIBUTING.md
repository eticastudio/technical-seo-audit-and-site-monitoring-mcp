# Contributing to Sitewalk

Thank you for helping. Small, focused changes are the easiest to review and merge.

## Report a problem

[Open an issue](https://github.com/eticastudio/technical-seo-audit-and-site-monitoring-mcp/issues/new/choose) with what you asked for, what came back, and the logs from `docker compose logs`. Remove private site names and keys first.

## Run it from source

```bash
git clone https://github.com/eticastudio/technical-seo-audit-and-site-monitoring-mcp.git
cd technical-seo-audit-and-site-monitoring-mcp
./setup.sh
```

After you change code, rebuild with `docker compose up -d --build`.

## Run the tests

```bash
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt pytest
python -m pytest -q tests
```

PDF tests need Pango and Cairo on your machine. See [Troubleshooting](docs/TROUBLESHOOTING.md) for the install line.

## Send a pull request

1. Make a branch from `main`.
2. Change one thing, and add a test that fails without your change.
3. Run the tests.
4. Say in the pull request what was wrong and how you checked the fix.

A good new check names the problem, lists the pages it affects, and does not fire on a healthy site. Every code change merged to `main` is tested and released automatically.

By contributing you agree that your work is shared under the [MIT licence](LICENSE).
