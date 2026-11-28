<pre>
<b>
/                      -    Root of the whole file system tree - Everything else<br>
├── bin                -    Essential user commands - ls, cp, cat<br>
├── boot               -    Kernel, initramfs and boot loader files - vmlinuz, grub/<br>
├── dev                -    Device files - /dev/sda, /dev/null<br>
├── etc                -    System-wide configuration	- /etc/fstab, /etc/ssh/<br>
│   ├── passwd<br>
│   ├── hostname<br>
│   ├── hosts<br>
│   └── ssh<br>
├── home               -    Users’ home directories - /home/sanket<br>
│   ├── sanket<br>
│   └── vipul<br>
├── lib                -    Shared libraries and kernel modules - libc.so.6, modules/<br>
├── media              -    Mount points for removable media - /media/sanket/USB<br>
├── mnt                -    Temporary mount point for admins - /mnt/backup<br>
├── opt                -    Add-on software packages - /opt/google/chrome<br>
├── proc               -    Virtual file system: processes and kernel info - /proc/cpuinfo<br>
├── root               -    Home directory of the root user - /root/.bashrc<br>
├── run                -    Runtime data since the last boot - PID files, sockets<br>
├── sbin               -    System administration commands - fdisk, ip<br>
├── srv                -    Data served by this system - /srv/www, /srv/ftp<br>
├── sys                -    Virtual file system: devices and drivers - /sys/class/net<br>
├── tmp                -    Temporary files, often cleared at boot - Session files<br>
├── usr                -    Installed programs, libraries and docs - /usr/bin, /usr/share<br>
│   ├── bin<br>
│   ├── lib<br>
│   ├── local<br>
│   └── share<br>
└── var                -    Variable data: logs, caches, spools - /var/log, /var/lib<br>
    ├── log<br>
    ├── cache<br>
    ├── tmp<br>
    └── www<br>
</b>
<br>
<br>
</pre>


<b>/</b>

Every path on a Linux system starts at /. Only the root user can create or delete entries directly under it. Don’t confuse the root directory / with /root, which is the root user’s home directory.


<b>/bin</b>

/bin holds the basic commands every user needs, even in single-user or rescue mode: ls, cp, mv, cat, bash and similar. On current distributions /bin is a symbolic link to /usr/bin


<b>/boot</b>

/boot contains what the system needs before the kernel starts: the Linux kernel (vmlinuz-*), the initial RAM disk (initrd.img-* or initramfs-*) and the GRUB configuration in /boot/grub or /boot/grub2. On UEFI systems the EFI system partition is usually mounted at /boot/efi. <b>Don’t delete files here by hand; let the package manager remove old kernels.</b>

<b>/dev</b>

Linux represents hardware and some special devices as files. /dev/sda and /dev/nvme0n1 are disks, /dev/sda1 is a partition, /dev/null discards anything written to it, /dev/zero returns zero bytes, and /dev/random and /dev/urandom return random data.

<b>/etc</b> 

/etc is where system-wide configuration lives, as plain text files: /etc/fstab (file systems to mount), /etc/passwd and /etc/group (users and groups), /etc/hosts, /etc/ssh/sshd_config, /etc/nginx/ and so on. Programs don’t store binaries here. 

<b>Back up /etc before you make big changes, because it holds most of what makes your server yours.</b>

<b>/home</b>

Each regular user gets a directory under /home, such as /home/rahul, which ~ expands to in the shell. Personal files and per-user settings (hidden dot files like ~/.bashrc and directories like ~/.config) live here.


<b>/lib, /lib64 </b>

Shared libraries needed by the programs in /bin and /sbin, such as the C library, live in /lib. 64-bit libraries are in /lib64 on Fedora and RHEL, and in /lib/x86_64-linux-gnu on Debian and Ubuntu.


<b>/media</b>

Desktop environments mount USB drives, SD cards and DVDs here automatically, usually as /media/<username>/<label>. Some distributions use /run/media/<username> instead.


<b>/mnt</b>

/mnt is for file systems an administrator mounts by hand for a short time, for example a backup disk or an NFS share while you copy data: For permanent mounts, create a dedicated directory (such as /data or /srv/backup) and add it to /etc/fstab.

<b>/opt</b>
Self-contained third-party software that isn’t part of the distribution goes in /opt, each package in its own directory, for example /opt/google/chrome or a vendor’s monitoring agent. Its configuration belongs in /etc/opt and its variable data in /var/opt.

<b>/proc</b>

/proc is a virtual file system. Nothing in it is stored on disk; the kernel generates the contents when you read them. Each running process has a directory named after its PID, and files such as /proc/cpuinfo, /proc/meminfo and /proc/uptime report system information. 

<b>Some files under /proc/sys can be written to change kernel settings, which is what sysctl does.</b>

<b>/root</b>

The home directory of the root account. It sits directly under /, not in /home, so root can still log in when /home is on a separate partition that isn’t mounted.

<b>/run</b>

/run was added in FHS 3.0. It’s a tmpfs (memory-based) file system that holds data describing the running system since the last boot: PID files, Unix sockets and lock files. Its contents disappear at every reboot. The older /var/run and /var/lock are now symlinks to it.

<b>sbinb</b>

/sbin holds commands for system administration, such as fdisk, mkfs, ip, reboot and fsck. Most need root privileges.

<b>/srv</b>

Data that this machine serves to others, such as website files, FTP content or Git repositories, can go in /srv, for example /srv/www or /srv/git

<b>/sys</b>

Like /proc, /sys (sysfs) is virtual. It exposes the kernel’s view of devices, drivers and buses in a structured tree. For example, /sys/class/net lists network interfaces and /sys/block lists block devices. Tools like udev and lsblk read from here.

<b>/tmp</b>

Any user or program can write temporary files to /tmp. Don’t store anything there that you need to keep. Many systems mount /tmp as tmpfs in RAM, so it’s emptied at every reboot.

<b>Use /var/tmp for temporary files that should survive a reboot. Run findmnt /tmp to see how your system mounts it.</b>

<b>/usr</b>

Despite the name, /usr isn’t for user files. It contains the bulk of the installed operating system and is meant to be read-only and shareable:

<b>/usr/bin</b> – most user commands
<b>/usr/sbin</b> – non-essential admin commands
<b>/usr/lib</b> – libraries and internal program files
<b>/usr/include</b> – C header files for development
<b>/usr/share</b> – architecture-independent data: documentation, man pages, icons, timezone data
<b>/usr/local</b> – software you compile or install yourself, outside the package manager. It has its own bin, lib, etc and share, so make install doesn’t overwrite distribution files.


