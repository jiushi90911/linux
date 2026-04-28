# linux
一些关于ubuntu的笔记
Linux
层级关系用/，windows用\
一.安装vmtools
apt 安装 open-vm-tools（推荐 ✅）
适合所有新版 Ubuntu（18.04/20.04/22.04/24.04）
打开终端（Ctrl+Alt+T）
更新源并安装：
sudo apt update
sudo apt install open-vm-tools open-vm-tools-desktop -y
重启生效：
sudo reboot
功能：自动分辨率、剪贴板共享、文件拖拽、共享文件夹
方
二.目录结构
1.bin 指令
2.dev 管理设备，硬件
3.etc 存放配置文件
4.Home  家目录
5.lib 动态库
6.lib64 也是库文件
7.opt  安装软件
8./uer  安装后的软件
9.tmp  临时文件夹
10.var  变量，，日志就放在这
三.远程登录
 Xshell：远程登录到linux的软件
XFtp5：上传和下载文件软件
四.vi和vim
1.一般，可使用快捷键
2.编辑，按ioar键进入，可编辑
3.命令行模式，可以提供你相关指令
4.:w         # 保存
5.:q         # 退出
6.:wq        # 保存并退出
7.:q!        # 强制退出不保存
8. :s/old/new/      " 只替换当前行的【第一个】old
:s/old/new/g     " 替换当前行的【所有】old
:%s/old/new/g    " 替换【整个文件所有行】的所有 old  # 全局替换
9.快捷键：
 yy拷贝当前行，dd删除当前行，在文件中查找某个单词：命令行下/关键字
设置和取消行号：命令行下：set nu和：set noun
编辑/etc/profile文件：G到末行，gg到首行，将光标移动到某一行：数字+shift+g
五.关机与重启
1.Shutdown
 shutdown -h now 现在关机
 shutdown -h 1   一分钟后关机
 shutdown -r now  现在重启
2.halt关机，和上面作用一样
3.reboot现在重启
4.sync把内存的数据同步到磁盘
六.用户的登录与注销
1. 当用户创建成功时，会自动创建与用户同名的家目录，用useradd -m 用户名创建
2.也可以通过useradd -m -d 指定目录 新的用户名，来创建并指定家目录
3.给用户修改密码：passwd 用户名
4.删除用户
1）保留家目录：userdel 用户名
2）用户与用户所在的家目录也删：userdel -r 用户名
3）退出root：exit
5.查询用户信息
   id 用户名
   显示：用户id号，所在组的id号，组名称
6.切换用户
权限不够就用su
Su - 用户名
查看当前用户：who am i
7.组的管理
1）增加组：groupadd 组名
2）删除组：groupdel 组名
3）添加用户时直接加上组：useradd -m -g 用户组 用户名
4）修改用户的组：usermod -g 要改到的组名 用户名
5）用户配置文件（用户信息所在）：/etc/passwd
   组配置文件（组信息）：/etc/group
   口令配置文件（密码和登陆信息）：/etc/shadow
