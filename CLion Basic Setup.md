本文将介绍CLion的基础配置，实现在CLion内编译、上传程序。

* OS: MacOS 10.13
* IDE: CLion 2018.1
* 测试工程: Insoulded\_ChibiOS\_CPP - RM_Board
* 测试环境：
    * RM开发板2017
    * ST-Link v2

# CMake、Make和CLion的协作

## CLion和CMake
CLion是**基于**CMake的IDE。CMake本质上只是一个命令行工具，不包含IDE，其各种配置都是在调用`cmake`时传入参数完成的。而CLion则是充当一个Warpper的角色，可以说是用户与CMake的中间层。

### CLion的配置
CLion会解析CMake的配置（CMakeLists.txt等），这些配置会影响CLion的代码检查、自动补全、代码重构、运行调试等各个功能。但同时，作为一个IDE，CLion也提供了其他图形化配置的方法（Preference、Configurations）。因此，在CLion中配置CMake可能有多种实现方式。例如配置ToolChain，有两种方法：
* CLion - Preference - Build, Execution, Deployment，在Toolchains选项卡中配置可执行文件、在CMake选项卡中选择对应的Toolchain。
* 也可以直接在CMake选项卡中的CMake option直接传入`-CTOOLCHAIN_FILE`指令。

![IMAGE](resources/1F5F3C308E10A1DDCCAECB50C747F4EB.jpg)

以上两种方法，最后均是在调用cmake时传入对应的指令，其本质是相同的。既然使用了IDE，我个人的喜好是尽可能利用IDE提供的配置。

## CMake与Make
正常来讲，CMake与Make间的关系应该是：用户配置CMake、用CMake生成Make的配置文件Makefile、然后再调用`make`进行编译。

但我们的情况又有特殊。我们的程序基于ChibiOS，而官方提供的源码是基于Make的！我也尝试过将Make移植到CMake，但这就需要移植各种复杂的编译参数，也不利于之后的维护。因此，我们采取的解决方案是——直接通过`ADD_CUSTOM_TARGET`调用`make`！

![IMAGE](resources/729482813783E1428133F18AA9023B2A.jpg)

这意味着什么呢？意味着CMake完全沦为使CLion正常工作的角色！CMake几乎完全没有参与真正的编译过程！

## 那...为什么要配置CMake

既然CMake不参与实际的编译过程，为何我们还要如此大费周章地配置CMake呢？正如之前所说，CLion的正常工作依赖于CMake的配置，如果没有配置CMake，CLion的自动补全、错误检查、代码重构、跳转等功能便不能正常使用，那我们选用CLion作为开发平台也就没有意义了。体验过CLion强大的功能之后，你会觉得这些努力都是值得的(≧▽≦)

**但请注意，这里配置的CMake都是“货真价实”的，即工具链是配置到位的，只是在我们这个工程中并没有用到它编译的功能。如果使用一个合适的CMakeLists.txt，是可以通过CMake进行交叉编译的。**

# Toolchain 工具链
工具链，就是一整套工具，形成从编译、链接、调试等一套完整的流程。这个工程使用arm-none-eabi工具链。

## 安装
Arm工具链可在Arm官网下载安装，本教程展示的是在Mac系统下安装arm-none-eabi工具链。在Mac系统下，为了方便起见，我们使用homebrew安装（尽管可能不是官方最新版）。

(Homebrew安装过程省略)

```bash
brew install px4/px4/gcc-arm-none-eabi
```

## 配置
### 1. 配置Toolchains
* CLion - Preference - Build, Execution, Deployment - Toolchains
* 添加一个Toolchain配置，命名为arm-none-eabi
* 将C Compiler, C++ Compiler和Debugger更换为arm-none-eabi（在文件选择窗口，可以按Cmd+Shift+G跳转）。

![IMAGE](resources/1600F4795BDF233191F680C56B3D4373.jpg)

