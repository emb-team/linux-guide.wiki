#X11/Wayland


##简介
Wayland 是 Linux 的一个新的图形接口协议，目的是替代有 25 年历史的 X11 Server。
Wayland 是一个桌面的显示服务器协议和在Linux上实做这个协议的软件库。它是一个自由软件专案,采用MIT许可证释出，于2008年由 Intel 开放源代码技术中心 (Open Source Technology Center, OSTC) 的成员 Kristian Høgsberg 所发起的。
作者声称“每一个显示画面皆是完美的，我的意思是应用程序将能充分地去控制图形的显示，使我们完全无法察觉任何的撕裂、延迟、重画及闪烁”。Wayland使得Compositor能够与应用程序和视频硬件直接交互。应用程序在它们自己的缓冲区中进行图形渲染。这样一来，窗口管理器就变成了一个显示管理服务，专门负责渲染那些屏幕上的程序。这比X Window系统中的窗口管理器要更简单，高效。
现有的Compositor例如Compiz,KWin和Mutter对Wayland都有着不同程度的支持。

##历史
Kristian Høgsberg，一个专注于Linux图形开发的软件工程师，在2008年发起了Wayland project。当时他在Red Hat工作，现在他在英特尔。
Wayland是自由软件，它的库(libwayland-server和libwayland-client)以MIT License授权，示例程序和Compositor一开始以GPLv2授权。现在整个Project都是以MIT License授权的了。直到2010年11月份，Wayland还仅仅只能在intel，AMD，Nvidia的开源驱动上运行。
“Wayland”这个名字来自于Wayland,MA。据说Høgsberg是在开车穿过那个小镇时得到灵感的。

##媒体关注
Phoronix 于 2008 年 11 月发表了一篇标题为“Wayland: A New X Server For Linux”的文章，[4]披露 Wayland 这项新的项目。Kristian 通过他的博客对此关注作出回应，他告示大众 Wayland 并非一个新的 X server 而是一个显示服务器，并声明这个新兴的项目尚处于未成熟的阶段。



#Qt/Gtk/C#介绍