# Alternatives evaluation (2025)


## Options at hand

1. Keep as-is and expand
2. Rebase on NixOS and Nix Packages
3. Rebase on RPM based distribution
4. Keep current setup, but expand with Nix Packages


## Option 2

### nixOS specific content

* is there a cve database -> what CVE is solved by what version (Security tracker)
* rumors: bad documentation -> entrypoints
* All the builds can be done without containers on various OS’s how is the integrity ensured
* It seems there is some duplication of dynamic libraries (can this be consolidated)
* Overall introduction
* Repository concepts


### Declarative OS builds (image build)

* target file systems for the OS (e.g. erofs, ext4, btrfs)
* single uki 
   * Boot from a uki
   * kernel, initrd, rootfs are in the uki <-
   * Can the uki signed ? (secureboot) 
   * Root disk encryption ?
* Initrd creation … this seems nix specific, what about dracut
* ignition support?

### Declarative package build

* do packages have multiple subpackages:
   * e.g. openssl provides: openssl having the openssl binary and
   * libssl providing the libssl.so libraries so 
   * libssl can be used by varios packages while openssl (the binary) might not
* dependency trees
   * See effective trees (do they always contain everything, can that be limited -> e.g. no libbdb et all -> removing of Berkeley db)
* Are the packages to install signed? How integrity is ensured
* Package tests at build time (how independent are they e.g. network isolation)
* Package maturity -> at what moment is a package available in what channel

### OS inband
* Immutability?
* install an additional libraries/packages
* what package does a file belong to (dpkg -S)
* list all file for a packages (dpkg -L) 
* update and installed library/package
   * differentiate between a config file (not to update) and a binary (update)
   * identifying unmodified config files
* checksum of binaries / config files
* dependencies ... e.g. pkg x and will if fetch all dependencies? (apt-cache depends x)
   * Having a package what depends on that (apt-cache rdepends)
* What if a package requires a different version of a library, then another pkg
