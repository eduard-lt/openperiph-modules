# OpenPeriph modules

The module registry for [OpenPeriph](https://github.com/eduard-lt/openperiph-app).
A module adds support for one brand's devices. OpenPeriph lists the modules
here, matches them to the devices plugged into your PC, and installs the
ones you choose. Each module runs in a sandbox and can only talk to the
devices its `module.toml` lists.

## How it works

- **One folder per module**, holding a `registry.toml`. It points at the
  module's source code; it doesn't hold the code itself:

  ```toml
  tier = "community"          # "verified" only after a maintainer's review

  [source]
  git = "https://github.com/you/openperiph-module-example"
  rev = "<full commit hash>"  # never a branch: builds must be repeatable
  path = "."                  # the folder with Cargo.toml and module.toml
  ```

- **CI builds every module twice** from that exact commit, with the
  toolchain in `rust-toolchain.toml`, and fails if the two builds differ.
- **CI signs every module** with the registry's key ([minisign]). The
  signature covers the `.wasm`, and its signed comment covers the module's
  id, version, tier and the hash of its `module.toml`, so neither its
  permissions nor its tier can be changed afterwards. The index
  (`index.json`) is signed too.
- **CI publishes** everything as the latest
  [release](https://github.com/eduard-lt/openperiph-modules/releases/latest).
  OpenPeriph downloads `index.json` from there, only when you open the
  module list, check for updates or run the first-run setup.
- **OpenPeriph has the public key built in** (`openperiph-registry.pub`). It
  refuses a module whose signature doesn't match, and it checks the
  signature again every time it loads the module.

[minisign]: https://jedisct1.github.io/minisign/

## Tiers

| Tier | Meaning |
|---|---|
| **Verified** | A maintainer reviewed the module's code at the pinned commit, including what its `module.toml` asks for. |
| **Community** | Built and signed by this registry's CI, but nobody has reviewed the code. OpenPeriph shows a warning, and onboarding leaves these unticked. |

Every module, whatever its tier, runs in the same sandbox: no files, no
network, no devices beyond its `[[hid]]` filters, a memory cap and a CPU
limit per call.

## Adding a module

1. Write the module from the
   [template](https://github.com/eduard-lt/openperiph-app/tree/main/templates/module).
   Keep its `[[hid]]` filters as narrow as your device allows, and commit a
   `Cargo.lock`.
2. Open a pull request adding `modules/<id>/registry.toml` with
   `tier = "community"` and the commit to build. The folder name must be
   the module's id.
3. CI checks that it builds, twice identically, and passes the checks the
   app makes. A maintainer reviews the request; asking for `verified` means
   asking for a code review.

An update is a pull request that changes `rev` (and the module's version).

## Licence

The registry's own files are MIT OR Apache-2.0. Each module keeps its own
licence, stated in its `module.toml`.
