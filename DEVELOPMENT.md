# wsh development process

`wsh` changes enter through reproducible correctness tests and benchmarks. Development starts with the smallest local runnable bundle, fixes acceptance gates before implementation, changes one causal factor at a time, and retains enough evidence to reproduce every accepted performance or correctness claim.

The selected architecture and its comparative evidence are recorded in [DESIGN.md](DESIGN.md). Remaining feature experiments and their admission triggers are in [FEATURES.md](FEATURES.md). Architecture changes can be justified by measured reductions in responsibilities, dependencies or compatibility glue alongside passing behavior and resource gates.

## Native installation and distribution

The product is a native Zsh executable, thin Zsh integration and one C helper per shell session. System packages own installation and updates. Login does not read a per-user activation record. Prompt rendering and shell lifecycle remain local to each shell. Native autosuggestions use the qualified C controller and a generated Zsh adapter. Wsh-owned main syntax highlighting uses the native C parser and a generated configuration/predicate adapter; the pinned redraw lifecycle and optional highlighters remain in Zsh. Recognized upstream external core/main pairs hand main parsing to the same native adapter, retaining their lifecycle, styles and optional highlighters. Modified or unknown main implementations retain ownership.

## Every intervention starts with a fixed gate

Before changing an accepted path, record:

1. The exact current implementation and bundle identity.
2. A runnable baseline reproducer.
3. The observed correctness failure or measured cost.
4. The cheapest change in the current owner that could solve it.
5. The metric and threshold that distinguish a passing result from a failed one.
6. The attempt or time limit for the hypothesis.

Implement the smallest counterfactual first. A Wsh intervention is justified when it produces a measured correctness or performance improvement for a concrete consumer and remains proportionate to that result. A second consumer strengthens the case for a general abstraction but is not required for a focused product feature. After two failed interventions at one gate, audit the premise and require a new hypothesis before editing again.

## Correctness gates precede performance comparisons

A faster path is not accepted when it changes advertised semantics, leaves stale state, weakens cleanup, adds unbounded work, bypasses optional-lock suppression, expands executable authority, or makes rollback depend on a working active bundle. Correctness tests cover the normal fixtures plus malformed messages, cancellation, process exit, signals, hostile provider values, prompt and terminal controls, bundle tampering, interrupted activation, and an unstartable active bundle where applicable.

External contracts are tested against their authoritative parser, schema, or no-side-effect implementation. Self-authored fakes can supplement those checks only when they reject inputs that the real implementation would reject.

## Performance thresholds are recorded before implementation

The first runnable bundle must turn the existing benchmark evidence into explicit pass thresholds before optimization begins. The benchmark specification records the raw Zsh control, first-editable latency, settled-state latency, external process count, optional-lock behavior, repaint count, state correctness, theme validation and render cost, disabled tracing overhead, enabled tracing overhead, and retained memory where relevant.

The profiling acceptance benchmark observes native OSC 133 `B` after ZLE line-init hooks, rather than matching visible prompt text. `tests/profile-readiness.zsh` inserts a 200 ms line-init delay and requires that delay in every normal and profiled readiness measurement. The profile report separately names its own ZLE callback milestone and runtime `precmd` hook span.

Thresholds use a stated statistic and retained-sample rule rather than the most favorable observation. Cold and warm work are separated when they exercise different mechanisms. A threshold can change only through a documented benchmark-design correction or a new product requirement, not because an implementation missed it.

## Results identify exact builds and workloads

Every recorded run carries the wsh source revision, bundle manifest digest, Zsh source revision, patch set, target, build configuration, toolchain identity, Zsh binary digest, enabled components, fixture identity, workload, trace mode, benchmark command, host identity, and raw result location. Before-and-after comparisons use the same workload and instrumentation mode, while instrumentation overhead is measured separately.

Reports lead with the motivation, short result, and how it was tested. Detailed methods, thresholds, raw samples, exclusions, and limitations follow. Raw evidence remains available so another run can reproduce the summary rather than relying on copied numbers.

## Accepted changes preserve evidence

An accepted intervention retains its reproducer, fixtures, commands, raw measurements, generated summary, and regression test. Generated reports identify their inputs and should be reproducible from retained data. If later evidence invalidates a result or architecture premise, update or replace the old conclusion rather than accumulating mutually inconsistent plans.

