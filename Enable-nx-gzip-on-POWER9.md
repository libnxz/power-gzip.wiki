## Enable nx-gzip on Power9 machine

nx-gzip feature depends on firmware(skiboot) and kernel.
1. skiboot:
The skiboot should contain [this patch](https://github.com/open-power/skiboot/commit/ad8cdd0f83bf55e9717326afb7af6eeedb33e031)
(This patch is currently on upstream skiboot master branch).
2. Kernel:
nx-gzip kernel patch is not upstream yet. It has been merged in the
[powerpc/next branch](https://git.kernel.org/pub/scm/linux/kernel/git/powerpc/linux.git/log/?h=next).

There are patches for different kernel versions:
* 5.6: https://github.com/hmyneni/linux/tree/5.6-nx-gzip
* stable-5.0.15: https://github.com/hmyneni/linux/tree/stable-5.0.15-nx-gzip
* 4.19: https://github.com/hmyneni/linux/tree/4.19-nx-gzip-v2

In the config file, enable `CONFIG_PPC_VAS`, `CONFIG_CRYPTO_DEV_NX_COMPRESS`
and `CONFIG_CRYPTO_DEV_NX_COMPRESS_POWERNV`.

There is also branch based on Debian experimental, with Linux 5.6 available
[here](https://github.com/tuliom/linux-debian/tree/nxgzip/5.6).


### nx-gzip device permissions

In case of issues to access `/dev/crypto/nx-gzip`, it's suggested to:

1. Create the group `nx-gzip`.
2. Create the file `/etc/udev/rules.d/99-nx-gzip.rules` with the contents:
```
KERNEL=="nx-gzip", GROUP="nx-gzip", MODE="0660"
```
3. Add your user to group `nx-gzip`.


### Clearing the guard bit (advanced steps)

If something goes wrong, the system will enable a protection mechanism.
In the unlikely event this protection mechanism is activated, you'd have to
clear a GUARD bit in order to continue using the server.

#### LC912 (9006-12P) and LC922 (9006-22P)
Clearing the GUARD bit in Boston
1. Power down the system.
2. From another computer, execute the following commands:

```
ipmitool -I lanplus -U <user> -P <password> -H <your_bmc_address_or_name> raw 0x3A 0x1C       ;# Initiates the reprovision.
ipmitool -I lanplus -U <user> -P <password> -H <your_bmc_address_or_name> raw 0x3A 0x1D       ;# Verify the result is 00 indicating the prior command is complete.
ipmitool -I lanplus -U <user> -P <password> -H <your_bmc_address_or_name> mc reset cold       ;# Resets the BMC
```
3. Power on the system.

#### AC922 (8335-GTH and 8335-GTX)

On AC922 with the BMC off, run:

```
ls -l /var/lib/phosphor-software-manager/pnor/prsv/GUARD; rm /var/lib/phosphor-software-manager/pnor/prsv/GUARDAUTO
```

Then start back up the BMC normally.