七.实用指令
1.运行级别：查看默认运行级别（目标）：systemctl get-default
设置：  systemctl set-default multi-user.target   # 级别3
systemctl set-default graphical.target    # 级别5
1）0：关机
2）1：单用户（对于找回密码非常有用）
3）2：多用户无网络服务
4）3：多用户有网络服务
5）4：保留
6）5：图形界面
7）6：重启
2.切换到指定运行级别
init 数字
面试题：如何找回root密码：思路：进入单用户，修改root的密码
打开虚拟机linux，进入前摁enter ，输入e，光标高亮移动到第二行再输入一个e，然后空格再输入一个1，回车后再输入一个b，回车后就可以修改密码了
3.Linux命令行基础
当我们对某个指令不熟悉时，可以使用帮助指令
Man命令或配置文件
command [-options] [parameter]   命令本身，命令选项，命令参数，【】是可选非必填
Ifconfig查看/配置网卡ip，子网掩码，MAC地址
4.文件目录类指令
1)ls的作用是列出目录下的内容
不使用选项和参数，以平埔形式列出当前工作目录下的内容
-a选项  全部显示包括隐藏文件
-l选项   列表形式，并展示更多信息
-h选项  显示文件大小的单位，和-l一起使用
2)cd的作用是切换工作目录
cd ..表示回到上一级目录，可以后面再跟相对路径，例如：cd ../home
无选项只参数—切换，无参数无选项—回home
3)pwd的作用是查看当前工作目录
无选项无参数
4)mkdir 创建目录
mkdir 名称  在当前目录下创建一个文件夹
mkdir 名称一 名称二    可以同时创建多个
-p 递归创建多层目录
-m 创建时直接设置权限
5）rmdir 删除空目录
rmdir 要删除的空目录
如果要删除一个非空目录：rm -rf 要删除的非空目录
6）touch指令创建空文件文本文档：touch 文件名（xxx.txt），可一次性创建多个文件
7）cp指令拷贝
单个文件 ：cp 被拷贝的文件 要拷贝到的目录
整个目录拷贝到另一个目录下：cp -r 要拷贝 拷贝到
\cp -r 要拷贝 拷贝到       强制覆盖之前的
8）rm删除文件或目录
rm 文件   m -f 文件（无提示）
rm -r 目录      rm -rf 目录（强制删除，无提示）
9）mv移动文件与目录或重命名
在当前目录改文件名：mv 原名 新名   eg：mv a.txt b.txt
移动：mv 文件 目录
10）cat指令查看文件内容（只读）
cat 文件
-n 显示行号
cat -n /etc/profile | more      一页一页展示，按空格出下一页
11）more查看文件，是基于VI编辑器的文本过滤器
more 文件     翻页用空格，一行一行用enter
12）less查看文件（较快）不会直接显示一整个文件
less 文件
13）>指令与>>指令（>写入，输出重定向，会覆盖原文件。>>追加，在原文件末尾写入）
ls -l>文件（显示的内容写入文件，文件存在则覆盖，不存在则建立）
ls -al>>文件（显示的al的内容追加到文件）
cat 文件1>文件2
echo “内容”>>文件
cal显示日历
14）echo指令输出内容到控制台
15）head指令显示文件的开头部分
head 文件 默认查看文件前10行
head -n 数字 文件 查看文件前“数字”行
16）tail指令输出文件尾部内容
tail 文件（默认文件后10行）
tail -n 数字 文件
tail -f 文件  （实时追踪该文档的所有更新，工作中常用）
17）In指令软链接
In -s 原文件或目录 软链接名字（给原文件或目录加一个软链接，可通过软链接访问）
删除：rm -rf 软链接名字
18）history指令查看已经执行过的历史命令，也可以执行历史命令
history 直接显示所有历史
history 数字  显示最后”数字”历史指令
!数字 执行历史编号为“数字”的指令
5.时间日期类指令
1）date指令显示当前日期
date 显示当前时间
date +%Y  显示当前年份  
date +%m  显示当前月份
date +%d  显示当前哪一天
date +“%Y-%m-%d %H:%M:%S”  显示当前年月日时分秒 
2）date指令设置日期
date -s 字符串时间   date -s “2026-4-21 18:54:22”
3）cal指令查看日历
cal 显示当前年月日历
cal 年份   显示整年日历
4）find指令查找文件与目录
find 查找的范围 -name 文件名  按照文件名字查找
find  目录  -user 用户名  按照拥有者查找某目录下某用户的文件
find  目录 -size +20M   查找某目录下大于20m的文件
          -20M              小于20m
          20M                 等于20m

k要写小写
5）locate指令搜索文件  可快速定位 需要建立locate数据库，且管理员得定期更新
locate 文件名
6）|管道符表示将上一个指令的结果传递到下一个指令
7）grep指令过滤查找
cat 文件名 | grep -n 内容    在文件中找xxx并显示，且显示行号
-i忽略大小写
8）压缩与解压缩
gzip 文件名       压缩为.gz文件，原文件不会保留
gunzip 文件.gz  解压.gz文件
zip指令压缩 ：zip -r 文件名.zip(自己取的) 目录   （递归压缩将目录下所有文件压缩，保留原文件）
unzip指令解压：unzip -d 要解压到的目录 要解压的zip文件
tar指令压缩与解压：-c产生.tar打包文件，-v显示详细信息，-f指定压缩后的文件名，-z打包同时压缩，-x解包.tar文件
压缩多个文件 ：tar -zcvf 取名.tar.gz 文件 文件...
目录下所有文件打包：tar -zcvf 取名.tar.gz 目录
解压到当前目录：tar -zxvf 要解压的.tar.gz
解压到指定目录： tar -zxvf 要解压的.tar.gz -C 目录    C必须大写
八.组管理
文件有所有者，所在组，其它组的概念
1.查看所有者，所在组：ls -alh
2.修改文件所有者 chown 用户名 文件名 （组不改变）
3.修改文件所在组：chgrp 组名 文件名
4.修改用户的组：usermod -g 要改到的组名 用户名
九权限
1.



