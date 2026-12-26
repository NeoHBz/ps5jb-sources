# PS5 Payload Sources

A personal index of PS5 homebrew payloads and their source repositories, modeled on
[itsPLK/ps5-payloads-mirror](https://github.com/itsPLK/ps5-payloads-mirror).

This repository only holds the list. Payload files are not stored here: every download link
points to a release in the payload's own repository.

## Payloads

| Payload | Version | Description | Source | Download |
| --- | --- | --- | --- | --- |
| **klogsrv** | `v0.9-fw14.40` | Streams the kernel log on port 3232, rebuilt for FW 14.40 | [Source](https://github.com/NeoHBz/klogsrv/tree/ps5-fw-14.40) | [Download](https://github.com/NeoHBz/klogsrv/releases/download/v0.9-fw14.40/klogsrv-ps5.elf) |
| **Alembic** | `v0.8.5-fw14.40` | Converts packages and game dumps between image formats, rebuilt for FW 14.40 (conversions and dumping untested) | [Source](https://github.com/NeoHBz/Alembic/tree/ps5-fw-14.40) | [Download](https://github.com/NeoHBz/Alembic/releases/download/v0.8.5-fw14.40/alembic-v0.8.5-fw14.40.elf) |
| **elnino-autoloader** | none yet | Offline ElNino WebKit autoloader installer, FW 14.00-14.42 | [Source](https://github.com/NeoHBz/elnino-autoloader/tree/main) | Source only |

These are forks. Credit goes to the original projects:
[ps5-payload-dev/klogsrv](https://github.com/ps5-payload-dev/klogsrv),
[fthdgn-gh/Alembic](https://github.com/fthdgn-gh/Alembic) and
[eymenhuda/elnino-autoloader](https://github.com/eymenhuda/elnino-autoloader).

## Use it

In [PS5 Payload Manager](https://github.com/itsPLK/ps5-payload-manager), open
**Settings > Manage Sources > Add Source** and paste:

```
https://neohbz.github.io/ps5jb-sources/payloads_v2.json
```

Entries without a download, such as elnino-autoloader, are skipped by Payload Manager until they
have a release.

## Add an entry

1. Publish the payload as a release asset in its own repository.
2. Get the file name, link and SHA-256 of the asset:

   ```sh
   gh api repos/OWNER/REPO/releases/tags/TAG \
     --jq '.published_at, (.assets[] | .name, .browser_download_url, .digest)'
   ```

3. Add an object to `payloads` in `payloads_v2.json`:

   | Field | Value |
   | --- | --- |
   | `id` | Unique, lowercase `a-z0-9._-`. Never change it once published |
   | `name` | Display name |
   | `filename` | File name used when saved, including `.elf` or `.bin` |
   | `url` | Direct download link |
   | `source` | Releases page or repository |
   | `source_direct` | Asset link in the source repository (same as `url` here, since nothing is mirrored) |
   | `description` | One line |
   | `last_update` | Release date, `YYYY-MM-DD` |
   | `version` | Release tag |
   | `category` | `System & Jailbreak`, `Loaders`, `Games`, `Files & Saves`, `Networking & Servers`, `Monitoring & Debugging` or `Utilities & Tools` |
   | `checksum` | SHA-256 as 64 hex characters, without the `sha256:` prefix |

   For a project with no release, leave out `filename`, `url`, `source_direct`, `version` and `checksum`.

4. Check the file with `jq empty payloads_v2.json`, update the table above, and push to `main`.
   GitHub Pages publishes the change.

Do not commit payload binaries to this repository.

The full format is described in Payload Manager's
[custom repository guide](https://github.com/itsPLK/ps5-payload-manager/blob/main/CUSTOM_REPOSITORIES.md).

## License

The index and documentation are under the [MIT License](LICENSE). Each payload keeps the license of
its own project.
