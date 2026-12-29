# flow-cpusched-reno5f

| **English** | [Bahasa Indonesia](README_id_ID.md) | [简体中文](README_zh_CN.md) |
|---|---|---|

**flow-cpusched-reno5f** is a patch for the kernel of one phone, the OPPO Reno5 F (CPH2217). The default CPU scheduler of its Linux 4.19.191 kernel is the *Completely Fair Scheduler* (CFS), extended by MediaTek and OPPO, and the patch makes it decide the way the default mode of [scx_flow](https://github.com/galpt/scx_flow_new/tree/archive/5.3.19) 5.3.19 does.

Tasks are scored by how latency-critical they are. A task that wakes up takes an idle CPU or that of a clearly less critical task, and otherwise waits by a virtual deadline derived from its score. Short, interactive work goes to the fast cores of the phone first, and long computations go to the slow ones.

The change is compiled into the kernel, so flow is active from the moment the phone powers on, with no program to load and no service to start. It is a sibling of [flow-cpusched-mi4ag](https://github.com/galpt/flow-cpusched-mi4ag), which does the same for a router.

> [!NOTE]
> This kernel was tested on **one phone**, where it ran for 16 hours from December 27, 2026. What was tested is described in [Verification](#verification). The build produces a bare kernel image, not a file that can be flashed, and nothing here should be taken as instructions for flashing a phone.

## Contents

- [Comparison with the default CPU scheduler](#comparison-with-the-default-cpu-scheduler)
- [Hardware](#hardware)
  - [Verification](#verification)
- [Installation](#installation)
- [Usage](#usage)
  - [Switching flow on and off](#switching-flow-on-and-off)
  - [Statistics](#statistics)
- [Design](#design)
  - [Built into the fair class](#built-into-the-fair-class)
  - [Queues](#queues)
  - [Fast and slow cores](#fast-and-slow-cores)
  - [CPU frequency](#cpu-frequency)
  - [Switching](#switching)
  - [Task groups](#task-groups)
  - [Differences from the original](#differences-from-the-original)
- [Building from source](#building-from-source)
  - [Sources](#sources)
  - [Driver modules](#driver-modules)
  - [Charging and touch panel](#charging-and-touch-panel)
  - [Graphics driver](#graphics-driver)
  - [Releases](#releases)
- [Limitations](#limitations)
- [See also](#see-also)
- [License](#license)

## Comparison with the default CPU scheduler

The MediaTek Helio P95 of this phone has two fast cores and six slow ones. How quickly the phone reacts depends not only on when a task gets a CPU, but also on which kind of core it gets.

The table shows how much of its running time a short task spent on the fast cores. The task slept often and ran briefly, next to a number of tasks that computed without a pause. It was measured in an emulator with six slow and two fast CPUs, using the same kernel with flow on and off.

| Tasks that compute | Flow | Default scheduler |
|---|---|---|
| None | 100% | 0% |
| Two | 100% | 0% |
| Six | 99% | 0% |

The default scheduler gave the fast cores to the long computations instead. That suits a single heavy computation, which stayed on a fast core for 99% of the time, against 56% with flow.

The time that a short task waited for a CPU did not differ in favour of flow. With 16 tasks that kept all eight CPUs busy, the median was 0.33–0.35 ms with flow and 0.31 ms with the default scheduler, and the 99th percentile was 0.64–0.74 ms and 0.57 ms. An emulator is much slower than the phone, so these figures can only be compared with each other.

## Hardware

The patch supports a single phone, the OPPO Reno5 F with the model number CPH2217, which uses the MediaTek MT6779 system-on-chip, sold as the Helio P95. The kernel source is the one that OPPO published for ColorOS 13 on the MT6779.

OPPO sells other phones under nearly the same name, some of them with an entirely different system-on-chip. A kernel built for the wrong phone can leave it unable to boot.

### Verification

The port was built into the kernel of the phone, and into a kernel for the emulator QEMU from the same source. The following was checked on a computer.

- The formulas gave the same results as the original code of scx_flow for 10 million random inputs.
- No task got stuck in 40 seconds of heavy load, during which flow was switched on or off 489 times, CPUs were taken offline and back 278 times, and isolated 194 times.
- The lock checker of the kernel reported nothing about flow.
- The statistics stayed correct while 16 threads read them more than 100,000 times and flow was switched on and off.
- The kernel of the phone builds with the patch, and all 13,147 versions of its exported symbols are the same as without it.
- The 12 driver modules in OPPO's firmware `CPH2217_11_F.72`, among them those for Wi-Fi, Bluetooth, GPS and FM radio, expect the same symbol versions that the kernel has. All of them were accepted by the kernel in the emulator, where the one for FM radio then stopped because there was no radio chip.

The kernel was then started on a CPH2217 with the build `CPH2217_11_F.72`, and the following was checked on the phone.

- Android starts completely, and flow is on.
- The same driver modules are loaded as with OPPO's kernel.
- Mobile data on both SIM cards, Wi-Fi, GPS, charging over USB, and the touch panel work.
- The cameras, sound, calls, Bluetooth, the fingerprint reader, and waking up after ten minutes with the screen off worked with the first version that was started. They were not all checked again after the [graphics driver](#graphics-driver) was updated.
- The screen for the lock screen password, which was drawn with glitches before that update, is drawn correctly.

The battery life, the temperature over a longer time, FM radio, and the stability over days have not been tested.

## Installation

There is no file that can be installed directly. A release contains `Image.gz`, the compressed kernel alone. A phone starts a complete boot image instead, which also holds a ramdisk and a device tree, and it only accepts a changed one after its bootloader has been unlocked. Unlocking erases all data on the phone. The phone in [Verification](#verification) runs OPPO's own boot image of the same build, in which only the kernel was replaced.

Once flow is installed, updates of the phone's firmware, ColorOS, should be avoided. An update can replace the kernel with OPPO's original one, and the phone then runs without flow. The first line of `/proc/self/sched_flow` shows whether flow is still there, since the file does not exist with OPPO's kernel.

## Usage

Flow needs no configuration. Its state can be read at any time, without root access:

```sh
head -n 1 /proc/self/sched_flow
```

The line ends in *on* while flow is deciding, and in *off* while the default scheduler is.

### Switching flow on and off

The `kernel.sched_flow` sysctl takes effect immediately, without a reboot. Android only lets a root shell use it:

```sh
echo 0 > /proc/sys/kernel/sched_flow   # the default scheduler
echo 1 > /proc/sys/kernel/sched_flow   # flow, on from boot
```

### Statistics

The file `/proc/self/sched_flow` prints a table of what flow has decided since boot. It can be read without root access, in a terminal app on the phone or through `adb shell`:

```sh
cat /proc/self/sched_flow
```

This is the output on the phone, three minutes after it was started:

```
Flow scheduler (scx_flow 5.3.19): on

+------------------------+------------+
| PLACEMENT              |      COUNT |
+------------------------+------------+
| Sent to a CPU          |     790195 |
| Taken from a queue     |     997529 |
| Idle CPU woken up      |      78332 |
+------------------------+------------+
| SLICES                 |      COUNT |
+------------------------+------------+
| Kept the CPU           |      36303 |
| Stopped while runnable |     540050 |
| Asked to give up a CPU |     503059 |
| sched_yield() gave way |       1595 |
+------------------------+------------+
| STARTED LATE           |      COUNT |
+------------------------+------------+
| Latency critical tasks |       2264 |
| Other tasks            |     146903 |
+------------------------+------------+
| SCORES                 |        NOW |
+------------------------+------------+
| Average                |       1364 |
| Highest                |       1959 |
| Latency critical from  |       1662 |
+------------------------+------------+
```

The counters only move while flow is on. The file is renewed at most once per second, so that an app cannot use it to time what other apps do. A root shell can also read the table in `/proc/sys/kernel/sched_flow_stats`, which is always up to date.

- The *placement* block counts tasks sent straight to a CPU as they woke up, tasks that a CPU took from a queue, and idle CPUs woken up for a queued task.
- The *slices* block counts how often a task kept the CPU on a new slice, was stopped while still runnable, was asked to give up its CPU for another, or let a waiting task run through `sched_yield()`.
- The *started late* block counts the tasks that started after the time by which they should have run, separately for latency-critical tasks and for others.
- The *scores* block is a snapshot. It shows the average and the highest latency-criticality score of recent periods, along with the score from which a task counts as latency-critical.

## Design

The patch works inside the fair scheduling class, `kernel/sched/fair.c`. Each entry point of the class checks `kernel.sched_flow` first. While it is on, the entry point branches to `kernel/sched/flow.h`, and while it is off, the original code below the branch runs. The formulas are kept apart in `kernel/sched/flow_calc.h`, and the statistics in `kernel/sched/flow_stats.h`.

### Built into the fair class

A sched_ext scheduler is written in BPF and has to be loaded and kept running. Linux 4.19 predates sched_ext, so the logic is part of the fair class, which is always present.

### Queues

Tasks that may move wait in one queue shared by all CPUs, and tasks bound to a CPU wait in a queue of that CPU. Both are ordered by virtual deadline on a single system-wide virtual clock. The *nice* value sets how fast a task is charged for CPU time and is part of its score, but it does not change the length of its slice.

### Fast and slow cores

Flow uses the capacity that the kernel assigns to each CPU. CPU time counts as the work that was done in it, so a second on a fast core counts for more than one on a slow core. Latency-critical tasks and tasks that sleep often look for a CPU among the fastest first, and tasks that compute for long look among the slowest.

### CPU frequency

While flow is on, the frequency governor `schedutil` takes its target from flow. A busy CPU asks for its full speed, and an idle one for half of its capacity, as in the original.

### Switching

A write to `kernel.sched_flow` stops all CPUs for a moment, takes every task out of the queues of one side, resets its scheduling state, and queues it on the other side.

### Task groups

Task groups are flat while flow is on, as in the default mode of the original, so the CPU weights of cgroups have no effect. They work as usual while flow is off.

### Differences from the original

- The checks that the original makes at each tick run from a timer once per millisecond while tasks wait, so they do not depend on the tick rate of the kernel, which is 250 Hz on this phone.
- The queue of tasks that may move is shared by the whole machine instead of one last-level cache.
- The parts that run in user space are left out, as is the optional helicoprion mode.

## Building from source

A single script downloads everything it needs and builds the kernel:

```sh
git clone https://github.com/galpt/flow-cpusched-reno5f.git
cd flow-cpusched-reno5f
./build.sh
```

The script works through four steps:

1. It downloads the kernel and the vendor modules that OPPO published, and the Clang compiler that Google published for Android, each at a fixed commit.
2. It applies the patches. `patches/0001-sched-fair-flow.patch` is the scheduler, and `patches/0002-scripts-build-on-current-distributions.patch` lets the scripts of the old kernel run on a current Linux distribution. The next three let the kernel load the driver modules that are already on the phone, as described in [Driver modules](#driver-modules), and the sixth one updates the [graphics driver](#graphics-driver). `patches/0007-mm-swap-do-not-map-stale-pages-from-zram.patch` fixes a bug of Linux 4.19, with the changes that later versions made for it, where a program could get zeros instead of its data when a page of compressed memory was read twice at once. `patches/0008-sched-lock-the-runqueue-with-interrupts-off.patch` turns interrupts off while a lock of the scheduler is held early in the boot, since a timer interrupt that needs the same lock could have made the kernel hang there. The patches in `patches/vendor` change the vendor files, as described in [Charging and touch panel](#charging-and-touch-panel).
3. It configures the kernel with `k79v1_64_defconfig`, where the first patch enables `CONFIG_SCHED_FLOW`, and the third disables `CONFIG_MODULE_SIG_FORCE`.
4. It builds the kernel, which is placed in `work/out/arch/arm64/boot/Image.gz`.

Contributions are welcome. A report about hardware should name the exact model it was tested on.

### Sources

| Repository | Used for |
|---|---|
| [android_kernel_oppo_mt6779](https://github.com/oppo-source/android_kernel_oppo_mt6779) | The kernel |
| [android_kernel_modules_oppo_mt6779](https://github.com/oppo-source/android_kernel_modules_oppo_mt6779) | The vendor files of this system-on-chip |
| [android_kernel_modules_oppo_mt6765](https://github.com/oppo-source/android_kernel_modules_oppo_mt6765) | Vendor files that the release above leaves out |

OPPO published the ColorOS 13 source under the name of another phone with the same system-on-chip, the OPPO F19. The configuration that the CPH2217 itself ships with in build `CPH2217_11_F.72` enables the same options as `k79v1_64_defconfig`.

### Driver modules

The drivers for Wi-Fi, Bluetooth, GPS and FM radio are separate modules on the phone, which OPPO built for its own kernel. The source that OPPO published is from March 2023, and the build `CPH2217_11_F.72` is from April 2026. A kernel built from that source alone refuses nine of the 12 modules, even without flow. Three patches solve this:

- `patches/0003-arm64-configs-accept-oppo-modules.patch` makes the kernel accept modules that are signed with a key it does not know, since only OPPO has the key of its modules. The kernel can then no longer tell whether such a module has been altered.
- `patches/0004-net-fix-__dst_negative_advice-race.patch` is a security fix from Linux 4.19.316, which changes a structure that the modules use.
- `patches/0005-mmc-match-the-host-operations-of-the-phone.patch` adds a field to the operations of memory card hosts, which OPPO's kernel has and the published source lacks.

### Charging and touch panel

The device tree of the phone, which is not part of the kernel image, contains two settings that OPPO's kernel obeys and the published source does not know. OPPO has not published its code for them, so two patches add them again, based on a disassembly of the kernel in build `CPH2217_11_F.72`:

- `patches/vendor/0001-charger-lower-the-voltage-limits-as-the-phone-asks.patch` lowers the charging voltage limits by the amount that the device tree gives, which is 40 mV. The battery is then normally charged to 4.395 V, as with OPPO's kernel, instead of 4.435 V.
- `patches/vendor/0002-touchpanel-skip-the-suspend-when-the-bus-fails.patch` leaves the touch panel as it is when the connection to it fails while the screen turns off.

Both were tested by running the changed functions on a computer with simulated values. The phone charges and its touch panel works with them, but the voltage of a full battery and a failing connection have not been tested on the phone.

### Graphics driver

The published source contains an older revision of the driver for the PowerVR graphics processor than the kernel in build `CPH2217_11_F.72`. The graphics libraries of the phone use calls that this older revision does not have, and the screen for the lock screen password was drawn with glitches.

`patches/0006-gpu-rgx-match-the-driver-of-the-phone.patch` updates the driver. The code comes from the source that Samsung published for the Galaxy A13, in a [copy on GitHub](https://github.com/physwizz/A137f), which has the same version of the driver, 1.13 build 5776728. It was compared with a disassembly of OPPO's kernel, and changes that OPPO's kernel does not have were left out. The parts of the driver for this system-on-chip are still those that OPPO published.

### Releases

The workflow `.github/workflows/build.yml` runs the same script for every tag that matches `v*`. It attaches the kernel, its `SHA256SUMS`, a `BUILD_INFO.txt` that records the commits, the compiler and the patches, the `.config`, the symbol versions, and the license to a draft release. The draft is only published after its patches have been tested on a real phone, either together or as part of another kernel. The release notes state whether the attached file itself was started on one.

The workflow also attaches `flow-cpusched-reno5f-source.tar.xz`, which `source-archive.sh` packs. It contains the complete source of the kernel, which is this repository and all files from the three repositories of OPPO, so the kernel can still be built if they are no longer available. Only the compiler is downloaded when `build.sh` runs in it.

## Limitations

- The kernel has only been started on a single phone, and not for longer than 16 hours.
- The kernel that OPPO ships has newer code for charging and the touch panel, which OPPO has not published. This kernel has the code of the published source instead, apart from the two settings described in [Charging and touch panel](#charging-and-touch-panel).
- The hints by which OPPO and MediaTek favour certain apps and CPUs have no effect while flow is on.
- CPUs run at a higher frequency when idle or nearly idle than with the default scheduler, which can cost battery life and produce heat.
- A single long computation spends less time on the fast cores than with the default scheduler.
- The CPU weights of cgroups have no effect while flow is on.

## See also

- [flow-cpusched-mi4ag](https://github.com/galpt/flow-cpusched-mi4ag), the same scheduler for the Xiaomi Mi Router 4A Gigabit Edition v1
- [CFS scheduler](https://docs.kernel.org/scheduler/sched-design-CFS.html) in the Linux kernel documentation
- [Capacity-aware scheduling](https://docs.kernel.org/scheduler/sched-capacity.html) in the Linux kernel documentation

## License

flow-cpusched-reno5f patches the Linux kernel, and is therefore available under the same license, the [GNU General Public License, version 2 only](LICENSE).
