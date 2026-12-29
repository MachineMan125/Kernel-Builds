# Kernel-Builds
Online Compile for Various Kernels.

## Automatic linux-tkg builds

`build-linux-tkg-debian.yml` also runs by itself twice a week. Each scheduled
run looks up the newest stable release of the kernel series named in
`AUTO_SERIES` and builds it, with the `AUTO_SCHEDULER` scheduler, for every
machine in `AUTO_MACHINES` that does not have it yet. The packages are
published as a GitHub Release named `linux-<version>-<scheduler>`, with one
`linux-image` and `linux-headers` package and a `SHA256SUMS-<machine>.txt`
per machine. Those three settings are at the top of the workflow's `env:`
block.

- An `AUTO_MACHINES` entry can pick its own scheduler as `machine:scheduler`
  (for example `e485:bore`). Its packages go to that scheduler's Release
  (`linux-<version>-bore`), so one scheduled run can publish more than one
  Release.
- A machine without `configs/<machine>.config` is skipped with a warning.
- If one machine's build fails, the others are still published and the
  failed one is retried on the next scheduled run.
- Each scheduled run deletes earlier scheduled runs that found nothing to
  build, so only the newest one stays on the Actions page. Runs that built
  something, failed or were started by hand are kept.
- Runs started by hand work as before and publish nothing.
- GitHub only runs the schedule from the default branch, and pauses it
  after 60 days without commits (re-enable it on the Actions page).

## Lenovo ThinkPad E485 (`e485`)

Ryzen 3 2200U (Zen 1 / Raven Ridge, 2 cores / 4 threads). Profile: Linux
7.3-latest, BORE, 1000 Hz timer with tickless idle, `-march=znver1`,
schedutil (Zen 1 has no CPPC, so it runs on acpi-cpufreq rather than
amd-pstate), 4 CPUs. It is built automatically with BORE, separately from the
MuQSS machines.

`configs/e485.config` starts from Debian 13's stock 6.12 amd64 config. For an
exact match, replace it with `/boot/config-$(uname -r)` from the laptop.

Install on the E485:

    sudo dpkg -i linux-image-*-e485-*.deb linux-headers-*-e485-*.deb
