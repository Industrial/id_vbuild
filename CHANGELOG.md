# Changelog

## 0.1.4 - 2027-01-02

### Fixes and other changes

- chore(deps): bump 3 dependencies to their latest releases (#11) (f4871a4)

## 0.1.3 - 2027-01-02

### Fixes and other changes

- chore(deps): bump 3 dependencies to their latest releases (#8) (07e2795)

## 0.1.2 - 2027-01-02

### Fixes and other changes

- chore(deps): bump 3 dependencies to their latest releases (#5) (b09b6c2)

## 0.1.1 - 2027-01-01

### Fixes and other changes

- chore(deps): bump nix-store-core to v0.3.0 (#2) (7541d2b)

## 0.1.0 - 2026-12-29

First version in its own repository: extracted from
[nixos-dotfiles](https://github.com/Industrial/nixos-dotfiles) `rust/tools/vbuild`
with its history. The binary is still `vbuild`.

Voltaic 3.1.0 (from 0.3.0). `src/*.vlt` is the Voltaic 3 surface, produced by
`voltaic lift` from the Rust that Voltaic 0.3.0 generated, gated on building
the same Rust: the program and its tests are unchanged. What lift could not
spell in Voltaic 3 it kept in `rust` blocks; rewriting those idiomatically is
follow-up work.
