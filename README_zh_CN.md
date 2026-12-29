# flow-cpusched-reno5f

| [English](README.md) | [Bahasa Indonesia](README_id_ID.md) | **简体中文** |
|---|---|---|

**flow-cpusched-reno5f**是一个只适用于一款手机的内核补丁，即OPPO Reno5 F（CPH2217）。该手机的Linux 4.19.191内核默认使用经联发科（MediaTek）和OPPO扩展的完全公平调度器（CFS，英语：Completely Fair Scheduler）作为CPU调度器，本补丁使它按照[scx_flow](https://github.com/galpt/scx_flow_new/tree/archive/5.3.19) 5.3.19默认模式的方式作出决策。

每个任务都会根据其对延迟的敏感程度获得一个分数。任务被唤醒时，会使用空闲的CPU，或者接管明显不那么敏感的任务所占用的CPU；如果两者都没有，则按照由分数得出的虚拟截止时间排队等待。简短的交互式工作优先使用手机的快速核心，长时间的计算则优先使用慢速核心。

这项改动直接编译在内核中，因此flow从手机开机时就已生效，无需加载程序，也无需启动服务。它的姊妹项目[flow-cpusched-mi4ag](https://github.com/galpt/flow-cpusched-mi4ag)为一款路由器实现了同样的功能。

> [!NOTE]
> 本内核在**一部手机**上进行了测试，从2026年12月27日起在其上运行了16个小时。已测试的内容见[验证](#验证)。构建得到的只是单独的内核镜像，而不是可以直接刷入的文件，本文的任何内容都不应被视为刷机说明。

## 目录

- [与默认CPU调度器的比较](#与默认cpu调度器的比较)
- [硬件](#硬件)
  - [验证](#验证)
- [安装](#安装)
- [使用](#使用)
  - [开启和关闭flow](#开启和关闭flow)
  - [统计信息](#统计信息)
- [设计](#设计)
  - [内置于fair调度类](#内置于fair调度类)
  - [队列](#队列)
  - [快速核心与慢速核心](#快速核心与慢速核心)
  - [CPU频率](#cpu频率)
  - [切换](#切换)
  - [任务组](#任务组)
  - [与原版的区别](#与原版的区别)
- [从源代码构建](#从源代码构建)
  - [源代码](#源代码)
  - [驱动模块](#驱动模块)
  - [充电与触摸屏](#充电与触摸屏)
  - [图形驱动](#图形驱动)
  - [发行版](#发行版)
- [局限](#局限)
- [参见](#参见)
- [许可证](#许可证)

## 与默认CPU调度器的比较

这款手机的联发科Helio P95有两个快速核心和六个慢速核心。手机的反应速度不仅取决于任务何时获得CPU，还取决于获得的是哪一种核心。

下表显示了一个简短的任务在其运行时间中有多大比例是在快速核心上度过的。该任务经常休眠，每次只运行片刻，同时有若干任务在不间断地进行计算。测量在具有六个慢速CPU和两个快速CPU的模拟器中进行，使用同一个内核，分别开启和关闭flow。

| 进行计算的任务 | Flow | 默认调度器 |
|---|---|---|
| 无 | 100% | 0% |
| 两个 | 100% | 0% |
| 六个 | 99% | 0% |

默认调度器则把快速核心分配给了长时间的计算。这对单个繁重的计算有利：它有99%的时间在快速核心上运行，而使用flow时为56%。

在简短任务等待CPU的时间上，flow并不占优势。当16个任务使全部八个CPU保持忙碌时，使用flow的中位数为0.33–0.35 ms，默认调度器为0.31 ms；第99百分位数则分别为0.64–0.74 ms和0.57 ms。模拟器比手机慢得多，因此这些数值只能相互比较。

## 硬件

本补丁只支持一款手机，即型号为CPH2217的OPPO Reno5 F，它采用联发科MT6779系统单芯片，市场名称为Helio P95。内核源代码是OPPO为MT6779上的ColorOS 13所发布的版本。

OPPO还以几乎相同的名称销售其他手机，其中一些采用完全不同的系统单芯片。为错误的手机构建的内核可能导致手机无法启动。

### 验证

移植后的代码被构建到该手机的内核中，并用同一份源代码构建到用于QEMU模拟器的内核中。以下各项是在计算机上检查的。

- 对于1000万组随机输入，计算公式得出的结果与scx_flow的原始代码相同。
- 在40秒的高负载期间，没有任务卡住。其间，flow被开启或关闭了489次，CPU被下线再上线278次，被隔离194次。
- 内核的锁检查器没有报告任何与flow有关的问题。
- 16个线程读取统计信息超过10万次，同时flow被反复开启和关闭，统计信息始终正确。
- 该手机的内核可以在加入补丁后成功构建，其导出符号的全部13,147个版本都与未加补丁时相同。
- OPPO固件`CPH2217_11_F.72`中的12个驱动模块（包括Wi-Fi、蓝牙、GPS和FM收音机的模块）所要求的符号版本与内核所具有的相同。模拟器中的内核接受了所有这些模块，但其中FM收音机的模块随后因没有收音机芯片而停止。

随后，该内核在一部版本号为`CPH2217_11_F.72`的CPH2217上启动，并在手机上检查了以下各项。

- Android完全启动，flow处于开启状态。
- 加载的驱动模块与使用OPPO内核时相同。
- 两张SIM卡的移动数据、Wi-Fi、GPS、USB充电和触摸屏均工作正常。
- 相机、声音、通话、蓝牙、指纹识别，以及熄屏十分钟后的唤醒，在首个启动的版本上均工作正常。[图形驱动](#图形驱动)更新之后，并未重新检查其中的每一项。
- 锁屏密码界面在那次更新之前显示异常，现在显示正常。

电池续航、较长时间内的温度、FM收音机以及连续数天的稳定性尚未经过测试。

## 安装

没有可以直接安装的文件。发行版中的`Image.gz`只是压缩后的内核。手机启动的则是完整的启动镜像，其中还包含ramdisk和设备树，而且只有在解锁引导加载程序之后，手机才会接受经过修改的启动镜像。解锁会清除手机上的所有数据。[验证](#验证)中的手机运行的是OPPO同一版本的启动镜像，其中只替换了内核。

安装flow之后，应当避免更新手机的固件（即ColorOS）。更新可能会用OPPO的原版内核替换本内核，此后手机将在没有flow的情况下运行。`/proc/self/sched_flow`的第一行可以显示flow是否仍然存在，因为使用OPPO的内核时没有该文件。

## 使用

Flow无需配置。可以随时读取其状态，无需root权限：

```sh
head -n 1 /proc/self/sched_flow
```

由flow作出决策时，该行以“on”结尾；由默认调度器作出决策时，则以“off”结尾。

### 开启和关闭flow

`kernel.sched_flow`这一sysctl参数会立即生效，无需重启。Android只允许root shell使用它：

```sh
echo 0 > /proc/sys/kernel/sched_flow   # 默认调度器
echo 1 > /proc/sys/kernel/sched_flow   # flow，启动时即开启
```

### 统计信息

文件`/proc/self/sched_flow`会输出一个表格，列出flow自启动以来作出的决策。无需root权限，即可在手机上的终端应用中或通过`adb shell`读取：

```sh
cat /proc/self/sched_flow
```

以下是手机启动三分钟后的输出：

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

只有在flow开启时，计数器才会变化。该文件每秒最多更新一次，因此应用无法利用它来推测其他应用的活动时间。root shell还可以从`/proc/sys/kernel/sched_flow_stats`读取该表格，其内容始终是最新的。

- `PLACEMENT`部分统计的是：唤醒时直接送往某个CPU的任务、由CPU从队列中取出的任务，以及为排队的任务而被唤醒的空闲CPU。
- `SLICES`部分统计的是：任务获得新的时间片并继续占用CPU的次数、仍可运行时被停止的次数、被要求将CPU让给其他任务的次数，以及通过`sched_yield()`让等待中的任务运行的次数。
- `STARTED LATE`部分统计的是在应当开始运行的时间之后才开始运行的任务，并将对延迟敏感的任务与其他任务分开计算。
- `SCORES`部分显示的是当前状态，包括最近几个周期中延迟敏感度分数的平均值和最高值，以及任务被视为对延迟敏感所需达到的分数。

## 设计

本补丁在fair调度类（`kernel/sched/fair.c`）内部工作。该调度类的每个入口点都会先检查`kernel.sched_flow`。开启时，入口点会转到`kernel/sched/flow.h`；关闭时，则运行分支下方的原有代码。计算公式单独放在`kernel/sched/flow_calc.h`中，统计信息则放在`kernel/sched/flow_stats.h`中。

### 内置于fair调度类

sched_ext调度器用BPF编写，必须加载并保持运行。Linux 4.19早于sched_ext出现，因此相关逻辑被做成fair调度类的一部分，而该调度类始终存在。

### 队列

可以迁移的任务在一个由所有CPU共享的队列中等待，绑定到某个CPU的任务则在该CPU自己的队列中等待。两者都依据全系统统一的虚拟时钟，按虚拟截止时间排序。nice值决定了任务的CPU时间以多快的速度计费，也是其分数的一部分，但不会改变时间片的长度。

### 快速核心与慢速核心

Flow使用内核为每个CPU设定的算力。CPU时间按其间完成的工作量计算，因此快速核心上的一秒比慢速核心上的一秒计得更多。对延迟敏感的任务和经常休眠的任务会先从最快的CPU中寻找，长时间计算的任务则先从最慢的CPU中寻找。

### CPU频率

flow开启时，频率调节器`schedutil`的目标值由flow提供。与原版一样，忙碌的CPU请求全速运行，空闲的CPU则请求其算力的一半。

### 切换

写入`kernel.sched_flow`时，所有CPU会短暂停止，每个任务都会从一方的队列中取出，重置其调度状态，再放入另一方的队列。

### 任务组

与原版的默认模式一样，flow开启时任务组不分层级，因此cgroup的CPU权重不起作用。flow关闭时，它们照常工作。

### 与原版的区别

- 原版在每个时钟节拍（tick）进行的检查，在这里由一个定时器在有任务等待时每毫秒执行一次，因此不依赖内核的节拍频率，而这款手机的节拍频率为250 Hz。
- 可以迁移的任务所用的队列由整台机器共享，而不是由一个末级缓存共享。
- 在用户空间运行的部分被省略，可选的helicoprion模式也被省略。

## 从源代码构建

只需一个脚本即可下载所需的全部内容并构建内核：

```sh
git clone https://github.com/galpt/flow-cpusched-reno5f.git
cd flow-cpusched-reno5f
./build.sh
```

该脚本依次执行四个步骤：

1. 下载OPPO发布的内核和厂商模块，以及Google为Android发布的Clang编译器，各自使用固定的提交。
2. 应用补丁。`patches/0001-sched-fair-flow.patch`是调度器本身，`patches/0002-scripts-build-on-current-distributions.patch`使这个旧内核的脚本能够在当前的Linux发行版上运行。接下来的三个补丁使内核能够加载手机上已有的驱动模块，详见[驱动模块](#驱动模块)；第六个补丁更新[图形驱动](#图形驱动)。`patches/0007-mm-swap-do-not-map-stale-pages-from-zram.patch`采用后续版本所作的改动，修复了Linux 4.19的一个错误：当压缩内存中的同一页被同时读取两次时，程序得到的可能是零，而不是自己的数据。`patches/0008-sched-lock-the-runqueue-with-interrupts-off.patch`在启动初期持有调度器的锁时关闭中断，因为需要同一把锁的定时器中断可能使内核在此处挂起。`patches/vendor`中的补丁修改厂商文件，详见[充电与触摸屏](#充电与触摸屏)。
3. 使用`k79v1_64_defconfig`配置内核，其中第一个补丁启用了`CONFIG_SCHED_FLOW`，第三个补丁禁用了`CONFIG_MODULE_SIG_FORCE`。
4. 构建内核，并将其放在`work/out/arch/arm64/boot/Image.gz`。

欢迎参与贡献。有关硬件的报告应当写明测试所用的确切型号。

### 源代码

| 仓库 | 用途 |
|---|---|
| [android_kernel_oppo_mt6779](https://github.com/oppo-source/android_kernel_oppo_mt6779) | 内核 |
| [android_kernel_modules_oppo_mt6779](https://github.com/oppo-source/android_kernel_modules_oppo_mt6779) | 该系统单芯片的厂商文件 |
| [android_kernel_modules_oppo_mt6765](https://github.com/oppo-source/android_kernel_modules_oppo_mt6765) | 上述发布内容中缺少的厂商文件 |

OPPO以另一款采用相同系统单芯片的手机OPPO F19的名义发布了ColorOS 13的源代码。CPH2217自身在版本`CPH2217_11_F.72`中附带的配置与`k79v1_64_defconfig`启用了相同的选项。

### 驱动模块

Wi-Fi、蓝牙、GPS和FM收音机的驱动程序是手机上的独立模块，由OPPO为其自己的内核构建。OPPO发布的源代码来自2023年3月，而版本`CPH2217_11_F.72`来自2026年4月。仅用该源代码构建的内核，即使不含flow，也会拒绝12个模块中的九个。以下三个补丁解决了这一问题：

- `patches/0003-arm64-configs-accept-oppo-modules.patch`使内核接受用其未知的密钥签名的模块，因为只有OPPO拥有其模块的密钥。这样一来，内核就无法再判断此类模块是否被改动过。
- `patches/0004-net-fix-__dst_negative_advice-race.patch`是来自Linux 4.19.316的安全修复，它改变了这些模块所使用的一个结构体。
- `patches/0005-mmc-match-the-host-operations-of-the-phone.patch`为存储卡主控制器的操作增加了一个字段，OPPO的内核有该字段，而已发布的源代码中没有。

### 充电与触摸屏

手机的设备树不属于内核镜像，其中包含两项设置，OPPO的内核会遵循它们，而已发布的源代码并不识别。OPPO没有发布相应的代码，因此有两个补丁根据对版本`CPH2217_11_F.72`内核的反汇编重新加入了这些功能：

- `patches/vendor/0001-charger-lower-the-voltage-limits-as-the-phone-asks.patch`按照设备树给出的数值（40 mV）降低充电电压上限。这样，电池通常会充到4.395 V，与OPPO的内核相同，而不是4.435 V。
- `patches/vendor/0002-touchpanel-skip-the-suspend-when-the-bus-fails.patch`在熄屏过程中与触摸屏的连接失败时，使触摸屏保持原状。

两者都通过在计算机上以模拟数值运行被修改的函数进行了测试。使用这些补丁时，手机可以充电，触摸屏也工作正常，但电池充满时的电压和连接失败的情况尚未在手机上测试。

### 图形驱动

已发布的源代码所包含的PowerVR图形处理器驱动程序，其修订版本比版本`CPH2217_11_F.72`的内核中的更旧。手机的图形库使用了旧修订版本所没有的调用，锁屏密码界面因而曾显示异常。

`patches/0006-gpu-rgx-match-the-driver-of-the-phone.patch`更新了该驱动程序。代码来自三星为Galaxy A13发布的源代码，取自[GitHub上的一份副本](https://github.com/physwizz/A137f)，其驱动程序版本相同，即1.13 build 5776728。这些代码与OPPO内核的反汇编进行了比较，OPPO内核中没有的改动均被省略。驱动程序中针对该系统单芯片的部分仍是OPPO所发布的版本。

### 发行版

工作流`.github/workflows/build.yml`会为每个匹配`v*`的标签运行同一个脚本。它会将内核、内核的`SHA256SUMS`、记录提交、编译器和补丁的`BUILD_INFO.txt`、`.config`、符号版本以及许可证附加到一个草稿发行版中。只有当其补丁在真实手机上测试过后，草稿才会发布，这些补丁可以是一起测试的，也可以是作为其他内核的一部分测试的。发行说明会写明所附文件本身是否在手机上启动过。

该工作流还会附加由`source-archive.sh`打包的`flow-cpusched-reno5f-source.tar.xz`。其中包含内核的完整源代码，即本仓库以及OPPO三个仓库中的所有文件，因此即使这些仓库不再可用，仍然可以构建内核。在其中运行`build.sh`时，只会下载编译器。

## 局限

- 本内核只在一部手机上启动过，而且运行时间不超过16个小时。
- OPPO附带的内核含有更新的充电和触摸屏代码，而OPPO没有发布这些代码。除[充电与触摸屏](#充电与触摸屏)中所述的两项设置外，本内核使用的是已发布源代码中的代码。
- OPPO和联发科用来优先照顾特定应用和CPU的提示，在flow开启时不起作用。
- 与默认调度器相比，CPU在空闲或接近空闲时以更高的频率运行，这可能会缩短电池续航并产生热量。
- 与默认调度器相比，单个长时间的计算在快速核心上运行的时间更少。
- flow开启时，cgroup的CPU权重不起作用。

## 参见

- [flow-cpusched-mi4ag](https://github.com/galpt/flow-cpusched-mi4ag)，用于小米路由器4A千兆版v1的同一调度器
- Linux内核文档中的[CFS调度器](https://docs.kernel.org/scheduler/sched-design-CFS.html)
- Linux内核文档中的[算力感知调度](https://docs.kernel.org/scheduler/sched-capacity.html)

## 许可证

flow-cpusched-reno5f是对Linux内核的补丁，因此采用与其相同的许可证，即[GNU通用公共许可证，仅限第2版](LICENSE)。
