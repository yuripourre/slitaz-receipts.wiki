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

    If you have to upgrade the packages try:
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

Optional: You can clone this git repository. ([hints](https://github.com/yuripourre/slitaz-receipts/wiki/Cloning-the-git-repository))

More details in [Slitaz Guide](http://doc.slitaz.org/en:guides:start).