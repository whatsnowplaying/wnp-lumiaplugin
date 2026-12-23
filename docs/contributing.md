# Contributing

## Architecture

The plugin connects to What's Now Playing via the `/wsstream` WebSocket endpoint
(available since WNP 3.0.0). WNP pushes full metadata JSON on connect and on every
track change, and sends `{"last": true}` on shutdown.

### Connection lifecycle

* `onload()` — discover WNP via mDNS (or use manual host/port), version handshake, connect
* `onunload()` — disconnect cleanly, cancel any pending reconnect timer
* `onupdate()` — log only
* `onsettingsupdate()` — disconnect and reconnect if host or port changed

Reconnection uses exponential backoff starting at `RECONNECT_BASE_MS`, doubling up to
`RECONNECT_MAX_MS`, then retries indefinitely at that interval. The retry counter resets
on a successful WebSocket `onopen`.

### Adding a variable

Variables must be declared in three places:

1. The `VARS` array in `main.js`
2. The `_extractVars()` return object in `main.js`
3. `manifest.json` — both `config.variables` and `config.alerts[0].acceptedVariables`

Variable names match WNP metadb field names exactly. See the
[WNP template variable reference](https://whatsnowplaying.github.io/whats-now-playing/latest/reference/templatevariables/)
for the full field list.

## Local validation and build

These require Node.js. The build tools are pinned in `ci/package.json`; the audit script comes from the
[Lumia Plugin SDK](https://github.com/lumiastream/Plugin-SDK), which CI checks out at the commit pinned in
the workflows.

```bash
npm ci --prefix ci
git clone https://github.com/lumiastream/Plugin-SDK lumia-plugin-sdk
# then check out the commit CI pins (the Plugin-SDK `ref:` in .github/workflows/ci.yml)
git -C lumia-plugin-sdk checkout REF_FROM_CI_YML

# validate manifest and hook coverage
ci/node_modules/.bin/lumia-plugin validate .
node lumia-plugin-sdk/scripts/plugin-audit.js .

# build the .lumiaplugin archive from the shipped files only, as release.yml does
mkdir -p /tmp/plugin-stage
cp main.js manifest.json package.json /tmp/plugin-stage/
ci/node_modules/.bin/lumia-plugin build --dir /tmp/plugin-stage
```

CI runs validate and audit on every push and pull request, and runs build on release tags.

## Release process

Push a tag in the form `vX.Y.Z`. The release workflow validates, audits, stamps the version
into `manifest.json`, builds the `.lumiaplugin` archive, and attaches it to the GitHub release.
