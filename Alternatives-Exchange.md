# Alternatives evaluation (2025)


## Options at hand

1. Keep as-is and expand
2. Rebase on NixOS and Nix Packages
3. Rebase on RPM based distribution
4. Keep current setup, but expand with Nix Packages


## Option 2 - Rebase on NixOS and Nix Packages

# Proof-of-Concept Scope: FertiNix (NixOS-based) vs. Garden Linux (Debian-based)

## Introduction
This document defines the scope for a first Proof-of-Concept (POC) project evaluating "FertiNix," a distribution based on NixOS, as a potential successor to Garden Linux (Debian-based). Garden Linux has established a proven track record of reliability, stability, and robustness in production environments, providing significant operational insights. The goal of FertiNix is to retain these established strengths while enhancing modularity, immutability, reproducibility, and ephemerality.

## Project Stages

### Stage 1: Identification of Team Questions
- Collect and document the team's key questions regarding NixOS to inform subsequent research and presentations.
- Goals for later stages:
  - Provide the team with a comprehensive overview of possibilities offered by the NixOS ecosystem.
  - Deliver knowledge transfer sessions introducing NixOS and related technologies.

### Stage 2: Exploration of NixOS Capabilities
- Identify core features and requirements necessary for the POC.
- Compare architectural and operational paradigms between Garden Linux (Debian-based) and FertiNix (NixOS-based).
- Perform in-depth research into the capabilities of NixOS.
- Outline potential strategies for migrating or enhancing existing Garden Linux functionalities.

### Stage 3: Documentation and Knowledge Transfer
- Consolidate findings and document answers to questions identified in previous stages.
- Conduct presentations and workshops to transfer knowledge about NixOS and its ecosystem to the team.

### Stage 4: Conduct Proof-of-Concept (Future Consideration)
- Develop targeted POC modules to demonstrate NixOS functionalities.
- Evaluate aspects such as reproducibility, maintainability, and potential reliability enhancements.


## Project Stages Details

### Stage 1: Identification of Team Questions

#### Pavel's and Andre's input

##### nixOS specific content

* is there a cve database -> what CVE is solved by what version (Security tracker)
  - There is not yet an official CVE datanase.
  - official project sponsored by Sovereing Tech Found
    - https://discourse.nixos.org/t/nixpkgs-supply-chain-security-project/34345/26

* rumors: bad documentation -> entrypoints
* All the builds can be done without containers on various OS’s how is the integrity ensured
* It seems there is some duplication of dynamic libraries (can this be consolidated)
* Overall introduction
* Repository concepts


##### Declarative OS builds (image build)

* target file systems for the OS (e.g. erofs, ext4, btrfs)
* single uki 
   * Boot from a uki
   * kernel, initrd, rootfs are in the uki <-
   * Can the uki signed ? (secureboot) 
   * Root disk encryption ?
* Initrd creation … this seems nix specific, what about dracut
* ignition support?
  - https://github.com/NixOS/nixpkgs/pull/385228


##### Declarative package build

* do packages have multiple subpackages:
   * e.g. openssl provides: openssl having the openssl binary and
   * libssl providing the libssl.so libraries so 
   * libssl can be used by varios packages while openssl (the binary) might not
* dependency trees
   * See effective trees (do they always contain everything, can that be limited -> e.g. no libbdb et all -> removing of Berkeley db)
* Are the packages to install signed? How integrity is ensured
* Package tests at build time (how independent are they e.g. network isolation)
* Package maturity -> at what moment is a package available in what channel
- how are packages signed?
  - build process
  - installing it
  - nix cache
- testing of package build
  - e.g. build python and run tests

##### OS inband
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
* how updates work (change libraries)
* garbage collection
* how could update channels be designed


#### Are the features from our [README](https://github.com/gardenlinux/gardenlinux/blob/3c22fe8b663d7a198f8dd99061db37c5ad8a8438/README.md) also possible in NixOS?

- Easy to use build system
- Repeatable and auditable builds
- Small footprint
- Purely systemd based (network, fstab etc.)
- Initramfs is dracut generated
- Running latest LTS Kernel
- [MIT](https://github.com/gardenlinux/gardenlinux/blob/master/LICENSE.md) license
- Security
  - Fully immutable image(s) *(optional)*
  - OpenSSL 3.0 *(default)*
  - CIS Framework *(optional)*
- Testing
  - Unit tests (Created image testing)
  - Platform tests (Image platform tests in all supported platforms)
  - License violations (Testing for any license violations)
  - Outdated software versions (Testing for outdated software)
- Supporting major platforms out-of-the-box
  - Major cloud providers AWS, Azure, Google, Alicloud
  - Major virtualizer VMware, OpenStack, KVM
  - Bare-metal systems