第一个表示文件类型：‘-’普通文件，d：目录，l：软链接，c：字符设备（键盘，鼠标），b:块文件和硬盘；第二部分“rw-”：文件所有者的权限，r读和w写，x执行；第三部分”rw-“：文件所在组的用户的权限；第四部分”r--“：文件其他组的用户的权限；第五部分数字：1）如果是文件，表示硬链接个数，如果是目录表示子目录个数；用户；组；文件大小，如果是目录则显示4096；文件最后的修改时间；

2rwx也可以用数字表示，r=4，w=2，x=1；
rwx 在文件：r表示可读可查看，w表示可修改，但不能删，能删的前提是对该文件所在目录有写权限，x可执行；rwx在目录：r表示可读取可查看，w表示可修改，可以在目录内创建修改和删除重命名目录，x表示可以进入该目录

3.chmod修改权限
1）+增加权限，-减小权限，=变更权限
u所有者，g所在组，o其他人，a所有
eg：chmod u=rwx，g=rx，o=rx 文件或目录
   chmod u-w 文件名或目录名
2）用数字
eg：chmod 755 文件名或目录   =上面那个
4.chown修改文件所有者
1)chown newuser 文件
2)chown newuser：newgroup 文件
3)-R 递归整个目录
5.chgrp修改文件所在组
chgrp newgroup 文件或目录
十.crond任务调度，指定时间执行命令或脚本
如果只是简单的任务，可以不用写脚本，直接在crontab中加入任务即可，如果是复杂的，需要写脚本（shell）
设置：crontab -e
*/1 * * * * ls -l /etc/ > /tmp/to.txt
第一个“*”是分钟，往后依次一天中的第几小时，一个月中的第几天，一年中的第几月，一周中的星期几
*表示任何时间，“，”代表不连续时间比如“0 8,12,16 * * *”表示每天八点十二点十六点执行，“-”表示连续时间，“*/n”表示多久运行一次
crontab -r 终止任务调度
crontab -l  查看任务调度
service crontab restrat  重启任务调度
十一磁盘分区 挂载
Linux 分区 
原理介绍
1) Linux 来说无论有几个分区，分给哪一目录使用，它归根结底就只有一个根目录，一个独立且唯一的文件结构。Linux 中每个分区都是用来组成整个文件系统的一部分。
2) Linux 采用了一种叫“载入”的处理方法，它的整个文件系统中包含了一整套的文件和目录，且将一个分区和一个目录联系起来。这时要载入的一个分区将使它的存储空间在一个目录下获得。

- Linux分区
## 硬盘说明
1) Linux硬盘分IDE硬盘和SCSI硬盘，目前基本上是SCSI硬盘
2) 对于IDE硬盘，驱动器标识符为“hdx~”，其中“hd”表明分区所在设备的类型，这里是指IDE硬盘了。“x”为盘号（a为主盘，b为主从属盘，c为辅助主盘，d为辅助从属盘），“~”代表分区，前四个分区用数字1到4表示，它们是主分区或扩展分区，从5开始就是逻辑分区。例如，hda3表示为第一个IDE硬盘上的第三个主分区或扩展分区，hdb2表示为第二个IDE硬盘上的第二个主分区或扩展分区。
3) 对于SCSI硬盘则标识为“sdx~”，SCSI硬盘是用“sd”来表示分区所在设备的类型的，其余则和IDE硬盘的表示方法一样。

lsblk查看分区挂载情况  （下面更详细） 
lsblk -f  查看分区挂载情况  显示：分区情况，分区类型，唯一标识，挂载点

