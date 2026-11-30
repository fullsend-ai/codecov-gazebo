# Upstream divergence tracking

This file tracks modifications to files originating from
[codecov/gazebo](https://github.com/codecov/gazebo) that must be maintained
during upstream syncs.

Additions that upstream has no use for — the UBI based `Containerfile`,
`.tekton/` and `deploy/` — live only on the `internal` branch of the GitLab
mirror, never on `main`, so they never take part in an upstream merge.

## frontend: inject the GitHub App slug at container start

**Files:**
- `docker/start-nginx.sh`

**Reason:** The UI builds its GitHub App links from
`window.configEnv.GH_APP`, defaulting to `codecov` (`src/config.js`). A
self-hosted deployment installs an app under its own slug, so the nginx
entrypoint rewrites `index.html` with the configured slug when
`CODECOV_GH_APP` is set. The variable is optional: when it is unset the file is
left untouched and the upstream default applies.

**Upstream status:** Pending
**Upstream PR:** none yet
**Owner:** @psturc

**Rebase notes:** This is the only block in `start-nginx.sh` that edits
`index.html`. The API and WEB host replacements above it run unconditionally,
the GHE/GLE/BBS ones run when their host variables are set, and all of them
rewrite the JS bundles under `assets/`. Watch for upstream changes to
`start-nginx.sh`, to how `index.html` is templated, or to `configEnv` handling
in `src/config.js`.

**Deployment note:** the backend reads the same slug from `github.app_slug`
(overridable with `GITHUB__APP_SLUG`). Both values must be set from one source
so the UI and the API agree on the installed app.
