# Wsh 0.4.10 publication

Wsh 0.4.10 is released on GitHub, [COPR](https://copr.fedorainfracloud.org/coprs/wakamex/wsh/) for Fedora 44 and 45, and the [Homebrew](https://brew.sh/) tap `wakamex/tap`, all from the same tagged commit. The GitHub Release passed both canonical builds and attestation. COPR built the tagged source RPM for both Fedora releases with networking disabled. In disposable Fedora 44 and Fedora 45 virtual machines, each built by `packaging/qualification-vm.zsh`, the signed package upgraded from 0.4.9, passed the installed regression tests, installed fresh, logged in on the serial console and was removed, with SELinux enforcing. It is the first upgrade test on Fedora 45. The formula installed from the live tap and passed `brew test` on a clean macOS runner on its first attempt, without running Zsh's own test suite during the install.

## Results

| Check | Result |
| --- | --- |
| Source and CI | Annotated tag `v0.4.10` resolves to `4cb188684942387b77cce70fbb046e0c3e612e69`, which was remote main when tagged. [Run 49155097624](https://github.com/wakamex/wsh/actions/runs/49155097624) passed `release-eligible / validate` on its first attempt, including the macOS, Ubuntu and Homebrew formula jobs |
| GitHub Release | [Publish run 49156625532](https://github.com/wakamex/wsh/actions/runs/49156625532) passed validation, tag validation, two canonical builds, comparison, attestation and public verification; only failure-log steps were skipped. The [immutable release](https://github.com/wakamex/wsh/releases/tag/v0.4.10) carries the committed notes |
| COPR source | Built in a clean worktree at the tag, where `git describe --exact-match --tags` printed `v0.4.10`. The tagged `tests/source-rpm.py` passed before submission, which followed the Release's creation |
| COPR rebuild | [Build 11484231](https://copr.fedorainfracloud.org/coprs/build/11484231/) passed for `fedora-44-x86_64` and `fedora-45-x86_64` with networking disabled and full `%check`. In each, the reference and native upstream suites passed 75 scripts with zero failures and two skips, and the installed suite passed, including the 26 background index refresh checks |
| Signed DNF upgrade, Fedora 44 and 45 | `0.4.9-1` upgraded to `0.4.10-1` on each release; package signatures and digests passed `rpmkeys --checksig`, and `packaging/test-hosted-rpm.py` passed layout, `rpm -V`, licenses, bundled declarations, shell registration, version and source identity |
| Installed catalog | On both releases, all 32 installed snapshot files match their SHA-256 names, and every one of the 34 references in the generated `catalog.zsh` resolves to one |
| Installed regressions | On both releases, as root, the interrupt and `WSH_VERSION` tests passed; as an unprivileged user, the re-source test, 33 history checks, 3 mail-notice checks, the four terminal-doctor cases, 40 interactive-default checks, 5 directory-report checks, the type-ahead test and the symlinked-start test passed, all from the v0.4.10 tag |
| Fresh install and login | On both releases, fresh DNF installation, authenticated unprivileged `chsh`, serial getty/PAM login and job control passed |
| Removal and recovery | On both releases, removal deleted executables and shell registrations while preserving the account record; the account was restored to Bash and logged in; both VMs were shut down |
| Homebrew tap | `Formula/wsh.rb`, rendered by the tag's `packaging/homebrew/sync-tap.zsh` with the source archive's digest from the Release's `SHA256SUMS`, is tap commit `e527d52`. [Run 49159532331](https://github.com/wakamex/wsh/actions/runs/49159532331) installed it with `brew install wakamex/tap/wsh` on a clean macOS runner and passed `brew test` |

## Package identity

| Item | Fedora 44 | Fedora 45 |
| --- | --- | --- |
| Signed RPM SHA-256 | `7571536fb62e8b5afd5dc1d555ef3ca1fbabfe93a66ad69328aa0faa152d4022` | `f70e1bccddff26a2d8f410f56bef6a444e7810a1735758277e395b65cb0a821e` |
| Installed Wsh SHA-256 | `61add23007e3ec93d1f708708406c7261b51d5b06f4ec787dae914ae9ea90ded` | `8428639a2b4f3245c13dfee0082047d9c682fa8ea9a9ce7aa5d52cd8c9f89af7` |
| Installed manifest SHA-256 | `ad6acc9343da479015d0d05d866895513c0c843d6d47ada4e2017915174a36fe` | `513cb25e761367bc16782552f914c247ffa7c241a6814433111e9d527fc08f4a` |

Both packages come from source RPM SHA-256 `208342f545318ea8ca436fcf4a2036704294ef435bea8a598fb52d9f13a1317a`, signed with key `69A9B67B68983B6F064E499E6A3CFDF5066D9E4E`. The release's source archive is SHA-256 `60a5c77c67637aa178eb2cf12a9c3961afb877a564109c08ed4711b0b3c8f3de`.

## Evidence and scope

[Evidence](evidence.tar.gz) retains CI, publish and tap-verification records, the tag check, COPR build logs for both releases, the source RPM build log and hash, the published formula and tap commits, the exact guest scripts and outputs for each VM, the installed manifests and regression outputs, the login transcripts, and the tools that ran them. [Identity](identity.json) records accepted gates and hashes; `SHA256SUMS` covers retained files. No reboot test was run: the release does not change the package scripts or shell registration that a reboot exercises.