虚拟机增加硬盘步骤 1
在【虚拟机】菜单中，选择【设置】，然后设备列表里添加硬盘，然后一路【下一步】，中间只有选择磁盘大小的地方需要修改，至到完成。然后重启系统（才能识别）！
虚拟机增加硬盘步骤2
分区命令 fdisk /dev/sdb    开始对 /dev/sdb 分区 
m 显示命令列表
p 显示磁盘分区 同 fdisk -l
n 新增分区
d 删除分区
w 写入并退出
说明：开始分区后输入 n，新增分区，然后选择 p，分区类型为主分区。两次回车默认剩余全部空间。最后输入 w 写入分区并退出，若不保存退出输入 q。
虚拟机增加硬盘步骤3
格式化磁盘
命令：mkfs -t ext4 /dev/sdb1
其中 ext4 是分区类型
虚拟机增加硬盘步骤5
永久挂载：通过修改 /etc/fstab 实现挂载
添加完成后执行 mount -a 即刻生效
删除挂载：umount /挂载点# 或umount /dev/设备名

磁盘情况查询：df -h
查询指定目录的磁盘占用情况
du / 目录
  -| 查询指定目录的磁盘占用情况，默认为当前目录
  -s 指定目录占用大小汇总
  -h 带计量单位
  -a 含文件
  -max-depth=1 子目录深度

磁盘使用指令
统计/home文件夹下文件的个数
ls -l /home | grep “-” | wc -1
统计/home文件夹下目录的个数
ls -l /home | grep “d” | wc -1
统计/home文件夹下文件的个数，包括子文件夹
ls -lR /home | grep “d” | wc -1
以树状显示目录结构
tree 目录结构

十二网络配置
1.查看网络ip和网关
查看虚拟网络编辑器，编辑->虚拟网络编辑器->可以修改ip
natsetting查看网关
2.设置自动连接网络

Ip可能会变
3.设置静态ip
1）ip a查看网卡
2）ip route | grep default查看网关地址
3）查看配置文件名：ls /etc/netplan/
4）编辑netplan文件：sudo nano /etc/netplan/00-installer-config.yaml
network:
  version: 2
  renderer: networkd   # 服务器版用 networkd；桌面版可改为 NetworkManager
  ethernets:
    ens33:             # 改成你之前 ip a 看到的网卡名
      dhcp4: false     # 关闭 DHCP
      addresses:
        - 192.168.184.130/24   # 你想要的那个固定 IP
      routes:
        - to: default
          via: 192.168.184.2    # 改成你的网关地址
      nameservers:
        addresses: [8.8.8.8, 114.114.114.114]
