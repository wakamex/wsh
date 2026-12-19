# Confirmed Zsh bugs for potential upstreaming

This document records local upstream candidates and their submission status. [UPSTREAM-ZSH-SUBMISSION.md](UPSTREAM-ZSH-SUBMISSION.md) describes how fixes are prepared and sent to zsh-workers. Record the affected source revision, minimal reproducer, expected and observed behavior, proposed fix and verification before considering submission.

## Submission order

Each fix is sent to `zsh-workers@zsh.org` as its own message, one at a time, after the previous one receives a response. Entries fixed upstream stay listed with the fixing commit.

1. [Stale history locks](#stale-history-locks-are-never-broken), together with the [lock backoff deadline](#lock-backoff-ignores-the-locks-expiry): sent on 2026-10-04 as [zsh-workers 55194](https://zsh.org/workers/55194), with a `Test/W01history.ztst` case; merged as [`5f84d532d`](https://github.com/zsh-users/zsh/commit/5f84d532da2dff4ce83da0026c7c6dd269981e12).
2. [OSC 133 identifier offset](#osc-133-identifier-and-initial-osc-7-reporting): fixed upstream independently in [`f485b26a1`](https://github.com/zsh-users/zsh/commit/f485b26a1). The OSC 7 change stays local, because it follows from Wsh disabling the terminal query.
3. [Compiled-function padding](#compiled-function-alignment-padding-contains-uninitialized-bytes).
4. [Repeated mail notices](#unread-mail-is-announced-at-every-check), announced in the history lock message: fixed upstream in [`d987d5bd9`](https://github.com/zsh-users/zsh/commit/d987d5bd9b24024cd4b18c12fb3cd723467a3e1e) (55370).
5. [Neutral highlight metadata](#neutral-highlight-attributes-discard-ownership-metadata).
6. [Prompt bytes in tests without a terminal](#interactive-tests-fail-without-a-controlling-terminal).
7. [Typed exit in terminal-query test output](#terminal-query-tests-can-capture-the-typed-exit).
8. [Non-blocking reads in the zpty duplication test](#the-zpty-duplication-test-races-its-child).
9. [Interrupts discarded in always blocks](#interrupts-during-an-always-block-are-discarded).
10. [Line editor waiting despite a pending interrupt](#the-line-editor-waits-despite-a-pending-interrupt).
11. [Interrupt break counts left behind by a finished loop](#an-interrupt-can-leave-a-break-count-after-every-loop-has-ended).

## Neutral highlight attributes discard ownership metadata

Affected source: `zsh-users/zsh` commit `cad0d67c76e2be7371cf3526b79ea2581810d35a`. Confirmed using real ZLE on the native development installation before the local fix.

`output_highlight()` serializes an empty attribute mask as `none`, but `match_highlight()` does not consume that token. `set_region_highlight()` therefore stops before following `memo=` or `layer=` fields. A neutral region loses its ownership tag. The syntax-highlighting plugin removes only regions carrying its memo, so these entries survive cleanup, accumulate across redraws and move when the editor inserts text.

Minimal widget reproducer:

```zsh
_probe_highlight_memo() {
  region_highlight=('0 1 none memo=probe')
  typeset -p region_highlight
}
zle -N _probe_highlight_memo
bindkey '^T' _probe_highlight_memo
```

Press Ctrl-T in a real ZLE session. Expected: `region_highlight` retains `memo=probe`. Observed: it becomes `0 1 none`. `fg=green memo=probe` retains the memo. `none,layer=4 memo=probe` loses both layer and memo. The automated reproducer is [native/test-highlight-roundtrip.py](native/test-highlight-roundtrip.py); it records first assignment and subsequent round trips without a fake parameter implementation.

The local patch [highlight-none.patch](build/zsh-patches/highlight-none.patch) consumes a delimited `none` token without changing the attribute mask, allowing subsequent attributes and metadata to be parsed. The normal and ASan/UBSan real-ZLE regressions pass all five cases. Host upstream tests, nine installed contracts, all 287 highlighter fixtures, repeated composed redraws and canonical glibc 2.28 qualification pass. The [fix report and retained evidence](https://github.com/wakamex/wsh/blob/c7af8c63bcecb7d276ab6ae92896b0e5f90a66c3/benchmarks/zsh-highlight-none-2026-09-10/report.md) identify exact builds and test results.

Upstream submission should include a regression in the upstream real-ZLE highlighting tests, explain the serializer/parser mismatch, and check neutral style combinations and malformed token boundaries. No submission has been made.

## OSC 133 identifier and initial OSC 7 reporting

The pinned post-5.9 terminal integration wrote a generated OSC 133 identifier at an incorrect fixed byte offset, corrupting the `aid=z` field name. Its initial OSC 7 report also depended on an optional terminal query, so disabling an unanswered query removed the initial directory report and could leave a foreground application's directory active in the terminal.

The retained [terminal integration report](https://github.com/wakamex/wsh/blob/c7af8c63bcecb7d276ab6ae92896b0e5f90a66c3/benchmarks/native-terminal-integration-2026-09-04/report.md) contains reproducers, authoritative terminal-parser checks and validation. The local patch is [terminal-integration.patch](build/zsh-patches/terminal-integration.patch). Upstream corrected the identifier offset in `f485b26a1`, so the patch now carries only the OSC 7 change.

## Compiled-function alignment padding contains uninitialized bytes

The pinned compiled-function writer rounded program data to whole words and wrote the rounded size from a heap allocation, including up to three uninitialized bytes. Independent builds could produce different compiled-function bytes and include stale heap data.

The retained [reproducibility report](https://github.com/wakamex/wsh/blob/c7af8c63bcecb7d276ab6ae92896b0e5f90a66c3/benchmarks/zcompile-reproducibility-2026-09-04/report.md) records the reproducer and passing zero-padding/reproducibility checks. The local patch is [zcompile-padding.patch](build/zsh-patches/zcompile-padding.patch). This is a confirmed local fix; this document does not establish its submission or upstream acceptance status.

## Monotonic clock compared with file times

Affected source: `zsh-users/zsh` commit `cad0d67c76e2be7371cf3526b79ea2581810d35a`, and upstream `master` at `7708d466df`. The defects were introduced by upstream commit [`6bb792dba8`](https://github.com/zsh-users/zsh/commit/6bb792dba8) ("53257: use monotonic clock where appropriate"). Releases 5.9, 5.9.1 and 5.9.2 are not affected; the 5.9.0.2 and 5.9.0.3 test releases contain the commit.

That commit moved several timers to `zmonotime()`, which counts seconds since boot. Three of them are compared with file times, which count seconds since 1970, so every file time looks decades newer than the timer. An audit of every file-time comparison and monotonic clock read in master's `Src/` found these three; the remaining monotonic uses measure intervals, and the remaining file-time comparisons use `time()` or other file times.

### Stale history locks are never broken

`lockhistfile()` writes `HISTFILE.LOCK` while saving history. When it finds an existing lock, `checklocktime()` deletes the lock once it is more than 10 seconds old, which recovers from a shell killed while saving. Its `now` comes from `zmonotime()` and its `then` from the lock's `st_mtime`, so every existing lock appears more than 10 seconds in the future and `checklocktime()` fails at once with `EEXIST`. Every locking attempt that waits, such as loading history at startup, `fc -R`, `fc -W`, `fc -A` and the save on exit, then fails with `locking failed for HISTFILE: file exists` instead of waiting for a live lock or removing a stale one. When two shells exit together, the second therefore loses its history, and a lock left by a shell killed while saving blocks these paths until the user deletes it by hand. Killing all shells at once, for example by restarting a terminal multiplexer service, makes a stale lock likely. The incremental saves and reads of `INC_APPEND_HISTORY` and `SHARE_HISTORY` never wait for a lock, as in Zsh 5.9, so they are skipped silently while it exists. With a fresh lock, Zsh 5.9 and the patched build wait about 10 seconds and then take it, while the unpatched build fails immediately.

Minimal reproducer with `HISTFILE=~/.zsh_history` and `INC_APPEND_HISTORY` in a real interactive shell:

```sh
ln -s /pid-1/host-stale ~/.zsh_history.LOCK
touch -h -d '5 minutes ago' ~/.zsh_history.LOCK
zsh -i    # then run any command and exit
```

Incremental saves try the lock once without waiting, so the save at exit is the one that checks the lock's age. Expected: the exit save removes the lock and saves the command, as in Zsh 5.9. Observed: the lock remains, the command is not saved, and every shell reports `locking failed`.

### Lock backoff ignores the lock's expiry

While a lock is younger than 10 seconds, `checklocktime()` sleeps through `zsleep_random(max_us, then + 10)`, which shortens a doubling random backoff so that it does not sleep past the deadline. `zsleep_random()` reads `zmonotime()`, and its other caller passes a monotonic deadline, but `then + 10` is a file time. The cap therefore never applies, and the exit save can sleep several seconds past the lock's expiry before breaking it.

### Unread mail is announced at every check

`lastmailcheck` is set from `zmonotime()` and compared with the mailbox's `st_mtime` to detect new mail, and with `st_atime` for `MAIL_WARNING`. Both comparisons are always true, so a nonempty unread mailbox prints `You have new mail.` at every mail check, every 60 seconds by default, instead of once after delivery. With `MAIL_WARNING`, an old read mailbox prints `The mail in FILE has been read.` at every check.

Minimal reproducer:

```sh
print 'From sender\n\nbody' > ~/box
touch -m -d '1 hour ago' ~/box; touch -a -d '61 minutes ago' ~/box
MAIL=~/box MAILCHECK=1 zsh -f -i    # press Enter a few times, two seconds apart
```

Expected: no notice, as in Zsh 5.9, because the mail arrived before the shell started. Observed: `You have new mail.` after every check.

### Fix and verification

Upstream `master` has both fixes, in `5f84d532d` (history lock and backoff) and `d987d5bd9` (mail), and Wsh's pinned revision includes them. They compare the lock age and mail times with `time(NULL)`, as Zsh 5.9 did, and convert the lock's expiry to a monotonic deadline before calling `zsleep_random()`. The mail check interval also uses wall-clock time again, so a clock change can make one check early or late.

Real PTY login-session regressions cover each defect: the stale and fresh lock cases in [tests/history-persistence.py](tests/history-persistence.py) check symlink and regular-file locks and the exit wait, and [tests/mail-check.py](tests/mail-check.py) checks old unread mail, a new delivery announced exactly once, and old read mail with `MAIL_WARNING`. The history lock and backoff fixes were sent as [zsh-workers 55194](https://zsh.org/workers/55194) with a `Test/W01history.ztst` regression for the age check.

The backoff cap has no automated test. Assigning `RANDOM` seeds the `rand()` sequence that `zsleep_random()` uses, which makes the backoff repeatable. On glibc, `fc -R` with a fresh lock that is never released took 25.4 seconds in each of three runs with `RANDOM=7` and 16.5 seconds with `RANDOM=2` on a build with only the age fix, against 9.4 to 10.4 seconds with the cap for every seed. With `RANDOM=8`, one of three uncapped runs took 9.2 seconds, because lock ages are compared in whole seconds and the result depends on where the test starts within a second. A test bounding the wait at about 13 seconds would therefore never fail on correct code, but it would add about 10 seconds to `make check`, and it would detect the missing cap only for C libraries whose `rand()` sequence makes the chosen seed overshoot. The upstream message offers it as optional.

### Follow-up design ideas

The fix restores consistent clocks at each affected comparison. Two upstream design changes would make this class of defect harder to reintroduce. They are proposals for the maintainers to judge, raised in their own threads after the fix is committed, following the [design-discussion conventions](UPSTREAM-ZSH-SUBMISSION.md#design-proposals).

- Stale locks by owner. Each history lock already records its owner as `/pid-N/host-H`, but Zsh never reads it back. A lock whose owning process no longer exists on the same host could be broken at once, without waiting for it to age 10 seconds. A proposal must address owners on other hosts sharing the file over NFS and reused process IDs. This idea changes visible behavior, so it would be raised as a question.
- A relative timeout for `zsleep_random()`. The function takes an absolute deadline on an unstated clock, which let 53257 leave a caller passing a wall-clock deadline. A remaining-time argument would make callers independent of the clock. The change is internal and also touches the `fcntl` locking path, so it would be offered only if a maintainer raises the design.

## Interactive tests fail without a controlling terminal

Affected source: upstream `master` at `8cc5eade`, since upstream commit [`41ba309de`](https://github.com/zsh-users/zsh/commit/41ba309de) ("54806: Null prompts in interactive tests to avoid unnecessary stderr"). The pinned revision has the same tests. Zsh 5.9 is not affected.

That commit replaced explicit prompt suppression in interactive tests (`unsetopt PROMPT_SP`, empty `PROMPT`, `PS2`, `PS3`, `PS4`, `RPS1` and `RPS2`, and stderr redirection) with a `PS1=` prefix on the `zsh -fis` command. An empty `PS1` leaves `PROMPT_SP` enabled, so Zsh still writes its reverse-video `%` mark and padding before each prompt. With a controlling terminal those bytes go to `/dev/tty` and the tests pass. Without one, they go to stderr, and the affected tests in `A02alias`, `B06fc`, `D04parameter`, `K01nameref` and `W01history` fail their output comparison. Upstream has no CI, so the failure appears only where `make check` runs without a terminal, such as distribution package builders, CI and containers.

Reproducer from a Zsh source tree: `setsid -w make check TESTNUM=A02 < /dev/null`. Expected: the script passes, as it does under a terminal. Observed: it fails with prompt bytes in its stderr.

Wsh's [prompt-fixture.patch](build/zsh-test-patches/prompt-fixture.patch) corrects the affected expectations for its own builds and does not enter compiled source. An upstream fix should restore prompt suppression in the five scripts and be checked both with and without a terminal. No submission has been made.

## Terminal-query tests can capture the typed exit

Affected source: the pinned revision and upstream `master` at `8cc5eade`, in `Test/X06termquery.ztst`.

The `termresp` helper starts an interactive Zsh in a pseudo-terminal, sends a canned terminal response, types `typeset -p -m .term.\*` and `exit`, and keeps the captured output after `grep -v '^ '`. That filter removes the typed commands only because ZLE normally redraws each one after a space and a carriage return. A Wsh build of the pinned source once captured `exit` without that leading space, so the test "wayst response to terminal queries (shorter colour sequences)" failed with an extra `exit` line before the expected `typeset` output. The same source passed the test in other builds that day, and 40 repeated runs under full CPU load did not reproduce it.

Wsh's test-only [termquery-display.patch](build/zsh-test-patches/termquery-display.patch) also drops the exact typed command lines whether or not ZLE redraws them with the leading space. Replaying the failing output through the original filter keeps the `exit` line, and through the patched filter keeps only the result; the patched test passed 30 consecutive runs. The patch does not change compiled source. No submission has been made.

## The zpty duplication test races its child

Affected source: the pinned revision and upstream `master` at `8cc5eade`, in `Test/V08zpty.ztst`, since upstream commit [`4b4ebccaa`](https://github.com/zsh-users/zsh/commit/4b4ebccaa) ("54783: improve checkptycmd").

The test "zpty doesn't duplicate data" writes `hi` to a child that answers `hello`, then reads each reply with `zpty -rt`, which returns at once with whatever has arrived. When the child answers late, a read returns nothing and the later reads shift, so the output differs from the expected two lines. A Wsh build failed this way while the host's load average was near 60. A standalone reproduction with the child delayed 0.2 or 1 second returned no lines at all with the original reads.

Wsh's test-only [zpty-read-wait.patch](build/zsh-test-patches/zpty-read-wait.patch) waits for each complete reply with `zpty -r loop line $'*\n'` and keeps the final non-blocking read, which still fails if `zpty -t` duplicates pending output. The patched sequence produced the expected lines with the child delayed 0, 0.2 and 1 second, and the patched test passed 30 consecutive runs. No submission has been made.

## Interrupts during an always block are discarded

Affected source: the pinned revision, upstream `master` at `8cc5eade`, and Zsh 5.9.

The manual says of `TRY_BLOCK_INTERRUPT`: "Note that it is possible that an interrupt arrives during the execution of the `always` block; this interrupt is also propagated." `exectry()` in `Src/loop.c` saves an interrupt from the try block in `try_interrupt`, clears `errflag`, runs the `always` block and then restores the bit with `if (try_interrupt) errflag |= ERRFLAG_INT; else errflag &= ~ERRFLAG_INT;`. The `else` branch erases an interrupt that arrived while the `always` block ran.

Reproducer, in an interactive shell: `zsh -fi -c '{ true } always { kill -INT $$ }; print survived'`. Expected: the interrupt ends the command list, as it does for `{ kill -INT $$; true } always { : }; print survived`. Observed on Zsh 5.9 and the pinned revision: `survived` is printed.

Interactive users meet this through Ctrl-C: zsh-syntax-highlighting runs `always` blocks on every redraw, so a Ctrl-C that lands during a redraw was discarded, and the line editor kept waiting for the next key. A Wsh debug build recorded that sequence: an `always` block entered with no interrupt, the SIGINT handler setting `ERRFLAG_INT`, the `else` branch clearing it, and the editor waiting in `poll()` with `errflag` zero and the line unchanged.

Wsh's [always-interrupt.patch](build/zsh-patches/always-interrupt.patch) removes the `else` branch. `errflag` was cleared before the `always` block, so an interrupt bit set afterwards arrived during it and now propagates; an interrupt from the try block is still dropped when the block sets `TRY_BLOCK_INTERRUPT=0`. [tests/interrupt-propagation.zsh](tests/interrupt-propagation.zsh) checks both cases, an interrupt in the try block and no interrupt; it fails on Zsh 5.9 and passes with the patch, and the upstream suite passes. No submission has been made.

## The line editor waits despite a pending interrupt

Affected source: the pinned revision and upstream `master` at `8cc5eade`.

When the line editor watches file descriptors with `zle -F` or uses a key timeout, `raw_getbyte()` in `Src/Zle/zle_main.c` waits in `poll()`. It ends the wait for an interrupt only when `poll()` itself fails with `EINTR`. An interrupt recorded before the call, or delivered between the last check and the call, leaves the editor waiting for the next key with `ERRFLAG_INT` set. A Wsh build with a check before `poll()` still hung once with `errflag` equal to `ERRFLAG_INT` inside `poll()`, the remaining window between the check and the call.

Wsh's [zle-pending-interrupt.patch](build/zsh-patches/zle-pending-interrupt.patch) blocks `SIGINT`, checks for a pending interrupt, and waits with `ppoll()`, which unblocks `SIGINT` atomically for the duration of the wait; `configure` detects `ppoll()`. Systems without it, the `select()` branch and the plain `read()` path check for a pending interrupt before waiting. The upstream suite passes. No submission has been made.

## An interrupt can leave a break count after every loop has ended

Affected source: the pinned revision, upstream `master` at `0eee9d1af`, and Zsh 5.9, which has the same loop code.

On `SIGINT`, `zhandler()` in `Src/signals.c` sets `breaks = loops` so that every active loop ends. Each loop in `Src/loop.c` normally consumes one count as it ends, but some exits do not check `breaks`: for example, `execfor()` leaves through `break` when the word list is exhausted. An interrupt that arrives after an iteration's last check therefore leaves `breaks` one higher than the loops still running. Nothing at top level resets `breaks`, so `execlist()` then skips every command list, including `precmd` functions, widgets, `zle -F` handlers and the commands typed at the prompt, until the shell is restarted.

Wsh met this through Ctrl-C at the prompt. zsh-syntax-highlighting runs `for` loops inside `always` blocks on every redraw, and in 8 of 1,200 runs of a Ctrl-C test on a fully loaded machine the shell printed a new prompt, then ignored all input while calling an autosuggestion `zle -F` handler on a closed pipe in a busy loop, because the handler's body never ran to remove the watch. In the hung shell `breaks` was 1 and `loops` was 0. A debug build that recorded each interrupt and each loop exit leaving `breaks` greater than `loops` captured the sequence: the interrupt arrived inside a `for` loop with two loops active and set `breaks` to 2, the `for` loop ended with the interrupt flag set without consuming its count, and the enclosing `always` block and function carried the excess to top level.

The window is a few instructions wide, so no deterministic shell reproducer exists; a widget running a million short `for` loops interrupted 300 times did not hit it on an idle machine.

Wsh's [loop-break-count.patch](build/zsh-patches/loop-break-count.patch) clamps `breaks` to the remaining `loops` after each of the four loop exits in `Src/loop.c`, since a break count can never refer to more loops than are running. With the patch the same test passed 800 of 800 runs, and the upstream suite passes. No submission has been made.

## A cd inside a subshell reports the subshell's directory to the terminal

Affected source: the pinned revision and upstream `master` at `0ae722e65`.

After a `cd`, `cd_new_pwd()` in `Src/builtin.c` calls `zleentry(ZLE_CMD_CHPWD)`, which writes an OSC 7 directory report naming `$PWD` to the terminal. It does so in subshells too, so `(cd /tmp && true)` in an interactive shell tells the terminal the shell is in `/tmp` while it has not moved. The next prompt reports the right directory again, so an interactive shell is wrong only until its next prompt; a shell that runs one long command after startup, such as `wsh --run`, stays wrong for as long as the command runs, and a terminal that opens new panes in the reported directory opens them in the subshell's.

Reproducer: at an interactive `zsh -f` prompt in a terminal that shows OSC 7 reports, run `(cd /tmp && :); sleep 5` from another directory. The terminal shows `/tmp` until the next prompt.

Expected: a subshell's `cd` changes no report, since the terminal's shell is the parent.

Wsh's [subshell-pwd.patch](build/zsh-patches/subshell-pwd.patch) skips the report when `zsh_subshell` is nonzero. `tests/directory-report.py` covers a subshell `cd` in a startup file under `wsh --run`, a subshell and a command substitution at an interactive prompt, and the shell's own `cd`, which is still reported; it fails without the patch and passes with it, and the installed suite passes. No submission has been made.

## The terminal-query test depends on parameter hash order

Affected source: the pinned revision's `Test/X06termquery.ztst`. This is a test-harness defect, not a shell bug.

Each case prints the `.term.*` parameters with `typeset -p -m` and compares them, in order, with the expected lines. `typeset -m` lists parameters in hash-table order, which changes when the parameter table grows, so a larger environment reorders the output. A Homebrew build on macOS fails the test with the right values in a different order.

Reproducer: build the pinned Zsh and run `make check` with 300 extra exported variables; `X06termquery.ztst` fails, and 74 of 75 scripts pass.

Wsh's test patch [termquery-order.patch](build/zsh-test-patches/termquery-order.patch) sorts the printed parameters and the expected lines, after which all 75 scripts pass in the same environment. No submission has been made.

## The flock wait test's upper bound is too tight for loaded machines

Affected source: the pinned revision's `Test/V14system.ztst`, case "zsystem flock successful wait test, fractional seconds". This is a test-harness defect, not a shell bug.

The case holds a lock for about 0.25 seconds in the background, waits for it with `zsystem flock -t 0.4 -i 0.1`, and requires the wait to finish between 0.2 and 0.5 seconds. On loaded GitHub macOS runners the waiter woke at 0.503 and 0.523 seconds, failing the suite twice in two days while the lock itself behaved correctly.

Wsh's test patch [flock-timing.patch](build/zsh-test-patches/flock-timing.patch) raises that case's upper bound to 0.8 seconds and keeps the lower bound, so an early return or a hung wait still fails. No submission has been made.

## The built-in sleep accepts `0x` depending on the C library

Affected source: upstream `master` at `83fbf2047`, in `Src/Modules/sleep.c`, since [`a3e63c28`](https://github.com/zsh-users/zsh/commit/a3e63c28) ("55365: zsh/sleep: built-in sleep(1)").

`bin_sleep()` first reads its argument with `sscanf(arg, "%lf%c%c", ...)` and rejects an unknown unit. `Test/V16sleep.ztst` expects `sleep - 0x` to fail that way, with `x` read as the unit. glibc 2.43 matches nothing for `0x`, so the argument goes to `matheval()`, which evaluates `0x` as 0, and `sleep` succeeds. Reproducer: `zsh -fc 'zmodload zsh/sleep; sleep - 0x; print $?'` prints `0` instead of reporting `invalid time interval: 0x`. Unpatched `master` fails its own test on Fedora 44.

Wsh's test patch [sleep-hex-prefix.patch](build/zsh-test-patches/sleep-hex-prefix.patch) removes the `0x` case. The module is not loaded by default. No submission has been made.
