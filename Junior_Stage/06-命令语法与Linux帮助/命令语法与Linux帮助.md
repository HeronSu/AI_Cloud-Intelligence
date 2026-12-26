[🏠 返回本阶段首页](../../01-Linux-Cloud-Ops-Junior.md#️-本阶段主要学习内容) / [📁 返回文件管理与文件系统](../Indexes/02-文件管理与文件系统.md)
# Linux语法三要素

## 三要素

- 命令（command）
- 选项（option）：为了更好的描述这个命令
- 参数（argument）

  

## 语法格式

- 命令、选项、参数这三个部分，每个部分中间用空格隔开
```bash
ls -l -a #等价于ls -la

ls -la

ls --help #代表一个整体，不可拆分
```

![[Pasted image 20260914202522.png]](assets/Pasted%20image%2020260914202522.png)

> [!caution]
> 注意事项
> - 命令、选项、参数这三个部分，每个部分中间用空格隔开，不可连接在一起
> - **顺序一定是：命令、选项、参数**，顺序错了，命令无法执行
> - 当出现多个选项时，选项与选项之间空格隔开，也可以合并为一个
> - 当出现多个参数时，参数和参数之间空格隔开


# 查看帮助

> [!tip]
> - 不要试图使用记忆去记住一切
> - 学会使用不同级别的帮助资源


- 查看帮助主要有以下几种方式
```bash
# 方式1：--help，整页输出，在纯字符界面无法翻页
(command) --help

# 方式2：man帮助手册，分页输出，用户可以自行翻页
man (command）
```

## help

- 例如这里演示`useradd`命令的帮助
```bash
[root@rocky ~]# useradd --help
Usage: useradd [options] LOGIN
       useradd -D
       useradd -D [options]

Options:
      --badname                 do not check for bad names
  -b, --base-dir BASE_DIR       base directory for the home directory of the
                                new account
      --btrfs-subvolume-home    use BTRFS subvolume for home directory
  -c, --comment COMMENT         GECOS field of the new account
  -d, --home-dir HOME_DIR       home directory of the new account
  -D, --defaults                print or change default useradd configuration
```

>[!note]
>下面做具体解释

- 前面提到过，语法三要素，命令选项参数，`useradd`是命令；`[options]`表示选项，而且可以接上多个选项，`[]`表示可选，也可以省略；`LOGIN`大写，表示是必带的参数，**不能省略**
```bash
Usage: useradd [options] LOGIN
```

还有一种形式，`[OPTION]...`也可以表示接上多个选项，`[FILE]...`表示接上多个文件
```bash
Usage: ls [OPTION]... [FILE]...
```

这里的表述其实是不准确的，`<>`表示必选项，不可省略，但是这里对应`passwd`命令而言，是可选项。
```bash
Usage: passwd [OPTION...] <accountName>
```

- 而fdisk的帮助，查询得到的语法部分参数`<disk>`，表示必需参数。对磁盘分区，是必须要加上磁盘的信息，例如/dev/sda，如果不加，就是缺少参数，命令会提示报错。那对于fdisk -l这样的搭配，又出现了`[<disk>...]`这样的搭配，可以省略
```bash
[root@rocky ~]# fdisk --help
Usage:

 fdisk [options] <disk>         change partition table
 fdisk [options] -l [<disk>...] list partition table(s)
```


>[!warning]
>如果无法准确判断是否为可选项，那么就去查看man手册，会更加准确一点
>```bash
>SYNOPSIS
>        passwd [-k] [-l] [-u [-f]] [-d] [-e] [-n mindays] [-x maxdays] [-w warndays] [-i inactivedays] [-S] [--stdin] [-?] [--usage] [username]
>```


## man

- 去man⼿册查询命令的帮助，⾥⾯记录了命令的作⽤、命令的语法、命令的选项、甚⾄man⼿册还会记录部分命令的案例等等

> [!tip]
> 这些man帮助手册本质上都是一堆压缩文件，在**`/usr/share/man`**目录下

![[Pasted image 20260914202916.png]](assets/Pasted%20image%2020260914202916.png)

- 下面呈现了各种命令的帮助手册文件
![[Pasted image 20260914202926.png]](assets/Pasted%20image%2020260914202926.png)

![[Pasted image 20260914202933.png]](assets/Pasted%20image%2020260914202933.png)


```bash
# 本质上就是将znew.1.gz文件进行了解压，然后看到了帮助手册
man 1 znew
```

- 可以通过下列命令查看`man`手册的帮助手册
```bash
man man
```

- `man`手册共分为九种类型
	1. 可执行程序或 Shell 命令
	2. 系统调用（内核提供的函数）
	3. 库函数（程序库内的函数）
	4. 特殊文件（通常在 `/dev` 下）
	5. 文件格式与约定，例如配置文件格式：`/etc/passwd`、`/etc/fstab`、`crontab`
	6. 游戏
	7. 杂项（宏包、约定、协议等）
	8. 系统管理命令（通常仅 root 使用）
	9. 内核例程（非标准）

```bash
The table below shows the section numbers of the manual followed by the types of pages they contain.

1   Executable programs or shell commands
2   System calls (functions provided by the kernel)
3   Library calls (functions within program libraries)
4   Special files (usually found in /dev)
5   File formats and conventions, e.g. /etc/passwd
6   Games
7   Miscellaneous (including macro packages and conventions), e.g. man(7), groff(7)
8   System administration commands (usually only for root)
9   Kernel routines [Non standard]
```

>[!note]
>并不是每一个章节，都需要我们去关注，通常查询命令帮助，主要是第一（命令帮助），第五（具体文件帮助，例如`/etc/passwd`）和第八章节（超级管理员帮助），其他的基本上不会涉及到

![[Pasted image 20260914203006.png|369]](assets/Pasted%20image%2020260914203006.png)


![[Pasted image 20260914203059.png|677]](assets/Pasted%20image%2020260914203059.png)

> [!tip]
> `man`帮助手册中是针对不同人群去查看的，有的是给用户看的，有的是给开发者看的，此处不做过多解释

  

- 以`date`命令为例，查看`man`帮助手册
![[Pasted image 20260914203909.png|673]](assets/Pasted%20image%2020260914203909.png)

- `NAME`：解释该命令是用来干什么的。用来打印或者设置系统时间和日期
```bash
NAME
       date - print or set the system date and time
```


- `SYNOPSIS`：显示命令语法。
```bash
SYNOPSIS
# 两个语法中的`[]`的部分代表可选部分,...表示列表,表示可以有多个选项
       date [OPTION]... [+FORMAT]
# 这个命令中存在多个可选项，[-a|-b|-c] : 三选一
       date [-u|--utc|--universal] [MMDDhhmm[[CC]YY][.ss]]
```

```bash
# SOURCE DEST 这样的大写字母表示必选项
cp [OPTION]... [-T] SOURCE DEST
```

- `DESCRIPTION`：具体选项描述
```bash
DESCRIPTION
       Display the current time in the given FORMAT, or set the system date.

       Mandatory arguments to long options are mandatory for short options too.

       -d, --date=STRING
              display time described by STRING, not 'now'

       --debug
              annotate the parsed date, and warn about questionable usage to stderr
#-f、--file分别对应选项的短格式和长格式，长格式的存在是为了方便用户去理解选项的意思，而短格式是为了简化写法，方便用户使用
       -f, --file=DATEFILE
              like --date; once for each line of DATEFILE

```


- `EXMAPLES`：给出一些命令的例子，可以仿照这些例子去执行命令
```bash
EXAMPLES
       Convert seconds since the epoch (1970-01-01 UTC) to a date

              $ date --date='@2147483647'

       Show the time on the west coast of the US (use tzselect(1) to find TZ)

              $ TZ='America/Los_Angeles' date

       Show the local time for 9AM next Friday on the west coast of the US

              $ date --date='TZ="America/Los_Angeles" 09:00 next Fri'
```

- `man -f <command>`等价于`whatis <command>`，显示这个命令是干啥的 
```bash
[root@rocky ~]# whatis useradd
useradd (8)          - create a new user or update default new user information
[root@rocky ~]# man -f useradd
useradd (8)          - create a new user or update default new user information
```


- `man -k` 关键字，根据关键字搜索手册。如果搜索不出来，使用`mandb`命令建立man手册的索引信息
```bash
# 如果出现下列提示信息，尝试更新一下man索引
[root@rocky ~]# man -k 'useradd'
useradd: nothing appropriate.
```

```bash
[root@rocky ~]# man -k 'useradd'
useradd: nothing appropriate.
```

- 另有：查询软件的帮助⽂档，在我们系统上安装了软件之后，⼤部分的软件安装过程中会释放软件的帮助⽂档存放在`/usr/share/doc`

> [!tip]
> 如果一个命令不会用，可以通过以下的思路查询
> 1. 先查询 `--help` ，查看命令的介绍和语法以及选项有哪些
> 2. 再查询`man`手册，有详细的介绍和选项介绍，有的手册中还记录命令的案例
> 3. 最后使用info查询，如果man手册没有则使用info手册

