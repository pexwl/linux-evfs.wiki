## Prerequisites
### Building the Kernel
#### Debian-based (Debian, Ubuntu)

```sh
apt install libncurses5-dev gcc make git exuberant-ctags bc libssl-dev rsync
```

#### RedHat-based (Fedora, CentOS)
```
dnf install gcc make git ctags ncurses-devel openssl-devel rsync
```

### Building and Running Test Scripts

#### Debian-based

```sh
apt install python3 python3-dev python3-venv python3-pip e2fsprogs f2fs-tools 
```

#### RedHat-based
```sh
dnf install python3 python3-devel python3-pip e2fsprogs f2fs-tools
```

## Building the Kernel
1. Download the linux source archive linux-6.8.0 from [kernel.org](kernel.org). Put the source code archive in ~/dev. (You can put it anywhere you like, but we would use this path for this tutorial)

   ```sh
   cd ~/dev
   wget https://www.kernel.org/pub/linux/kernel/v6.x/linux-6.8.tar.gz
   ```

2. Extract the source code

   ```sh
   tar -xvf linux-6.8.tar.gz
   ```

3. Download eVFS

   ```sh
   cd ~/dev
   git clone https://github.com/pexwl/linux-evfs.git
   ```

4. Copy them into kernel

   ```sh
   LINUX_SRC=../linux-6.8
   rsync -av --exclude={'.*.swp','.*.swo'} linux-6.8/* $LINUX_SRC/.
   ```

5. Make the default configuration once

   ```sh
   cd linux-6.8
   make defconfig
   ```

6. Change your configuration

   ```sh
   make nconfig
   ```

   Enable building F2FS, EXT4; Find eVFS under the file system menu and enable it

7. Build the kernel

   ```sh
   make
   ```

   or if you are on a multi-processor machine where X is the cores you want to use

   ```sh
   make -jX
   ```

8. Install the kernel

   > You may need to add `sudo` before the install command if you do not have permission to install the kernel.

   ```sh
   make headers_install INSTALL_HDR_PATH=/usr
   make install
   ```
   
   Before building and running test cases, please reboot and check the latest kernel build and installation is successful.


## Building and Running Test Cases
1. Create and activate a python virtual environment

   ```sh
   cd ~/dev/evfs/test
   python3 -m venv .venv
   source .venv/bin/activate
   ```

2. Install test dependencies

   ```sh
   python3 -m pip install -r requirements.txt
   ```

3. Build the test cases

   ```sh
   python3 -m pip install -e .
   ```

4. Run a test case. In this example we test a block allocation in ext4

   ```sh
   python3 unit/ext4/balloc.py
   ```

   Alternatively, you can use pytest

   ```sh
   pytest unit/ext4/balloc.py -v -s
   ```


## Some useful resources

### Building the kernel
- [KernelBuild - Linux Kernel Newbies](https://kernelnewbies.org/KernelBuild)

### Debugging the kernel
- [Turning on Kernel Flags](https://www.kernel.org/doc/html/v6.8/dev-tools/kgdb.html)
- [Debugging with QEMU](https://www.redhat.com/zh-tw/blog/debugging-kernel-qemulibvirt)

### Writing test cases
- [Using CFFI](https://cffi.readthedocs.io/en/stable/using.html)
- [PyTest](https://docs.pytest.org/en/stable/)

