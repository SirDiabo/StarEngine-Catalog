# StarEngine Module Catalog

The list of official external modules shown in StarEngine under Modules > Import Module > Import from Catalog.
StarEngine downloads `catalog.txt` from the `main` branch of this repository, keeps a copy in `~/.starengine/catalog_cache.txt`,
and refreshes it at most once every 24 hours (or when you press Refresh in the catalog list).

## Format

`catalog.txt` is plain text. Entries are blocks of `key=value` lines separated by an empty line. Lines starting with `#` are comments.
The first line should be `format=1`. Editors that only understand an older format refuse to read a newer one.

| Key | Required | Meaning |
| --- | --- | --- |
| `name` | yes | The module's name. Must match `name` in the module's `.starmodule` (letters, digits, `_`; starts with a letter). |
| `repository` | yes | `owner/repo` on GitHub. |
| `version` | yes | The latest release, e.g. `1.2.0` or `1.3.0-beta.1`. Must equal `version` in the module's `.starmodule` at the release tag. |
| `tag` | no | Git tag to install. Defaults to `v` + `version`. |
| `minEngine` | no | Lowest StarEngine version that can run this release, e.g. `0.12`. |
| `category` | no | Short group name. Defaults to `Other`. |
| `description` | no | One line, up to 300 characters. |
| `thumb` | no | File name of the module's thumbnail inside this repository's `thumbs/` folder (`.png` or `.jpg`). |
| `engineModule` | no | `true` offers to install the module into the engine instead of one project. |

Entries with an invalid field are skipped. The catalog may hold up to 500 entries and 512 KB.

## Thumbnails

Put a PNG or JPG in `thumbs/` and name it in the entry (`thumb=yourthumbnailname.png`). StarEngine downloads the files after
the catalog loads and keeps them in `~/.starengine/catalog_thumbs`; Refresh downloads them again. Files must be at most 512 KB
and 512x512 pixels, 128x128 or 256x256 is enough. A module's own `thumb.png` or `thumb.jpg` in its repository root is shown
once the module is installed.

## Publishing a release

1. Set `version` in the module's `.starmodule` and commit.
2. Create and push the tag, e.g. `git tag v1.2.0 && git push origin v1.2.0`.
3. Change `version` (and `tag`, if it is not `v<version>`) in this catalog.

StarEngine compares the installed module's `.starmodule` version with the catalog version and offers an update when the
catalog version is newer. A pre-release (`1.3.0-beta.1`) is only offered as an update to modules that already run a pre-release.
Before replacing a module, StarEngine downloads the tag into `Saved/ModuleStaging` and checks that the manifest's name and
version match the catalog entry. A mismatch cancels the update.

Updating replaces the module's whole folder, so local edits inside an installed module are lost.