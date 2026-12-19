---
name: openjdk-test
description: Run OpenJDK tests, JMH microbenchmarks, and Capstone JIT disassembly — jtreg regression suites, HotSpot gtest unit tests, tiered test groups, and in-tree microbenchmarks.
---

# Run OpenJDK tests, microbenchmarks, and disassembly

Use this workflow to run OpenJDK regression tests, HotSpot C++ unit tests, in-tree JMH microbenchmarks, and Capstone JIT disassembly from a configured JDK checkout (such as `~/jdk`).

## Prerequisites

The relevant framework must have been wired at configure time (`--with-jtreg`, `--with-gtest`, `--with-jmh`, `--with-hsdis=capstone --enable-hsdis-bundling` — see `openjdk-configure`).
Add `CONF=<name>` (for example `CONF=fastdebug`) to any `make` command when multiple configurations exist.

## 1. Tiered and jtreg tests

```shell
make test TEST=tier1                                                # standard first tier
make test TEST="jtreg:test/hotspot/jtreg/compiler/c2"               # a jtreg directory
make test TEST="jtreg:test/jdk/java/lang/String/CompactStrings.java" # a single test
```

Control jtreg execution with `JTREG="..."` (semicolon-separated `KEY=VALUE` pairs):

```shell
make test TEST="jtreg:test/hotspot/jtreg/gc" \
  JTREG="JOBS=4;TIMEOUT_FACTOR=4;JAVA_OPTIONS=-XX:+UseZGC"
```

Faster inner-loop targets when iterating on a single fix:

```shell
make exploded-test TEST="jtreg:test/jdk/java/lang/..."  # skip jlink image rebuild
make test-only TEST="jtreg:test/jdk/java/lang/..."      # skip build check altogether
```

## 2. HotSpot C++ unit tests (gtest)

```shell
make test TEST="gtest:all"                               # all HotSpot unit tests
make test TEST="gtest:os"                                # a single gtest suite
make test TEST="gtest:LogDecorations.level_test_vm"      # a single test case
make test-only TEST="gtest:LogTagSet" GTEST="REPEAT=10"  # repeat a flaky test
```

## 3. JMH microbenchmarks

Requires `--with-jmh=/opt/jmh` at configure time.
The `micro:` descriptor takes a regular expression passed directly to JMH (matching package, class, or benchmark method names):

```shell
make test TEST="micro:java.lang.reflect"
```

Tune runs with `MICRO="..."` (semicolon-separated `KEY=VALUE` pairs):

```shell
make test TEST="micro:java.lang.reflect.MethodInvoke" \
  MICRO="FORK=1;WARMUP_ITER=2;WARMUP_TIME=1;ITER=3;TIME=1;RESULTS_FORMAT=json"
```

Common `MICRO` options:

- `FORK`, `WARMUP_ITER`, `WARMUP_TIME`, `ITER`, `TIME` — quick sanity runs vs full measurements.
- `RESULTS_FORMAT` — `text`, `csv`, `scsv`, `json`, or `latex`.
- `VM_OPTIONS` — JVM arguments passed to forked benchmark VMs (same as `-jvmArgs`).
- `OPTIONS` — extra JMH CLI arguments, such as profilers (`OPTIONS=-prof gc` or `OPTIONS=-prof perfasm`, which pairs `perf` with bundled Capstone).

## 4. Where test results and logs land

After every `make test`, OpenJDK prints a summary table and writes artifacts under the active configuration directory:

- `build/<conf>/test-results/<test_id>/` — summary reports, JTR files, and microbenchmark results.
- `build/<conf>/test-support/<test_id>/` — scratch directories, `hs_err_pid*.log`, and failure-handler captures.

Look up the failed test's `.jtr` file under `test-support` (or `test-results`) for the exact command line, stdout/stderr, and stack trace.

## 5. JIT disassembly (Capstone)

Because Capstone is bundled into the JDK image at configure time (`--with-hsdis=capstone --enable-hsdis-bundling`), `-XX:+PrintAssembly` works out of the box:

```shell
build/*/images/jdk/bin/java \
  -XX:+UnlockDiagnosticVMOptions \
  -XX:+PrintAssembly \
  -XX:CompileCommand=print,*::yourMethod \
  YourClass
```

On x86_64, add `-XX:PrintAssemblyOptions=intel` if you prefer Intel syntax over AT&T.

## 6. `VerifyCACerts.java` (`tier2`) after `isx-trust`

If you ran `isx-trust ~/jdk/build` so the built JDK trusts the isx HTTPS proxy, `test/jdk/sun/security/lib/cacerts/VerifyCACerts.java` (part of `tier2`) fails with `wrong checksum` and an unexpected certificate count.
That failure is the symlink, not your change.

Restore the build's own `cacerts` before running that test (replace `<conf>` with your configuration name, e.g. `linux-x86_64-server-release`):

```shell
cd ~/jdk/build/<conf>
cp --remove-destination support/modules_libs/java.base/security/cacerts \
  images/jdk/lib/security/cacerts
```

If testing the exploded JDK (`build/<conf>/jdk`), restore its link too:

```shell
ln -sfn ../../../support/modules_libs/java.base/security/cacerts \
  jdk/lib/security/cacerts
```

Run `isx-trust ~/jdk/build` again afterwards when you need HTTPS with the built JDK.
