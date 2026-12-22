# trackeros-index

the hashes and links of every file a trackerOS handheld downloads or checks. the recovery reads these
files over wi-fi; [trackeros](https://github.com/jjjhhhppp/trackeros)'s workflows add rows when they
publish.

one tab-separated file per kind, each with a header row. a row is never changed or removed once
added; the newest file of a kind is its last row. columns are only ever added at the end, so a
reader finds them by name. a file the recovery does not know is ignored.

each file's own contents are checked against the manifest inside it; the sha256 here is of the
whole file.

## os.tsv

trackerOS images (`TrackerRGDS_OS_<version>.img`), recovery cards and base updates.

| column | |
|---|---|
| device | `rgds` for the anbernic rg ds |
| name | the file's name |
| version | `1.0.0` for a release, `20261216` or `20261216.1` for a development build |
| channel | `release` or `dev` |
| sha256 | of the whole file |
| size | in bytes |
| url | where to download it, https |

## ptf.tsv

tracker ce built for trackerOS (`TrackerRGDS_CE_<version>.ptf`).

| column | |
|---|---|
| device | `rgds` |
| name | the file's name |
| version | tracker ce's own (`1.1.0`, `1.1.0b` for a beta) or a date for a development build |
| channel | `release` or `dev` |
| interface | the trackerOS interface it needs |
| sha256 | of the whole file |
| size | in bytes |
| url | where to download it, https |

## stock.tsv

anbernic's stock images, for flash stock os. the sources are tried in this order; an empty one is
skipped.

| column | |
|---|---|
| device | `rgds` |
| version | anbernic's (`V1.18`) |
| sha256 | of update.img |
| size | in bytes |
| drive_id | anbernic's google drive file id |
| wetransfer_transfer, wetransfer_hash, wetransfer_path | anbernic's wetransfer link: transfer id, security hash, the file in it |
| archive_item, archive_file, archive_md5 | an internet archive copy: the item, the 7z holding update.img, its md5 |

## about

a personal hobby project. it's shared as-is, with no warranty and no support. use it at your own risk:
i'm not responsible for any damage it causes, to a device, its data or anything else. i'm not looking for
contributions.

## licence

the index is dedicated to the public domain under CC0 1.0, see [LICENSE](LICENSE).
