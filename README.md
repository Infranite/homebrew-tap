# Steve for Homebrew

Install Steve on Apple Silicon macOS 14+ or Linux x86_64 with glibc 2.35+:

```sh
brew install infranite/tap/steve
steve setup
steve hub start
```

Homebrew downloads the native CLI, service binaries and their matching Web interface. Installation and normal operation need no Python interpreter, source checkout, Rust compiler or frontend build. Setup handles the local configuration and credential-store initialization; macOS may ask for system authorization.

The Steve Formula declares only `node` (needed by `steve setup` to install and manage the ACP adapters). On Linux, Homebrew may also download transitive dependencies of `node` alongside implicit compiler and libc bottles; these are Homebrew platform requirements, and Steve is still installed from its published binary archive. The supported host glibc baseline remains 2.35+. Steve's own precompiled native CLI, Hub and Node binaries require neither Python nor OpenSSL.

To connect another machine, run `steve setup node --hub https://your-hub.example`, follow its pairing instructions, then run `steve node enable-boot` on macOS (administrator approval required) or `steve node start` on Linux. Use `steve hub doctor` or `steve node doctor` to diagnose an installation, including when the Hub is unavailable. [Steve's deployment documentation](https://github.com/Infranite/steve/blob/main/docs/deployment.md) describes the supported environments and recovery commands.

`brew upgrade steve` updates the launcher and available installation bundle. Steve's upgrade coordinator manages the running Hub, including task drain, backups and recovery. Homebrew does not start a service, sign an executable or modify a Steve data directory during installation. To remove a configured Hub, run `steve hub stop`, `steve hub uninstall`, then `brew uninstall steve`; use `node` on a separate Node and verify its sessions in Devices before stopping it. Unregistering the stopped service backs up its registration and preserves the private runtime, data, keys and pairing. Revoke a retired Node in Hub Devices separately when you intend to remove its access.

The **Sync published Steve installer** workflow checks the public release every six hours and can also be run manually. It accepts only complete stable releases with native CLI protocol 2, verifies both platforms, and commits the Formula and release lock together. An existing protocol 1 lock can advance to a newer native release; new protocol 1 releases are refused. Repeating the same release is a no-op; downgrades and changed assets under the same version are refused. Formula downloads try the fixed GitHub asset API first and fall back to the official release download URL for the same version and filename; both must match the pinned SHA256. It uses this tap's own `GITHUB_TOKEN`, without credentials for the Steve source repository. No installer-capable release means no Formula update.

The maintained tap template and verification code live in [Steve's `packaging/homebrew/tap`](https://github.com/Infranite/steve/tree/main/packaging/homebrew/tap). The template README is named `README.md.in` there; this tap publishes it as `README.md`.

The **Homebrew install acceptance** workflow performs a real install and Formula/CLI tests on fresh GitHub-hosted Apple Silicon macOS and Linux x86_64 runners. It checks that Steve declares only `node`, records Homebrew's actual dependency closure including Linux platform dependencies, and verifies that Steve adds no dependencies outside `node`'s own Homebrew closure. It also checks that the CLI is a native executable without Python/OpenSSL linkage and that read-only commands work with an empty PATH and no existing home. It does not run setup, Keychain initialization or services. Maintainers can dispatch it after a version sync; scheduled sync commits made by `GITHUB_TOKEN` do not trigger a separate push workflow automatically.
