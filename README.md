# TempestCore Optimizations

Public catalog of optimization packages for the TempestCore Windows application.

## Structure

- `manifest.json` — catalog index downloaded by TempestCore.
- `packages/` — optimization package files (VPK archives and related assets).

## Manifest format

The catalog manifest uses JSON and currently has this top-level structure:

- `schema_version` — manifest schema version.
- `catalog_version` — catalog release version.
- `updated_at` — date of the latest catalog update (YYYY-MM-DD).
- `packages` — array of available optimization packages.

Each package entry will include a stable ID, display name, description, package version, file URL, file size, checksum, supported Dota 2 build range, and installation metadata.

## Safety and compatibility

Packages must be reviewed before publication. TempestCore should verify downloaded file size and SHA-256 checksum before installation, create a backup of files it replaces, and provide a rollback path.

A package must not be advertised as compatible unless its supported Dota 2 build range has been checked.

## License

Package contents may have their own licenses and terms. Check each package's metadata before redistribution.
