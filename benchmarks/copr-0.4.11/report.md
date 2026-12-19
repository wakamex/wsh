# Wsh 0.4.11 publication

Wsh 0.4.11, a security release, is published on GitHub, [COPR](https://copr.fedorainfracloud.org/coprs/wakamex/wsh/) for Fedora 44 and 45, and the [Homebrew](https://brew.sh/) tap `wakamex/tap`, all from the same tagged commit. It fixes a heap buffer overflow when the case of text is converted and moves the bundled Zsh to upstream `master` at `83fbf204`. In disposable Fedora 44 and Fedora 45 virtual machines, the signed package upgraded from 0.4.10, converted 20,000 characters that overflowed the old buffer correctly, passed the installed regression tests, installed fresh, logged in on the serial console and was removed, with SELinux enforcing. The formula installed from the live tap and passed `brew test` on a clean macOS runner.

## Results

| Check | Result |
| --- | --- |
| Source and CI | Annotated tag `v0.4.11` resolves to `7238e74d9664e2774ae36cc5a47977a38950cfed`, which was remote main when tagged. [Run 50515091913](https://github.com/wakamex/wsh/actions/runs/50515091913) passed all six jobs and `release-eligible / validate` on its first attempt |
| Validation gate | [Run 50513619911](https://github.com/wakamex/wsh/actions/runs/50513619911) on the `Release v0.4.11` commit `55710bc` reported `validate` as successful although the source RPM job had failed while uploading its logs. `7238e74` makes the gate check each job result separately and fixes the upload; that commit is the one tagged |
| GitHub Release | [Publish run 50516674132](https://github.com/wakamex/wsh/actions/runs/50516674132) passed validation, tag validation, two canonical builds, comparison, attestation and public verification. The [immutable release](https://github.com/wakamex/wsh/releases/tag/v0.4.11) carries the committed notes |
| COPR source | Built in a clean worktree at the tag, where `git describe --exact-match --tags` printed `v0.4.11`. The tagged `tests/source-rpm.py` passed before submission, which followed the Release's creation |
| COPR rebuild | [Build 11562678](https://copr.fedorainfracloud.org/coprs/build/11562678/) passed for `fedora-44-x86_64` and `fedora-45-x86_64` with networking disabled and full `%check`. In each, the reference and native upstream suites passed 79 scripts with zero failures and two skips, and the installed suite passed, including the 26 background index refresh checks |
| Security fix | On both releases, the installed shell uppercased 20,000 copies of U+0265 to U+A78D exactly. The installed 0.4.10 shell ended with a segmentation fault on the same input |
| Signed DNF upgrade | On both releases, `0.4.10-1` upgraded to `0.4.11-1`; package signatures and digests passed `rpmkeys --checksig`, and `packaging/test-hosted-rpm.py` passed layout, `rpm -V`, licenses, bundled declarations, shell registration, version and source identity |
| Installed catalog | On both releases, all 32 installed snapshot files match their SHA-256 names, and all 34 references in the generated `catalog.zsh` resolve |
| Installed regressions | On both releases, the interrupt, `WSH_VERSION`, re-source, 33 history, 3 mail-notice, terminal-doctor, 40 interactive-default, 5 directory-report, type-ahead and symlinked-start tests passed, all from the v0.4.11 tag |
| Fresh install and login | On both releases, fresh DNF installation, authenticated unprivileged `chsh`, serial getty/PAM login and job control passed |
| Removal and recovery | On both releases, removal deleted executables and shell registrations while preserving the account record; the account was restored to Bash and logged in; both VMs were shut down |
| Homebrew tap | `Formula/wsh.rb`, rendered by the tag's `packaging/homebrew/sync-tap.zsh`, is tap commit `0b5e1c3`. [Run 50519230875](https://github.com/wakamex/wsh/actions/runs/50519230875) installed it on a clean macOS runner and passed `brew test` on its first attempt |

## Package identity

| Item | Fedora 44 | Fedora 45 |
| --- | --- | --- |
| Signed RPM SHA-256 | `b4e0965071343a85da4754e412a7b7f8aa788b59ea1b205ad6d5f819e112499d` | `c9dd5e68bdcbc4252dee5906321d05fbf168a562925d35a1346a623027d0a704` |
| Installed Wsh SHA-256 | `c2bcd0bbc59eb291eced057f16c85c2d67de20c912ca28e1deb6febc7d10a867` | `57716ed0aa030b47b1bb6adabfcd9660f6077b40a5f99bad562ba6f867b0b005` |
| Installed manifest SHA-256 | `ec9b43542ac2f31ebc1fd421ee7ebd737ed614919c9889b87e851732726807af` | `ba32d381ef6f7a6d0f6c4e9430a711855136141f8159b8aa6aea39e92db753ba` |

Both packages come from source RPM SHA-256 `814c69d15c7d1e16b65cf3acf907b7944bf01ffa79a7de827223462b22ee6a63`, signed with key `69A9B67B68983B6F064E499E6A3CFDF5066D9E4E`. The release's source archive is SHA-256 `317ea4581721136f7c29f656b73a7562056941a3f4a7fb654a6513feb932124b`.

## Evidence and scope

[Evidence](evidence.tar.gz) retains CI, publish and tap-verification records, the tag check, COPR build logs for both releases, the source RPM build log and hash, the published formula and tap commits, the exact guest scripts and outputs for each VM, the installed manifests and regression outputs, the login transcripts, and the tools that ran them. [Identity](identity.json) records accepted gates and hashes; `SHA256SUMS` covers retained files. No reboot test was run: the release does not change the package scripts or shell registration that a reboot exercises.