Before pushing, run `./tests/verify-current.zsh` on the final tree, alongside relevant correctness tests and `git diff --check`. CI uses this entrypoint for current source contracts, including build identities, plugin inputs and publication command parsing. It requires Python 3 with PyYAML, a C compiler, Git and Zsh. The native floor and source-RPM jobs separately run the complete installed correctness suite.

Preserve historical measurements and their verifiers in Git at immutable revisions. Link claims to those revisions, and use `python3 benchmarks/verify-historical.py` to reconstruct the historical suite when reviewing its evidence. Current checks must validate current code without requiring obsolete source snapshots or experiments in the working tree.

Every vendored component addition or update also updates [`VENDORED-COMPONENTS.md`](VENDORED-COMPONENTS.md). The review records whether source bytes changed, build-only transformations, selected upstream configuration, Wsh-owned lifecycle and compatibility behavior, upstream-suite results, and the reproducer that still requires each divergence.

## Reproducible native builds

Run `./build/build-native-installation.zsh` for the host loop, then `python3 build/native_manifest.py verify INSTALLATION` and `python3 native/check-installation.py INSTALLATION OUTPUT`. Set `WSH_REFERENCE_ZSH` and `WSH_TEST_ZSH` to the pinned reference Zsh with Wsh terminal patches, and optionally `WSH_TEST_OMZ` to a real Oh My Zsh checkout. The version comes from `VERSION`. After changing native source inputs, refresh the explicit lock with `python3 build/update-native-lock.py`; `--check` verifies it without writing.

`./build/build-glibc-2.28-development-bundle.zsh` builds and tests the native installation and RPM on Rocky Linux 8.10. `build/prepare-native-builder.py` extends the immutable builder image using exact, signed RPM downloads, verifies their SHA-256 digests, installs offline and compares the complete installed package inventory. Its committed input digest identifies the SDK independently of container creation timestamps. There is no Rust compiler, Cargo cache or rustup mount. Python, a C compiler, Jansson and zlib development headers are build requirements.

The canonical script runs upstream Zsh tests, native integration contracts, inventory tampering, profile and recovery checks before RPM assembly. Local output remains an unsigned development artifact. `./build/test-reproducible-development-bundles.zsh NEW_OUTPUT [REVISION]` builds two fresh worktrees with separate build directories and compares native manifests and RPM bytes. It requires a clean source tree and preserves failed workers.

The [benchmark archive](benchmarks/README.md) identifies the historical tree and its optional verification command. New accepted measurements retain their original inputs in Git; current regression tests remain in the active tree.

## Source RPM builds

`python3 packaging/build-source-rpm.py NEW_OUTPUT` creates a self-contained SRPM using `packaging/wsh.spec`. The unpacked sources carry explicit source identity instead of Git metadata. Rebuilds use the target distribution's normal flags and RPM processing, with verified cached upstream bytes and networking disabled. Both the canonical build and source RPM call `build/check-native-installation.zsh` for installed correctness. See [source RPM instructions](packaging/SOURCE-RPM.md) for generation, rebuilds and the distinction from canonical GitHub artifacts.

## CI and release authorization

Validation runs the native floor suite, the offline Fedora source-RPM rebuild and current source contracts. Its final `validate` job requires all three to pass. Main-push `release-eligibility.yml` produces `release-eligible / validate`. The annotated version tag must match `VERSION`, point to the eligible exact main commit and include nonempty committed release notes. Never push a release tag without explicit user authorization.

Publication reruns validation and exact-commit eligibility, builds independently on two GitHub workers, compares the RPM and native manifest, retains both build records, attests the asset set and publishes the immutable Release using the committed notes. Reruns validate existing immutable assets instead of replacing them. Downstream verification downloads the public RPM and exercises installation and login in a disposable Fedora container. Package transaction and account-shell removal qualification also runs in a disposable Fedora VM before accepting distribution changes.

Two GitHub workers share a trust domain. Byte agreement establishes repeatability; independently administered builders are needed for an independent trust claim. No release is created by local builds or workflow edits.

## Prompt ownership checks

