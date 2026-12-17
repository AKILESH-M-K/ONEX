# ONEX runtime notes — Kali Linux

## Platform

- XORCISM TypeScript application: `xorcism_ts/`
- Linux VM and an isolated lab network
- Node.js and npm, plus SQLite and build prerequisites when a native addon must compile
- Optional Python tooling for authorized reference-data imports

Follow [upstream setup](../SETUP.MD) and [requirements](../REQUIREMENTS.MD) for installation and database initialization. Use the version requirements in the checked-out package manifest and lockfile, not an unrelated global installation.

## Database location

Keep the SQLite database directory outside the repository, with restricted file permissions and a separate protected backup location. As an example:

```bash
mkdir -p "$HOME/.local/share/onex/databases"
chmod 700 "$HOME/.local/share/onex/databases"
export DB_DIR="$HOME/.local/share/onex/databases"
export XORCISM_DB_DIR="$DB_DIR"
```

This example defines a location; it does not move existing databases or initialize a new instance. Back up and validate existing databases separately before changing location.

## Native dependency ABI mismatch

`better-sqlite3` is a native Node.js addon. A binary compiled for one Node.js ABI can fail to load after switching to another runtime. An error mentioning different `NODE_MODULE_VERSION` values indicates that mismatch, rather than a damaged database.

With the intended Node version active, reinstall the dependencies from the committed lockfile, then build and launch:

```bash
cd xorcism_ts
node --version
npm ci
npm run build
npm start
```

If the installation must compile a native addon, use the documented compiler, Python and Node headers for that exact runtime. Do not copy `node_modules` between Node major versions or operating systems. If a version upgrade is required, regenerate the dependency lockfile in the same tested environment and commit the manifest and lockfile together. Do not edit a lockfile manually.

## Verification before a runtime change is accepted

- Confirm the actual Node runtime and resolved dependency version.
- Load the SQLite addon successfully and verify server startup.
- Test on a new or isolated test copy of the database.
- Run the build, sign-in smoke test and relevant regression checks.
- Record the resulting dependency changes and sanitized test output.

The repository's upstream dependency versions are unchanged in this documentation change. Local runtime fixes must be collected from the lab working copy, reviewed, tested and committed separately.