应用配置：保存文件（nano 按 Ctrl+O，回车，再 Ctrl+X 退出），然后执行：
sudo netplan apply
重启网络管理器：sudo systemctl restart NetworkManager
最后验证：ip a show ens33
十三.进程管理
1.介绍：在LINUX中，每个执行的程序（代码）都称为一个进程。每一个进程都分配一个ID号。
每一个进程，都会对应一个父进程，而这个父进程可以复制多个子进程。例如www服务器。
每个进程都可能以两种方式存在的。前台与后台，所谓前台进程就是用户目前的屏幕上可以进行操作的。后台进程则是实际在操作，但由于屏幕无法看到的进程，通常使用后台方式执行。
一般系统的服务都是以后台进程的方式存在，而且都会常驻在系统中。直到关机才结束。
2.显示系统执行的进程
ps -aux
用户名，进程id，占用cpu情况，占用内存，使用的虚拟内存 ，使用的物理内存，使用的终端，当前进程的状态s是休眠r是运行d是短期等待z是僵死进程t是被追踪或被停止的进程，启动时间，占用cpu的总时间，进程执行时的命令行
ps 显示的信息选项：
| 字段    | 说明    |
|---|---|
| PID    | 进程识别号    |
| TTY    | 终端机号    |
| TIME    | 此进程所消耗 CPU 时间    |
| CMD    | 正在执行的命令或进程名   |
ps -a 显示终端所有的进程信息
ps -u以用户的格式显示进程信息
ps -a 显示后台进程运行的参数
ps -ef 以全格式显示所有进程，查看父进程
3.停止进程
kill [选项] 进程号（功能描述：通过进程号杀死进程）kill -9 进程号  强制停止
killall 进程名称（功能描述：通过进程名称杀死进程，也支持通配符，这在系统因负载过大而变得很慢时很有用）  加a*就是停止所有以a开头的
常用选项：
-9 表示强迫进程立即停止
eg ：可以用kill sshd的进程号停掉远程登录
查看树状进程 pstree -p 显示进程的pid   -u显示进程的用户
4.服务管理也叫守护进程
查看服务名：
方式一：setup->系统服务
方式二： systemctl list-unit-files --type=service  列出系统中所有服务的单元文件及其状态
ls /etc/systemd/system/    systemd 的用户自定义单元文件目录
旧版：ls -l /etc/init.d/  服务名称
systemctl  start或stop或restart或status或enable 服务名   这是临时生效的，重启后是原样
telnet 测试端口是否监听和访问   在另一机子里：telnet ip 端口
nc -zv 目标IP 端口   测试目标主机的某个端口是否开放/可达
ss -tlnp  查看本机正在监听的端口和服务
命令	特点	适用场景
nc -zv IP 端口	轻量、快速、只测 TCP	快速测试、脚本中使用
telnet IP 端口	交互式、需手动退出	手动测试、还能发送数据
nmap IP -p 端口	功能强大、支持多种扫描	全面扫描、安全审计
ss -tlnp	查看本机监听的端口	本机排查服务
curl -v IP:端口	测试 HTTP 服务	Web 服务专用
5.服务的运行级别
查看或者修改默认级别：
vi /etc/minttab
Linux 系统有 7 种运行级别(runlevel)：常用的是级别 3 和 5：
- **运行级别 0**：系统停机状态，系统默认运行级别不能设为 0。否则不能正常启动
- **运行级别 1**：单用户工作状态，root 权限，用于系统维护，禁止远程登陆
- **运行级别 2**：多用户状态(没有 NFS)，不支持网络
- **运行级别 3**：完全的多用户状态(有 NFS)，登陆后进入控制台命令行模式
- **运行级别 4**：系统未使用，保留
- **运行级别 5**：X11 控制台，登陆后进入图形 GUI 模式
- **运行级别 6**：系统正常关闭并重启，默认运行级别不能设为 6，否则不能正常启动
chkconfig指令 （已被取代）
1）查看服务：chkconfig --list | grep xxx
==  chkconfig 服务名 --list
2）chkconfig --level 5 服务名 on或off  在服务名运行级别为5的情况下要不要自启动 
替代关系对照表
功能	旧命令(SysVinit)	新命令(systemd)
列出所有服务及自启状态	chkconfig --list	systemctl list-unit-files --type=service
开启开机自启	chkconfig <服务名> on	sudo systemctl enable <服务名>
关闭开机自启	chkconfig <服务名> off	sudo systemctl disable <服务名>
检查是否开机自启	chkconfig --list <服务名>	systemctl is-enabled <服务名>
添加服务到管理	chkconfig --add <服务名>	通常不需要，systemd 自动识别单元文件
从管理中删除	chkconfig --del <服务名>	sudo systemctl disable <服务名>（然后删除单元文件）
设置指定运行级别	chkconfig --level 35 <服务名> on	sudo systemctl set-default <目标> 或其他配置方式
6.动态监控进程
top ：top 与 ps 命令很相似。它们都用来显示正在执行的进程。Top 与 ps 最大的不同之处，在于 top 在执行一段时间可以更新正在运行的的进程。
top 进入，完后按u，输入用户名可指定用户监控，按k ，输入进程号可删除某进程号
交互指令：N按pid大小排序，M按内存大小排序，P按cpu情况排序
按q推出
top -d 秒数   设置刷新时间
7.查看网络情况netsat
-an  按一定顺序排列输出
-p 显示哪个进程在调用
8.包管理
sudo apt update          # 更新软件源
sudo apt install xxx     # 安装软件（代替 yum install）
sudo apt install xxx --reinstall  重新安装包
sudo apt -f install  修复安装
sudo apt build-dep xxx  安装相关的编译环境
sudo apt upgrade  更新已安装的包
sudo apt remove xxx      # 卸载
sudo apt remove xxx --purge  #卸载包，包括配置文件
sudo apt search xxx      # 搜索
sudo apt show xxx   #获取包的相关信息
apt list --installed     # 查看已装软件
dpkg -l	             #查看已装包	
dpkg -S /bin/ls        #文件属于哪个包
dpkg -i pkg.deb	             #安装本地包文件
dpkg -i xxx.deb          # 手动安装 deb 包（类比 rpm -ivh）
dpkg -L xxx              # 查看包装了哪些文件（类比 rpm -ql）
 
sudo apt-get dist-upgrade  升级系统
  sudo apt-cache depends package  了解使用该包依赖哪些包
  sudo apt-cache rdepends package  查看该包被哪些包依赖
  sudo apt-get source package  下载该包的源代码
