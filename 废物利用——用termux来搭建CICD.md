本文适合有旧手机不想卖又不想吃灰的群众，CICD的概念本章并不涉及。

我为什么写这个？因为我的旧手机太多，用不到，弃之可惜，写技术文章也希望通过写技术文章来帮到一些和我一样的伙计。

我有一台360N4A，3G内存，但是我已经不用它了，它的性能依然不错，我就在想：我能不能通过它来实现一套CICD，方便我日后的使用。

有以下的几个前提步骤

- 资料转移
- 手机重置
- 下载termux

资料转移：通过资料转移将旧手机不可告人的秘密转移到存储介质（即：u盘、移动硬盘等）

手机重置：通过手机重置能去掉一些用不到的应用

termux：此架构是基于termux来实现的。

为什么选用termux？

相比linuxdelopy，占用的内存更少，更容易上手，也不用root和科学上网。

---

当你完成以上三个步骤，就可以开启我们的CICD之旅。（当然我这套东西理论上是有毛病的）

termux 可以用apt和pkg来进行包管理。我个人推荐采用pkg来进行相关操作，在执行以下步骤时，git是我们的基础，请执行以下命令来安装git。
```
pkg install git
```

安装成功以后执行

```
git clone https://github.com/legiorange/hightermux
```

### 使用hightermux快速搭建可用环境

目前以[Anlinux](https://github.com/EXALAB/AnLinux-App)为基础进行拓展

使用的方法也很简单，通过cd命令进入相关目录，随后执行想要的系统的shell脚本，执行./start-?(系统名) 的相关脚本来进入该系统。

优点是可以同时操作多种不同的操作系统。

里面内置了cpolar的安装脚本，我也很推荐采用cpolar来通过tcp连接进行NAT内网穿透

通过内置的ssh脚本，你可以快速，简洁的添加你的公钥，开启termux会自动运行sshd，默认端口8022

以上脚本文件，我写的都非常非常非常的简单，来方便小白理解，修改，个性化。

该项目中没有增加ohmyzsh美化termux，如果需要可以自行增加

--- 
### 简单的开始

进入hightermux/ssh目录，将rsa公钥写入该文件，可直接替换。

（可选）fork该项目到您的git repo中，上传rsa公钥，覆盖该文件，并将项目设为private防止公钥泄露，下载至termux中

（可选）快速的操作如：将公钥上传到git中private项目中覆盖termux中的文件，下载到termux中

（可选）直接与电脑连接，或用局域网工具，网盘等将文件上传或下载至termux的文件夹中

以上只要完成一个，就可以使用ssh文件夹下的脚本。

脚本的使用方式 ./ +.sh文件

    如发现无法执行，可通过 chmod +x ./?.sh 来赋予执行权限

执行完毕之后，安装cpolar，登录网站的dashboard获取身份验证，运行验证命令后，并执行

```
./cpolar tcp -region=cn 8022
```

随后可通过putty等工具连接termux，本章不详细介绍如何使用工具连接termux
 
---

### 本文中CICD所使用的技术架构

- [Gogs](https://github.com/gogs/gogs)
- [Gocd](https://www.gocd.org/)
- [udocker](https://github.com/indigo-dc/udocker)

[Gogs](https://github.com/gogs/gogs)，国人出品，一款简单类似gitlab的轻量级项目管理工具，采用go语言编写。

[Gocd](https://www.gocd.org/)，一款免费开源的CI/CD服务，媲美jenkins，由Server和Agent组成，采用java编写。

Gogs和Gocd对内存的压力不大，效率也很好，能基本的实现持续交付，自动测试，部署，对我来说也十分新鲜，毕竟类似jenkins并且免费开源的产品并没有很多。

由于安卓底层的问题在termux中不能很好地支持docker，通过chroot可以解决docker的安装————也就是我所说的udocker

采用udocker这项技术的缺点是难以对容器进行管理，并不像docker-compose那样方便，但是使用同样的操作和docker镜像。（命令从docker变为udocker）

---

### 如何去安装？

我们需要用到两种不同的操作系统

Fedora和Ubuntu（在测试中因为跑起来稳定一点，个人推荐，也可以用alpine代替）

fedora可以安装[Gogs](https://github.com/gogs/gogs)

Ubuntu可以安装[Gocd](https://www.gocd.org/)


安装的详细文档在：
https://gogs.io/docs/installation/install_from_source

dedora采用dnf（对，你没看错）进行包管理。

通过dnf来安装一些必要的组件如

```
dnf install git golang curl wget

```

【在次步骤前可以更换aarch64的镜像源】 在6月16日会增加gogs以及gocd的安装脚本(推荐使用sqlite3)，以及如何配置gogs（官网也有）

通过dnf包管理器安装的go版本是1.12，也推荐大家通过fedora去执行一些go语言的相关操作。

---

### Gocd

Gocd需要Server和Agent，安装脚本（单机）将在6月16日时上传至github。

本章不涉及Gocd的使用讲解

ubuntu安装go_server:

https://docs.gocd.org/current/installation/installing_go_server.html

Agent 同上

启动gogs（默认端口3000）后可以通过gocd（默认端口8153）消息钩子设置实现持续集成，通过Agent进行持续构建，部署。

在部署中会使用udocker，使用起来和docker相似，故不做讲解，推荐使用alpine:3.9的docker镜像，其容器只需要5MB，节省内存。

---

    太忙了 鸽到下个星期


各位可使用neofetch来简单的查看内存占用情况，此CICD只适合小型项目，前端项目，或单个项目的部署，除非可以更好的容器管理，如果手机的内存为4G并且root，可以尝试使用linuxdelopy构建alpine镜像并通过docker三件套进行docker容器的管理。

