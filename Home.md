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

4. Install the Cooker
    ```bash
    $ cook setup --wok
    ```
5. Try to Cook the _m4_ package
    ```bash
    $ cook m4
    ```

6. If everything goes right, your environment is ready to cook some packages.

More details in [Slitaz Guide](http://doc.slitaz.org/en:guides:start).