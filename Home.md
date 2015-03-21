Welcome to the slitaz-receipts wiki!

### How to contribute:

1. Create a New Virtual Machine on VirtualBox.

2. Install Slitaz

3. Install dev tools
    ```bash
    $ tazpkg recharge
    $ tazpkg get-install slitaz-toolchain
    $ tazpkg get-install mercurial
    ```

    If you have to upgrade all the packages try:
    ```bash
    $ tazpkg up --install
    ```

4. Install the Cooker
    ```bash
    $ cook setup --wok
    ```
5. Clone the wok repository in slitaz(user) directory
    ```bash
    $ cd /home/slitaz
    $ hg clone http://hg.slitaz.org/wok
    ```

6. Try to Cook the _m4_ package
    ```bash
    $ cook m4
    ```

If everything goes right, your environment is ready to cook some packages.

Optional: You can clone this git repository in Slitaz. ([hints](https://github.com/yuripourre/slitaz-receipts/wiki/Cloning-the-git-repository))

-----------------------------------------------------
#### Slitaz x64

If you have problems to use it with VirtualBox getting a AMD-V Error:
```
AMD-V is being used by another hypervisor. (VERR_SVM_IN_USE).
VirtualBox can't enable the AMD-V extension. Please disable the KVM kernel extension, recompile your kernel and reboot (VERR_SVM_IN_USE).
```

Based on [http://askubuntu.com/a/407777](http://askubuntu.com/a/407777)
```
sudo killall VBoxSVC
export VBOX_HWVIRTEX_IGNORE_SVM_IN_USE=true
VirtualBox
```

or

Follow: [http://www.dedoimedo.com/computers/kvm-virtualbox.html](http://www.dedoimedo.com/computers/kvm-virtualbox.html).

##### For AMD Processors
Unloading the kernel modules:
```bash
$ /sbin/rmmod kvm_amd
$ /sbin/rmmod kvm 
```
Reloading modules:
```bash
$ /sbin/insmod /lib/modules/`uname -r`/kernel/arch/x86/kvm/kvm.ko
$ /sbin/insmod /lib/modules/`uname -r`/kernel/arch/x86/kvm/kvm-amd.ko
```


##### For Intel Processors
Unloading the kernel modules:
```bash
$ /sbin/rmmod kvm_intel
$ /sbin/rmmod kvm 
```
Reloading modules:
```
$ /sbin/insmod /lib/modules/`uname -r`/kernel/arch/x86/kvm/kvm.ko
$ /sbin/insmod /lib/modules/`uname -r`/kernel/arch/x86/kvm/kvm-intel.ko
```

More details in [Slitaz Guide](http://doc.slitaz.org/en:guides:start).