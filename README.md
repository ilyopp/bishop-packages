<p align="center"><img src="bishop.png" alt="Bishop OS" width="160"></p>

<h1 align="center">Bishop OS packages</h1>

Each release here holds the packages of one version of [Bishop OS](https://github.com/ilyopp/BishopOS) and
their list, `INDEX`, signed in `INDEX.sig`. Installed systems read the latest release:

    bpk update && bpk upgrade

`bpk` keeps a list only if it is signed with the Ed25519 key shipped in the `bpk-keys` package and is not
older than the one it already has, then checks the SHA-256 of every package against it.

Signing key: `198e64a9c5a4cd9697f36e6d4a9eb71624e1e7ebc0409efea5f18919d043c428`

## Licenses

- Bishop's own programs: MIT.
- `tcc`: GNU LGPL 2.1, sources in the Bishop OS repository (`tcc/`).
- `linux`: Linux 6.18.67, GNU GPL 2, unchanged from [kernel.org](https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.18.67.tar.xz),
  built with `kernel/bishop.config` of the Bishop OS repository.
- `firmware`: files from linux-firmware under their makers' licenses, shipped in
  `/usr/share/licenses/firmware` (from version 0.7).
