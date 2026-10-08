## Updates as of 2026-10-08
As of writing there are three ways of installing the project:
- If you're on Debian or Arch Linux (or a derivative, such as Linux Mint) with systemd or sysv-init, you can download the latest test release ISO and follow the instructions to run Setup: https://github.com/rozniak/xfce-winxp-tc/releases
  - More releases will follow in time, with plans to support the other distros such as Fedora and Alpine Linux, as well as 'Upgrade' Setup to begin from an existing install of XFCE -- keep an eye out on the Releases page!
- If you're on Arch Linux, there is an AUR repo maintained by [@SelfRef](https://github.com/SelfRef) - https://aur.archlinux.org/packages/xfce-winxp-tc-git
  - After installing from AUR, run `sudo wsetupx --aur` in order to prepare your system and reboot into the OOBE to complete Setup
- For all other distros, you must build from source

## Installing from source build
Building from source is not as scary as it sounds! It used to be awful, but I have worked on simplifying this process so in just a few commands you'll have everything compiled and packaged for your distro.

- [Install from compiled sources](https://github.com/rozniak/xfce-winxp-tc/wiki/Install-from-compiled-sources)

Worst case scenario, if the steps don't work for you or you're really stuck - I won't bite your head off if you [raise an issue](https://github.com/rozniak/xfce-winxp-tc/issues) or email me. :grin: 

## Post-install config
The packages you install via either method do not muck around with your system's configuration - that part is up to you! Essentially the themes and programs are installed system-wide and become *available*, whether you select stuff is up to you.

As above, for Debian and Arch Linux you can run `sudo wsetupx --aur` which will prepare your system for the OOBE, then reboot. If you would like to instead configure your system manually, you may find the individual steps here:
- [Manual configuration following install](https://github.com/rozniak/xfce-winxp-tc/wiki/Manual-configuration-following-install)