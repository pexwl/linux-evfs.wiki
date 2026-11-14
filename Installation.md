## Prerequisites
### Debian-based (Debian, Ubuntu)

```sh
sudo apt-get install libncurses5-dev gcc make git exuberant-ctags bc libssl-dev rsync
```

### RedHat-based (RedHat, Fedora, CentOS)
```
sudo yum install gcc make git ctags ncurses-devel openssl-devel rsync
```

## Building the Kernel Once
1. Download the linux source archive linux-6.8.0 from [kernel.org](kernel.org). Put the source code archive in ~/dev. (You can put it anywhere you like, but we would use this path for this tutorial)

   ```sh
   cd ~/dev
   wget https://www.kernel.org/pub/linux/kernel/v6.x/linux-6.8.tar.gz
   ```

2. Extract the source code

   ```sh
   tar -xvf linux-6.8.tar.gz
   ```

3. Make the default configuration once

   ```sh
   cd linux-6.8
   make defconfig
   ```

4. Change your configuration

   ```sh
   make nconfig
   ```

   enable building F2FS, EXT4.

5. Build the kernel

   ```sh
   make
   ```

   or if you are on a multi-processor machine where X is the cores you want to use

   ```sh
   make -jX
   ```

6. Install the kernel

   > You may need to add `sudo` before the install command if you do not have permission to install the kernel.

   ```sh
   make install
   ```
   
   Before going in to the next steps, please reboot and check the latest kernel build and installation is successful.

## Installing eVFS into the kernel
1. Clone the source code

   ```sh
   cd ~/dev
   git clone https://github.com/pexwl/linux-evfs.git
   ```

2. Copy the eVFS source code to linux kernel

   ```sh
   LINUX_SRC=../linux-6.8
   rsync -av --exclude={'.*.swp','.*.swo'} linux-6.8/* $LINUX_SRC/.
   ```

3. Re-run the kernel configuration to also build eVFS

   ```sh
   cd $LINUX_SRC
   make nconfig
   ```

   find eVFS under the file system menu and enable it

4. Build

   ```sh
   x=$(expr $(nproc) - 1)
   if [ "$x" -le 1 ]; then
       x=1
   fi
   echo "using $x cores"
   make -j$x
   ```

5. Install the kernel

   ```sh
   sudo make headers_install INSTALL_HDR_PATH=/usr
   sudo make install
   ```

4. Reboot

   ```sh
   sudo reboot
   ```

5. Run the bash testing script (as an example we run `ialloc.sh` which allocates an inode)

   ```sh
   cd ~/dev/evfs/
   test/ialloc.sh
   ```

## Enabling Kernel Debugging
Below are some useful resources you can refer to.
- [**Turning on Kernel Flags**](https://www.kernel.org/doc/html/v6.8/dev-tools/kgdb.html)
- [**Debugging with QEMU**](https://www.redhat.com/zh-tw/blog/debugging-kernel-qemulibvirt)

## References
- [KernelBuild - Linux Kernel Newbies](https://kernelnewbies.org/KernelBuild)

