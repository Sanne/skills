---
name: openjdk-configure
description: Configure and build OpenJDK in ~/jdk (or another JDK checkout) — release or fastdebug, wiring in jtreg, gtest, jmh, capstone and ccache.
---

# Configure and build OpenJDK

Use this workflow to configure, build, and maintain release or debug OpenJDK configurations in `~/jdk` (or another JDK checkout such as `~/leyden`).

## 1. Check boot JDK compatibility

OpenJDK's acceptable boot JDK versions are declared in `make/conf/version-numbers.conf` under `DEFAULT_ACCEPTABLE_BOOT_VERSIONS`.
Check it against the installed boot JDK before troubleshooting configure errors:

```shell
grep DEFAULT_ACCEPTABLE_BOOT_VERSIONS make/conf/version-numbers.conf
/usr/lib/jvm/java-latest-openjdk/bin/java -version
```

## 2. Configure a release build

Run once from the JDK checkout root.
This wires in every test, benchmark, disassembly, and caching tool provided on `tpl-openjdk`:

```shell
cd ~/jdk
CC=/usr/bin/gcc CXX=/usr/bin/g++ bash configure \
  --with-boot-jdk=/usr/lib/jvm/java-latest-openjdk \
  --with-jtreg=/opt/jtreg \
  --with-gtest=/opt/gtest \
  --with-jmh=/opt/jmh \
  --with-hsdis=capstone --enable-hsdis-bundling \
  --enable-ccache
```

### What each flag does

- `CC=/usr/bin/gcc CXX=/usr/bin/g++` — **required on Fedora when `ccache` is installed.**
  Fedora's `/etc/profile.d/ccache.sh` prepends `/usr/lib64/ccache` to `PATH`, whose `gcc`/`g++` entries are symlinks to `ccache`.
  OpenJDK wraps the compiler itself and aborts if `CC`/`CXX` resolves to a ccache symlink.
  Passing the unwrapped `/usr/bin/gcc` and `/usr/bin/g++` keeps `--enable-ccache` active (`ccache status: Active`).
- `--with-jtreg=/opt/jtreg` — wires in the jtreg regression test harness (`$JT_HOME`).
- `--with-gtest=/opt/gtest` — wires in GoogleTest for HotSpot C++ unit tests (`$GTEST_HOME`).
  Its version must satisfy `GTEST_VERSION` in `make/conf/github-actions.conf`; `configure` checks `CMakeLists.txt`.
- `--with-jmh=/opt/jmh` — wires in the JMH JARs (`$JMH_HOME`) so in-tree microbenchmarks can be built and run via `make test TEST="micro:..."`.
  On a machine without `/opt/jmh`, run `sh make/devkit/createJMHBundle.sh` first and pass `--with-jmh=build/jmh/jars`.
- `--with-hsdis=capstone --enable-hsdis-bundling` — enables the Capstone disassembler backend and bundles the disassembly library into the built JDK image so `-XX:+PrintAssembly` works after a plain `make images` with no separate build step.
- `--enable-ccache` — caches C/C++ object builds across incremental rebuilds and debug configurations.

## 3. Keep a separate fastdebug (or slowdebug) configuration

HotSpot development and assertion checking usually need a `fastdebug` build (or `slowdebug` for unoptimized `gdb` stepping).
Give it its own `--with-conf-name` so it coexists with the release configuration:

```shell
CC=/usr/bin/gcc CXX=/usr/bin/g++ bash configure \
  --with-debug-level=fastdebug \
  --with-conf-name=fastdebug \
  --with-boot-jdk=/usr/lib/jvm/java-latest-openjdk \
  --with-jtreg=/opt/jtreg \
  --with-gtest=/opt/gtest \
  --with-jmh=/opt/jmh \
  --with-hsdis=capstone --enable-hsdis-bundling \
  --enable-ccache
```

Select a configuration on any `make` call with `CONF=<name>` (for example `make CONF=fastdebug images` or `make CONF=fastdebug hotspot`).

## 4. Build targets

```shell
make images              # full JDK image -> build/<conf>/images/jdk
make hotspot             # rebuild only libjvm (fast C++ iteration)
make exploded-image      # faster incremental JDK without jlink packaging
make compile-commands    # generate build/<conf>/compile_commands.json for clangd/IDEs
make docs                # API docs (uses pandoc + graphviz)
make clean               # remove build outputs for the active configuration
make dist-clean          # remove all configurations under build/
```

Verify the freshly built JDK:

```shell
build/*/images/jdk/bin/java --version
```

## 5. Using the built JDK for HTTPS inside an isx box

A freshly built JDK carries its own `lib/security/cacerts`, which does not include the isx proxy CA.
Before using the built JDK as `JAVA_HOME` for Maven, Gradle, or any HTTPS client, run:

```shell
isx-trust ~/jdk/build
```

Re-run it after any `make images` that recreates `images/jdk` (for example after `java.base` changes).
Because linking `cacerts` modifies the image under test, restore the build's own `cacerts` before running `test/jdk/sun/security/lib/cacerts/VerifyCACerts.java` or `tier2` (see `openjdk-test`).

Do **not** pass `--with-cacerts-file=/etc/pki/ca-trust/extracted/java/cacerts` unless the build will never leave this box: that flag copies the host's proxy CA directly into the image.
