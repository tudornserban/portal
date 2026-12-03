# GameSeeds portal (static catalog)

Manifest-driven landing pages for games and apps, deployed to `/var/www/portal` on the Hetzner host.

- **Canonical remote (GitHub):** `https://github.com/tudornserban/portal.git` — PRs via `gh`; workflow config uses remote `github`.
- **Optional mirror:** `https://gitlab.com/gamedev4680743/gameseeds-portal.git` (`origin`; **`GITLAB_USERNAME` / `GITLAB_PAT`** in workspace `.env` when pushing to GitLab).
- **Workspace path:** clone as **`Separate/portal/`** (sibling of `GameSeeds/`, `tools/`, …).
- **Docs (paths, nginx, manifest schema):** [docs/PORTAL_AND_PAGES.md](docs/PORTAL_AND_PAGES.md)
- **Build:** `python3 tools/generate_site.py`
- **Deploy:** `bash tools/deploy-portal-production.sh` (requires SSH key; see docs)
