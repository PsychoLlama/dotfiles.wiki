Every once in a while I run out of space on `/boot` and hit an error like this:

```
Using systemd-run to switch configuration.
$ systemd-run -E LOCALE_ARCHIVE -E NIXOS_INSTALL_BOOTLOADER= --collect --no-ask-password --pipe --quiet --service-type=exec --unit=nixos-rebuild-switch-to-configuration --wait /nix/store/8p12y9891lxcl6y1pgvph1s4xxnk44nd-nixos-system-ava-25.05.20250801.59e6964/bin/switch-to-configuration switch
Traceback (most recent call last):
  File "/nix/store/hmsr2zhw1k3496fwgcbv1a4jsv9jxhc8-systemd-boot/bin/systemd-boot", line 431, in <module>
    main()
  File "/nix/store/hmsr2zhw1k3496fwgcbv1a4jsv9jxhc8-systemd-boot/bin/systemd-boot", line 414, in main
    install_bootloader(args)
  File "/nix/store/hmsr2zhw1k3496fwgcbv1a4jsv9jxhc8-systemd-boot/bin/systemd-boot", line 378, in install_bootloader
    raise e
  File "/nix/store/hmsr2zhw1k3496fwgcbv1a4jsv9jxhc8-systemd-boot/bin/systemd-boot", line 367, in install_bootloader
    write_entry(*gen, machine_id, bootspec, current=is_default)
  File "/nix/store/hmsr2zhw1k3496fwgcbv1a4jsv9jxhc8-systemd-boot/bin/systemd-boot", line 165, in write_entry
    kernel = copy_from_file(bootspec.kernel)
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/nix/store/hmsr2zhw1k3496fwgcbv1a4jsv9jxhc8-systemd-boot/bin/systemd-boot", line 157, in copy_from_file
    copy_if_not_exists(store_file_path, f"{BOOT_MOUNT_POINT}{efi_file_path}")
  File "/nix/store/hmsr2zhw1k3496fwgcbv1a4jsv9jxhc8-systemd-boot/bin/systemd-boot", line 68, in copy_if_not_exists
    shutil.copyfile(source, dest)
  File "/nix/store/h097imm3w6dpx10qynrd2sz9fks2wbq8-python3-3.12.11/lib/python3.12/shutil.py", line 273, in copyfile
    _fastcopy_sendfile(fsrc, fdst)
  File "/nix/store/h097imm3w6dpx10qynrd2sz9fks2wbq8-python3-3.12.11/lib/python3.12/shutil.py", line 164, in _fastcopy_sendfile
    raise err from None
  File "/nix/store/h097imm3w6dpx10qynrd2sz9fks2wbq8-python3-3.12.11/lib/python3.12/shutil.py", line 150, in _fastcopy_sendfile
    sent = os.sendfile(outfd, infd, offset, blocksize)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
OSError: [Errno 28] No space left on device: '/nix/store/1lb1kfm1dhq1q7rny03s15wnr0wii4vr-linux-6.12.40/bzImage' -> '/boot/EFI/nixos/1lb1kfm1dhq1q7rny03s15wnr0wii4vr-linux-6.12.40-bzImage.efi'
Failed to install bootloader
warning: error(s) occurred while switching to the new configuration
```

It happens rarely enough that I always forget how to fix it. I google around and always find [this discourse thread](https://discourse.nixos.org/t/no-space-left-on-boot/24019).

## Short Answer

Put this in your config:

```nix
nix.gc = {
  automatic = true;
  options = "--delete-older-than 30d";
};
```

It'll never happen again.

## Long Answer

I tried that option and didn't like it. I'm on a laptop. GC can't run when it's hibernating, which means the queued job starts the first time I open my laptop. Everything grinds to a halt because IO is choked.

So I turned off the service and decided to run it manually.

This is the command to fix it:

```nushell
sudo nix-collect-garbage --delete-older-than 30d
```

The key is `sudo`; running it as user won't clear the boot entries.

After it runs, you'll be able to `nixos-rebuild switch` successfully. It's possible to do this in a recovery shell, but I don't remember the exact steps. Probably something similar.

## Why it happens

`/boot` accumulates boot records. In order to boot older generations, it needs resources for every generation. From what I can tell the activation script looks at all the generation roots and copies everything it can find. Too many generations, too many resources, `/boot` runs out of space :boom:

Running GC deletes those generations and the next rebuild replaces boot with a lighter file set.