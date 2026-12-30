<!--
Copyright: (c) 2026, Richard Lynch
SPDX-License-Identifier: GPL-3.0-or-later
-->

# richard_lynch.storage

Storage and backup roles: TrueNAS zvols, datasets, periodic snapshot tasks and config backups through the appliance's API, an off-box TrueNAS pool-health exporter, systemd units that order an iSCSI login before its mount, and restic backups to Object-Locked B2 with a restore drill.

## Roles

| Role | Description |
| ---- | ----------- |
| `backup_restore_drill` | Prove a restore: restic check + restore + verify artifacts |
| `iscsi_mount_units` | Own a host's iSCSI login + mount systemd units, ordered to survive a reboot |
| `restic_backup` | restic backup of host state to Object-Locked B2 |
| `truenas_config_backup` | Export the TrueNAS config DB via midclt and fetch it to the controller |
| `truenas_exporter` | Off-box Prometheus exporter for TrueNAS pool health |
| `truenas_snapshot_tasks` | Reconcile TrueNAS SCALE periodic ZFS snapshot tasks via midclt on the appliance |
| `truenas_storage` | Reconcile TrueNAS zvol sizes and datasets via the API |

## Install

Use ansible-core 2.19 or newer. In the estate, select the approved OpenArtifact
Galaxy v3 group as the only server. Use read-only access and keep credentials
out of the project. Run this command once the release is available there.

```sh
ansible-galaxy collection install richard_lynch.storage:1.0.3
```

To pin the collection in `requirements.yml`, use

```yaml
collections:
  - name: richard_lynch.storage
    version: "1.0.3"
```

To use public Ansible Galaxy instead, choose it explicitly as the only server.
Check that the version and all dependencies are available before running the
same command. Publication to Galaxy can lag behind an internal release.
Stop on a checksum mismatch.

### Recover from GitHub Releases

From the GitHub release tagged `v1.0.3`, download `richard_lynch-storage-1.0.3.tar.gz`
and `SHA256SUMS` into an empty directory. Use the collection asset, never a source
archive. Compare the SHA-256 with your independently reviewed release pin.
The checksum file alone only checks the download.

For a complete offline install, put these dependency archives in the same directory.
Obtain the original packages from a trusted snapshot and verify every digest against
`ansible/collections.lock.json` from the reviewed release commit. The lock records
the versions used for testing. Other versions allowed by `galaxy.yml` may also work.
With an empty collection path, run

```sh
sha256sum --check --strict SHA256SUMS &&
ansible-galaxy collection install --offline -p ./collections \
  ./richard_lynch-storage-1.0.3.tar.gz \
  ./community-general-13.5.2.tar.gz \
  ./community-library_inventory_filtering_v1-1.1.5.tar.gz &&
ansible-galaxy collection list -p ./collections
```

Check every installed name and version before using `./collections`.

## Development

```sh
make check                          # every check CI runs, in the devcontainer
make ansible-sanity ansible-test    # ansible-test on its own
make ansible-build                  # the tarball a release publishes: tracked files only, into ansible/dist
```

CI, the disclosure gate and releases are the Ansible stack of
[template-core](https://github.com/Richard-Lynch/template-core)
([docs/template/ansible.md](docs/template/ansible.md)). A release is a merged pull
request that bumps `version` in `galaxy.yml` and adds the matching
`CHANGELOG.md` section.

On a trusted checkout, `make check` uses OpenArtifact by default. The host
verifies original dependency archives against `ansible/collections.lock.json`
before the devcontainer installs them offline. Set `OPENARTIFACT_READ_VAULT` and
`OPENARTIFACT_READ_ITEM` to the approved 1Password vault and item title. Never supply registry credentials to a pull request.
A separate workflow on the default branch refreshes verified archives after
each push to that branch, monthly and on request. Same-repository pull requests
use the artifact matching the exact lock and recheck every archive offline.
If you change a pinned version, ask a maintainer to refresh the artifact for
that pull request with `make ansible-refresh PR=<number>` and rerun the check.

To recover from a registry outage, put only the dependency archives listed
above in `logs/registry-github/` and run `ANSIBLE_LOCK_SOURCE=github make check`.
This verifies local files and makes no GitHub download. To verify the same
locked versions and digests from public Galaxy instead, run `ANSIBLE_LOCK_SOURCE=galaxy make check`.
Neither path is selected automatically. Return to the default with `make check`
after unsetting `ANSIBLE_LOCK_SOURCE`.

## Licence

GPL-3.0-or-later. See [LICENSE](LICENSE).