`tests/prompt-ownership.zsh BUNDLE` tests shared native configuration, login startup, both prompt owners, profiling, and nested regular Zsh. It also runs `native/test-git-prompt-ownership.py` against the real OMZ collector to check redundant hook removal, preserved customization and failed-theme fallback. Pass a real Oh My Zsh checkout as a second argument to repeat the cases against its loader and verify doctor advice before and after the conditional. `tests/foreground-startup.zsh` also accepts `WSH_THEME=` to exercise foreground return with the preserved renderer.

Select `WSH_THEME=minimal` explicitly when measuring the built-in minimal prompt. Historical experiments bind their original source bytes and configuration in the archived tree.

`tests/directory-jump.zsh BUNDLE [OMZ_DIRECTORY]` tests the pinned directory-jump implementation, exact-copy native takeover, preserved customization/removal state, optional real OMZ coexistence, and actual ZLE completion. `tests/named-themes.zsh BUNDLE` verifies every bundled name through the launcher and runtime. The retained runtime comparisons cover ports, segment transitions, escaping and rejected definitions.

## Native development installation

`./build/build-native-installation.zsh` builds the selected native entrypoint from `build/zsh-sources/zsh-master-native.json` through the existing verified upstream builder and development payload assembler. After an intentional C or source-patch change, refresh that explicit input lock with `python3 build/update-native-lock.py`; `--check` verifies it without writing. Use a fresh `WSH_ZSH_OUTPUT_ROOT` when compiler flags or compiled identity change. Run the printed installation's `bin/wsh` directly. All such artifacts are unsigned development builds.

Building on other hosts uses the same scripts with the host's own compilers and libraries; the `ubuntu-host` and `macos-host` jobs in `.github/workflows/validation.yml` run the full installed suite this way and list the exact packages. On Ubuntu, install `autoconf gcc make patch jq curl git python3 zsh libncurses-dev libcap-dev libpcre2-dev libjansson-dev zlib1g-dev`. On macOS, install `autoconf coreutils gnu-sed gnu-tar jq jansson pcre2` from [Homebrew](https://brew.sh/), put the `libexec/gnubin` directories of `coreutils`, `gnu-sed` and `gnu-tar` first on `PATH`, and set `CPPFLAGS=-I$(brew --prefix)/include` and `LDFLAGS=-L$(brew --prefix)/lib`. `WSH_TEST_RPM=0 ./build/test-native-installation.zsh` then builds the reference Zsh and Wsh and runs the installed suite without the RPM steps. Zsh's POSIX capability support is Linux-only, and `native/portable.h` holds the runtime's few Linux-specific calls with their portable fallbacks.

Tests that drive a shell through a pseudo-terminal must keep reading its output while they wait: macOS buffers little terminal output, and a shell that cannot write its redraw stops processing input. They must also compare paths with symlinks resolved, since `/var` is a symlink on macOS, and read process state from `/proc` only when it exists, falling back to `ps`.

Native startup uses Zsh-owned user-file loading plus `integration/native-before.zsh` and `integration/native-after.zsh`. `native/test-recovery.py` and `native/check-installation.py` cover configuration, recovery and component contracts. The [installation guide](NATIVE-INSTALLATION.md) documents system paths, native arguments and package-managed updates.

`tests/typeahead.py OUTPUT SHELL...` types several command lines at once into each shell, at the prompt and while a command runs, and requires every line to run; the installed suite runs it against Wsh. `tests/history-persistence.py BINARY OUTPUT` checks persistent history in real PTY login sessions, concurrent-session isolation, abrupt exit, file permissions, retention, user overrides and ordinary Zsh modes. Set `WSH_TEST_OMZ` to a real Oh My Zsh checkout to also check its history policy. The shared installed suite runs the self-contained cases. `tests/pane-history.py BINARY OUTPUT` adds pane-first recall, immediate shared publication, crash/exec recovery, nested ownership and opt-out coverage. Set `WSH_TEST_WAKTERM` to the actual terminal adapter path for coexistence testing.

