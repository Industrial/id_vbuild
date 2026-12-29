# id_vbuild

Crate `id_vbuild`, binary `vbuild` (formerly `rust/tools/vbuild` in Industrial/nixos-dotfiles).

A load-aware Nix build hook: speaks build-remote's protocol, ranks builders by live load, declines fast when none answers.

Its NixOS module is in nixos-dotfiles; this repository is the program.
