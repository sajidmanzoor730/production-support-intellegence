# Import and verification checklist

Original: https://github.com/sajuu730/production-support-intelligence

Imported main commit: `bbc1d2589df9611b6be59a72d489a45ed4c51f53`

Imported tree: `459751e593c6c93329f69cf93d72b2562eab5ec6`

The main commit and tree matched the source before migration-specific changes. This preserves the reachable main history and all tracked files. Repository settings and prior Actions logs do not migrate.

## Run checks

- Java 21: `mvn --batch-mode --no-transfer-progress verify` (H2 test profile).
- `docker compose up --build -d`; verify database readiness, health, authentication and synthetic incident workflow using the demo guide.

Check this repository's Actions page for actual outcomes. Do not treat a copied badge or original run as verification of the imported repository. The local demo does not establish production readiness. A complete history secret audit is not claimed.

## Cleanup

Use `docker compose down` after the demo. Add `-v` only if disposable local data may be deleted.
