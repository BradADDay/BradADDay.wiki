# Introduction

Here is a collection of useful tips and tricks for Linux operating systems.

I currently use Linux Mint 22.3 x86_64.

# How to enable hibernate in Linux Mint

## Verify current swap status

Check the current status of the swapfile (or partition). It should be at least the size of your RAM.

```
swapon --show
```

You can check the size of your RAM and available swap space with 

```
free -h
```

## Create a swap file

To create a swapfile first turn off any current swap space

```
sudo swapoff -a
```

Next create a new swap file using

```
sudo dd if=/dev/zero of=/swapfile bs=1G count=20
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

where `bs=1G count=20` produces a swap file 20GB in size

## Calculate the physical resume offset

When using a swap file, we need to find where in the partition it starts. We find the exact block the kernel needs to resume from using the `resume_offset`.

```
sudo filefrag -v /swapfile
```

Take the first entry under `physical_offset`, for example see below. Here we take `38465536`.

```
Filesystem type is: ef53
File size of /swapfile is 34359738368 (8388608 blocks of 4096 bytes)
 ext:     logical_offset:        physical_offset: length:   expected: flags:
   0:        0..    2047:   38465536..  38467583:   2048:            
   1:     2048..    4095:   78874624..  78876671:   2048:   38467584:
   2:     4096..    6143:   83492864..  83494911:   2048:   78876672:
   3:     6144..    8191:   72503296..  72505343:   2048:   83494912:
```

We also need to get the swapfile partitiion name. With the above setup this will be the name of the root (`/`) partition

```
df -h
```

The UUID here was `/dev/nvme0n1p6`.

## Kernel/Bootloader configuration

First edit the GRUB parameters

```
sudo nano /etc/default/grub
```

and edit the `GRUB_CMDLINE_LINUX_DEFAULT` line to add the resume partition and offset, it should look something like this.

```
GRUB_CMDLINE_LINUX_DEFAULT="resume=/dev/nvme0n1p6 resume_offset=38465536 quiet splash"
```

After this run

```
sudo update-grub
```

to update the grub parameters.

Next we add the initramfs hook, which tells the kernel to mount the hibernate image when booting

```
echo "RESUME=/dev/nvme0n1p6 resume_offset=38465536" | sudo tee /etc/initramfs-tools/conf.d/resume
sudo update-initramfs -u
```

## Enable the hibernate UI button

We can now add the hibernate ui button by opening the following file

```
sudo nano /etc/polkit-1/rules.d/10-enable-hibernate.rules
```

and pasting the following

```
polkit.addRule(function(action, subject) {
    if (action.id == "org.freedesktop.login1.hibernate" ||
        action.id == "org.freedesktop.login1.hibernate-multiple-sessions") {
        return polkit.Result.YES;
    }
});
```

## Test hibernate

Run 

```
sudo systemctl hibernate
```

to test the hibernate functionality.