`tests/directory-report.py BINARY OUTPUT` checks that the terminal's OSC 7 directory report names the shell's own directory: `wsh --run` reports its command's directory before the command starts, and a `cd` inside a subshell is not reported. `tests/interactive-defaults.py BINARY OUTPUT` types keys into real PTY sessions to check Wsh's [interactive defaults](NATIVE-INSTALLATION.md#interactive-defaults): editing keys in the emacs and vi keymaps, word boundaries, comments, history clean-up, automatic completion with queued `compdef` calls, user settings overriding each kind of default, a user's own `compinit`, `WSH_DISABLE_COMPLETION` and unchanged non-interactive shells. `tests/omz-removal.py BINARY OMZ OUTPUT` starts Wsh with and without `source $ZSH/oh-my-zsh.sh` in emacs and vi sessions and compares options, key bindings, completion styles, aliases, functions, widgets, hooks and exported parameters. Each difference must match `tests/omz-removal-allowed.json`, which mirrors the [Oh My Zsh decisions](FEATURES.md#defaults-replacing-oh-my-zsh); an unused allowance also fails. `BINARY` is `bin/wsh` inside a complete installation and `OMZ` a real Oh My Zsh checkout. The shared installed suite runs the first test always and the second when `WSH_TEST_OMZ` is set.

`tests/doctor-terminal.py BINARY OUTPUT` runs doctor with a real controlling terminal and checks successful reporting, background-child cleanup, interruption and timeout. Keep this in the shared installed suite: pipe-only invocations do not expose terminal job-control stops in the diagnostic child.

Native builds also select the [qualified compinit scanner](https://github.com/wakamex/wsh/blob/c7af8c63bcecb7d276ab6ae92896b0e5f90a66c3/benchmarks/native-adoption-2026-09-10/completion/report.md). Run `python3 native/test-installed-completion.py NATIVE_INSTALLATION REFERENCE_INSTALLATION OUTPUT correctness` against an installation with the original compinit reference, followed by `measure` for the fixed cold/warm/cache and Tab gates. Keep the lifetime regression in the sanitizer suite whenever callbacks or header storage change.

The [combined component floor qualification](https://github.com/wakamex/wsh/blob/c7af8c63bcecb7d276ab6ae92896b0e5f90a66c3/benchmarks/native-directory-final-2026-09-10/floor-report.md) validates selected native completion, history and directory ownership at glibc 2.28 alongside the canonical legacy suite. Exact container commands and the scoped startup fixture are retained there; the SDK lacks bwrap, so its four global-file startup cases retain host coverage. The [installed directory report](https://github.com/wakamex/wsh/blob/c7af8c63bcecb7d276ab6ae92896b0e5f90a66c3/benchmarks/native-directory-final-2026-09-10/installed-report.md) records the query, persistence, editor, sanitizer and startup gates.

Native assembly uses VERSION and the schema-2 native installation inventory verified by `build/native_manifest.py`. The build, native contracts and RPM assembly no longer invoke Cargo or rustc; the [build migration result](https://github.com/wakamex/wsh/blob/c7af8c63bcecb7d276ab6ae92896b0e5f90a66c3/benchmarks/native-consolidation-2026-09-10/build-report.md) records the guarded build and malformed-payload checks. Distribution tooling uses the same verifier and native manifest.

The [installed autosuggestion qualification](https://github.com/wakamex/wsh/blob/c7af8c63bcecb7d276ab6ae92896b0e5f90a66c3/benchmarks/native-autosuggestions-installed-2026-09-10/report.md) selects the complete controller. Run `native/test-installed-autosuggestions.py` for editor parity, cancellation, response bounds and paired editing measurements. Canonical builds include its correctness and lifecycle regressions; real OMZ ownership and rebinding are covered by `native/test-autosuggestions-omz.py`, including recognized v0.7.0, modified copies and custom strategies. The [older-copy qualification](https://github.com/wakamex/wsh/blob/c7af8c63bcecb7d276ab6ae92896b0e5f90a66c3/benchmarks/native-autosuggestions-older-2026-09-10/report.md) records the additional recognition boundary and startup comparison.

The [installed highlighting qualification](https://github.com/wakamex/wsh/blob/c7af8c63bcecb7d276ab6ae92896b0e5f90a66c3/benchmarks/native-highlighting-installed-2026-09-10/report.md) selects complete native main-parser ownership. Run `python3 native/test-installed-highlighting.py INSTALLATION OUTPUT` for actual styles, composed editor regions and bounded redraw lifetime; canonical builds include it. `native/prepare-highlight-full.py UPSTREAM_CHECKOUT installed FIXTURE` prepares all original corpus cases for `native/test-highlight-parser.py`. The symbolic corpus adapter preserves the upstream observer without adding per-token shell calls to the installed path.

## Upstream recognition qualification

The shared [plugin catalog](third_party/plugin-catalog/README.md) records upstream fingerprints and component-specific handoff families. `build/plugin-catalog.py --check` verifies the retained inputs; bundle assembly repeats verification and generates the runtime table. `native/check-installation.py` runs `tests/plugin-recognition.zsh` and the complete `native/test-plugin-catalog.py` snapshot matrix on both host and canonical floor installations. Adding a catalog entry automatically adds its handoff tests. Catalog misses can qualify through the bounded local Git provenance check. Verified upstream copies prefer the current native implementation even when upstream has newer features; component handoff safety and customization preservation remain required. Unverified copies remain external, and doctor describes them as unverified rather than assuming user modification. The installation suite also runs Git boundary tests and the complete Git-fallback handoff matrix. The [catalog qualification](https://github.com/wakamex/wsh/blob/c7af8c63bcecb7d276ab6ae92896b0e5f90a66c3/benchmarks/plugin-catalog-2026-09-10/report.md) retains the matrix, lifecycle regression and matched startup gate.

## Daily upstream plugin check

`.github/workflows/plugin-upstreams.yml` runs the read-only `build/check-plugin-upstreams.py` checker daily and on manual dispatch. The checker treats a file set as known when it matches any catalog entry for the same component, as startup recognition does. It reports changed relevant file sets and API errors as a failed run, retains source bytes and immutable upstream revisions, and leaves catalog or implementation updates for review. Run `python3 tests/plugin-upstream-monitor.py` for response validation and result classification. The retained [live qualification](https://github.com/wakamex/wsh/blob/c7af8c63bcecb7d276ab6ae92896b0e5f90a66c3/benchmarks/plugin-upstreams-2026-09-10/report.md) covers all configured upstream mappings against the real GitHub API. GitHub handles run notifications through the user's account settings and email rules. The [catalog README](third_party/plugin-catalog/README.md#daily-upstream-monitoring) defines how to triage a failed run.

## Updating the bundled Zsh

Every release moves the bundled Zsh to the current head of upstream `master`, as [AGENTS.md](AGENTS.md) requires. The pinned revision appears in `build/zsh-sources/zsh-master.json` and in the `Source1` line of `packaging/wsh.spec`; patch and lock file names do not contain it.

1. Read the upstream commits since the current pin, and note security, crash and memory-safety fixes for the release notes.
2. In `build/zsh-sources/zsh-master.json`, set `source_revision`, `source_tree`, `archive_name`, `archive_url`, `archive_sha256`, and `version` from upstream's `Config/version.mk`. Update `Source1` to the same archive.
3. Apply each patch in lock order to the new source. Delete a patch whose fix is upstream, and record the fixing commit in [UPSTREAM-ZSH-BUGS.md](UPSTREAM-ZSH-BUGS.md). Rework a patch that no longer applies, then update its SHA-256 in the lock.
4. Run `python3 build/update-native-lock.py`, then `build/test-native-installation.zsh` with a new `WSH_NATIVE_OUTPUT_ROOT`.
5. Update the revision, commit count and patch digests in [VENDORED-COMPONENTS.md](VENDORED-COMPONENTS.md) and the README.

## JSON library and protocol checks

The helper, saved-profile reader and renderer test driver use system Jansson. Build with its development headers and link against `libjansson`; no JSON parser is vendored. The [protocol](schemas/runtime-protocol-v1.md) bounds nonnegative integers at INT64_MAX and treats JSON `-0` as zero. The installed suite runs `native/test-runtime-protocol.py` and `native/test-git-output.py` to check decoding, response correlation, overflow, provider output and recovery. Historical yyjson comparisons run from their [archived source](https://github.com/wakamex/wsh/blob/ee6e97c/benchmarks/jansson-2026-09-12/report.md).
