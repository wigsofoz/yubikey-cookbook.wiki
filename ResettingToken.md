# Resetting the Yubikey NEO

## Problem

You have a Yubikey NEO that you need to hard reset so that you can reuse the hardware.  You likely do not have the current
management PIN.

## Solution

Try locking up the PIV applet prior to trying a reset.

1. Install version 0.1.2 or newer of the [yubico-piv-tool](https://developers.yubico.com/yubico-piv-tool/)
1. Ensure the device is locked up by deliberately failing the PIN checks:
```
yubico-piv-tool -a verify-pin -P 9876
yubico-piv-tool -a verify-pin -P 9876
yubico-piv-tool -a verify-pin -P 9876
yubico-piv-tool -a verify-pin -P 9876
yubico-piv-tool -a change-puk -P 9876 -N 999999
yubico-piv-tool -a change-puk -P 9876 -N 999999
yubico-piv-tool -a change-puk -P 9876 -N 999999
yubico-piv-tool -a change-puk -P 9876 -N 999999
```
1. Reset the device with `yubico-piv-tool -a reset`
1. Follow the instructions to [reset your ykneo-openpgp applet](https://developers.yubico.com/ykneo-openpgp/ResetApplet.html)

## Discussion

Lorum ipsim dolor sit amet.

## Limitations

Lorum ipsim dolor sit amet.

## See Also

* InstallingYubicoPIVTool
* [Yubico forum: PIV access interrupted during mgm-key reset](http://forum.yubico.com/viewtopic.php?f=26&t=1649)
* [dev.yubico ykneo-openpgp Reset Applet]