### 2. 配置CMake
* 打开CMake选项卡，选中默认的Debug配置。
* 将Toolchain更改为刚刚添加的arm-none-eabi。
* 在CMake options处填入`-DCMAKE_EXE_LINKER_FLAGS="--specs=nosys.specs"`，否则toolchain将不能正常工作。

![IMAGE](resources/45A48DE4CEDEA538CBC58B9C2B955534.jpg)

### 3. 重新加载CMakeLists
一般CLion会自动测试工具链并重新加载CMake。如果没有，根据提示Reload或使用Tools - CMake - Reset Cache and Reload Porject。若工具链加载成功，CLion会有类似这样的提示：

![IMAGE](resources/3DF2EE46548C89A6B9E41A9B5153E096.jpg)

这个方法是通过IDE修改Toolchain配置，另有通过CMakeLists.txt修改配置的方法，具体不在此展开，详情可见[CMake Config Introduction](quiver:///notes/F1CB4F3F-A8A1-4BAF-80CD-D777CD2CB8F5)。

至此，CLion已经可以使用arm工具链编译程序了。在CLion的右上角有一个区域、其中依次是编译按钮、目标（target）选择、运行、调试等，如下图所示：

![IMAGE](resources/9B2ECE402CFA41FE88C666245678A1C3.jpg)

选中ch.elf，点击最左侧的编译按钮，如果编译成功，下方窗口会有类似的提示：

![IMAGE](resources/DD842B0A017428CB71EE35D9F505F687.jpg)

生成的可执行文件、符号文件等被放置在dev/.build文件夹中。

接下来，我们要配置CLion使其能够写入程序到开发板中。再次之前，我们需要了解另一个工具——OpenOCD。

# OpenOCD
OpenOCD全称是Open On-Chip Debugger，是一个开源的单片机工具，配合仿真器（adapter）使用，提供烧录程序、reset单片机、远程调试等功能。

我们使用OpenOCD上传程序到单片机上。之后我们还将使用OpenOCD配合dbg工具进行调试。

使用OpenOCD时需要根据芯片、仿真器、用户需求等制定参数，具体参数再次不做深究，详情可见[OpenOCD Introduction](quiver:///notes/B49687CA-E7D7-4047-8321-9653C0C18FC1)。本工程中适用于RM2017开发板的配置文件为`config/RM_Board_2017.cfg`，调用OpenOCD的命令也已写在`.sh`文件中。

## 安装
OpenOCD是一个开源、跨平台的工具。在Mac上，我们依然使用homebrew安装。

```bash
brew install openocd
```

## 编辑CLion Configurations

### 1. 从CLion右上角Target的下拉菜单中选择Edit Configuration.
### 2. 选中ch.elf，改名为ST-Link，Excuteable中选中`config/openocd_write.sh`

![IMAGE](resources/E7167D930C8B68C1CC68857359E4120E.jpg)

这个脚本将调用OpenOCD将编译后的可执行文件上传至单片机，并重置。

至此，我们就可以通过点击这个运行按钮实现在CLion中**一键编译、上传**程序了！

如果程序上传成功，会有类似这样的提示：

![IMAGE](resources/D27266B1D09BFAD86E17B713463E4D72.jpg)

如果上传失败，将是这样的：

![IMAGE](resources/2AE7AE66C4A871E621112D00D75BE7D0.jpg)

此时需要检查开发版是否有供电、接线是否正常。

另一个target——clean_make则是调用make的clean命令，清理编译产生的文件。

# 让我们做个比较
操作完以上的配置工作后，我们能够通过CLion**一键**编译程序、**一键**烧录程序，并使用CLion**内置**的调试窗口显示信息，而之后还将实现IDE内的调试功能。相比起来，如果我们使用另外一套方案，例如：VSCode写代码+Keil编译+FlyMCU烧录，则每次上传程序所需要做的步骤将会多很多。你或许会觉得没什么，但当你需要频繁写入程序（例如调参）时，你就会体会到有一套得心应手的工具是多么重要了。