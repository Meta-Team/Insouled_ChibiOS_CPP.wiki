在新版CPP工程中我们引入了shell，通过串口以命令行的方式与程序交互。本文将介绍如何安装并配置Mac（Linux）下的超级终端Minicom。

# 安装
使用Homebrew安装minicom。
```bash
brew install minicom
```

# 配置

首先需要确保串口已能成功连接PC（通过USB转TTL模块或蓝牙模块能）。

运行```ls /dev/tty.*```或```ls /dev/cu.*```，找到对应的串口设备。一般而言，在Mac下，一个串口设备会有cu和tty两个版本，日常使用时两个均可，具体区别可参考[serial port - MacOS: what's the difference between /dev/tty.* and /dev/cu.*? - Stack Overflow](https://stackoverflow.com/questions/8632586/macos-whats-the-difference-between-dev-tty-and-dev-cu)。这里以USB转TTL CP102模块对应的设备/dev/cu.SLAB_USBtoUART为例。

初次使用，输入```minicom -s```进入配置。

![IMAGE](resources/7424AADFDF9181BEBC17DD447A720F0B.jpg)

使用上下键切换至“Serial port setup"，按回车键进入。

按A，切换到Serial Device，改为/dev/cu.SLAB_USBtoUART，按回车返回。

按F，将Hardware Flow Control改为No，按按回车返回。

按E可设置波特率。

![IMAGE](resources/C4BD9C2D07E6D4F51CF80DF6B56BC392.jpg)

再次回车返回设置页面，进入“Save setup as.."

输入配置名称保存，这里使用的是“CP102_115200”。

![IMAGE](resources/7BDDCE99B2827E8D94676E3C57408337.jpg)

Exit退出设置，minicom启动。

下次启动时，使用```minicom CP102_115200```即可直接使用这个配置文件。

PS: 串口是独占设备，如果此时有其他软件正在使用这个串口则minicom不能打开串口。

之后在CLion的内嵌终端中也可以直接调用minicom进行串口调试了。

![IMAGE](resources/3CD53043EEDEC017D19F982834DB4CA7.jpg)