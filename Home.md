# Welcome to the NixOS-WSL wiki!

## If you want a custom username, hostname, network configured [NixOS-WSL](https://github.com/nix-community/NixOS-WSL) with Out of the Box barebones Docker Desktop, systemD, automount, and wslconfig then you are in the right place.

***

### Instructions to customize and get started FAST:
1. **Template** this repository
2. Go to _`./flake.nix`_ & _`./configuration.nix`_ file and edit all variables in sections tagged with ##EDIT_ME##
3. Commit your changes to your repository then build your tarball to get your custom nixos-wsl as per [upstream build docs](https://nix-community.github.io/NixOS-WSL/building.html)
> _Make sure you insert your organization or git username **ORG_USERNAME**:**REPONAME**_ when running the nix flake if running flakes-enabled nix.
* `sudo nix run github:ORG_USERNAME/REPONAME#nixosConfigurations.modern.config.system.build.tarballBuilder` for main
* `sudo nix --extra-experimental-features 'nix-command flakes' --show-trace --verbose run github:RyzeNGrind/NixOS-WSL?ref=BRANCH-NAME.HERE#nixosConfigurations.HOSTNAME-HERE.config.system.build.tarballBuilder
` for feature branches. Modify `?ref=BRANCH-NAME.HERE#` and insert branch name like so `?ref=debug-lib.CleanSource#`

***

If you do not have flakes-enabled nix consider [nix-installer](https://github.com/DeterminateSystems/nix-installer) for 1 click flakes enabled nix pkg manager.