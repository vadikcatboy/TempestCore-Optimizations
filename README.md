# TempestCore Optimizations

Public catalog of Minify-generated optimization bundles for TempestCore.

## Files

- `manifest.json` — catalog index fetched by TempestCore.
- `manifest.schema.json` — JSON Schema for the catalog and package records.
- `packages/` — documentation and small text assets. Publish VPK binaries as GitHub Release assets, not Git blobs.

## Manifest format

The top-level manifest remains schema version 1:

- `schema_version` — currently `1`.
- `catalog_version` — catalog release version.
- `updated_at` — date in YYYY-MM-DD format.
- `packages` — array of package records.

A package record contains:

- `id`, `name`, `description`, `version`.
- `language` — the Dota 2 mounted voice-language folder suffix (for example `russian`).
- `min_build_id`, `max_build_id` — inclusive compatible Dota 2 client-build range. These values are read from `ClientVersion` in `game/dota/steam.inf` (not Steam's separate `appmanifest_570.acf` `buildid`).
- `source` — `minify`.
- `parts` — one or more VPK files that form one Minify archive.

Each part has `file_name`, an HTTPS GitHub Release `url` in the form `https://github.com/vadikcatboy/TempestCore-Optimizations/releases/download/<tag>/<file>`, exact byte `size`, and SHA-256 `sha256`. The current TempestCore implementation limits each part to 2 GiB and the complete bundle to 3 GiB; publishers must enforce the aggregate limit as well as the schema.

## VPK part rules

Minify may emit a single-file VPK with embedded data (`pak66_dir.vpk` and no external volumes) or a split VPK. A split archive is one indivisible set:

- The directory file is named `pak66_dir.vpk`.
- Data volumes are named `pak66_000.vpk`, `pak66_001.vpk`, and so on.
- Every part in a package must use the same pak number.
- A split archive must include the directory file and every volume, with no gaps or duplicate names.
- Part order in the manifest is directory file first, then volumes in ascending numeric order.
- TempestCore must download and verify every part before changing the game folder, then install or roll back the entire set in one transaction.
- Never include `pak64_dir.vpk`: that is reserved for TempestCore itself.

The catalog schema permits Minify's reserved slots `pak65` through `pak67` only. It does not permit the app's own pak64 or ordinary mod slots.

## Safety and compatibility

Packages must be reviewed before publication. TempestCore must reject malformed names, mixed pak numbers, missing or repeated volumes, non-GitHub or non-HTTPS URLs, size mismatches, and SHA-256 mismatches. It must compare `ClientVersion` from `game/dota/steam.inf` with the inclusive range before installation.

Installation targets the mounted language folder detected by Dota's launch options and voice-language settings. Do not infer the target from the Windows UI language. If the mounted folder cannot be determined, installation must stop and explain why.

VPK bundle writes and restore-state changes must use TempestCore's transaction journal. The existing language-folder helper may create a missing `gameinfo.gi` mount scaffold before the VPK transaction. Every existing VPK sibling in the selected reserved pak slot must be backed up as a set, including Minify `.off` and `.moff` variants; rollback must restore the previous set without touching other pak slots. The current TempestCore UI manages one optimization bundle at a time; remove the installed bundle before choosing another.

## Publishing

1. Build the optimization in Minify.
2. Confirm it launches in the matching Dota build and language.
3. Upload every VPK part to one GitHub Release.
4. Calculate SHA-256 and exact byte size for each asset.
5. Add one package record to `manifest.json` with all parts.
6. Validate the manifest against `manifest.schema.json` and review the part-set rules above.

Do not publish an untested package or claim a Build ID range that has not been checked.

## License

Package contents may have their own licenses and terms. Check each package's metadata before redistribution.
