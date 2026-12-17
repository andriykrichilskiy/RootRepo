# RootRepo

RootRepo is a centralized archive for software installers, operating system resources, utilities, and other digital downloads.

## Archive Structure

- [Applications/Discord](Applications/Discord/) - Discord installer
- [Applications/WizTree](Applications/WizTree/) - WizTree installers and portable releases
- [Applications/Screen-Studio](Applications/Screen-Studio/) - Screen Studio macOS builds
- [Applications/Elgato-Stream-Deck](Applications/Elgato-Stream-Deck/) - Elgato Stream Deck software
- [System-Utilities/Rufus](System-Utilities/Rufus/) - Rufus system utility builds

## Downloads

### Discord

| Platform | File | SHA-256 |
| --- | --- | --- |
| Windows x64 | [DiscordSetup.exe](Applications/Discord/DiscordSetup.exe) | `8cd197b8fdc0620dbf7aa15484bdd68f63536bce7ce6e290e301742de47bcb1e` |

### WizTree

| Platform | Edition | File | SHA-256 |
| --- | --- | --- | --- |
| Windows | Installer | [wiztree_4_35_setup.exe](Applications/WizTree/wiztree_4_35_setup.exe) | `8c7a9432f2d92dc51c2aa2d46bdf96525cce88241e63964e1f7f23cba3ab4c22` |
| Windows | Portable | [wiztree_4_35_portable.zip](Applications/WizTree/wiztree_4_35_portable.zip) | `b3bcbc0b30270eb3f18128ec79b2ec26366a0a850cfb7c278b1ad9b83642168e` |
| macOS | 1.01 | [WizTreeMac_1_01.dmg](Applications/WizTree/WizTreeMac_1_01.dmg) | `8648e92d42aff01b5e8bb64f13f59d7dc205b5151bb609e8eb94189900823ee5` |
| Linux x86_64 | 1.01 | [WizTreeNix_1_01_x86_64.AppImage](Applications/WizTree/WizTreeNix_1_01_x86_64.AppImage) | `89a295e58117d0cb86fa264281f65155cb9251a7269ad83f631ecd2a1aa6ec05` |
| Linux AArch64 | 1.01 | [WizTreeNix_1_01_aarch64.AppImage](Applications/WizTree/WizTreeNix_1_01_aarch64.AppImage) | `0f7b14a707b30088fc207e7ef23a364d6273ad68896249d5a79a35522067397f` |

### Screen Studio

| Platform | Version | File | SHA-256 |
| --- | --- | --- | --- |
| macOS Apple Silicon | 4.2.1-5132 | [Screen Studio 4.2.1-5132 Apple Silicon.dmg](Applications/Screen-Studio/Screen%20Studio%204.2.1-5132%20Apple%20Silicon.dmg) | `b561ece38029fc0748b88ba10242ab83939023d38267f29b51a668f3681d0b22` |
| macOS Intel | 4.2.1-5132 | [Screen Studio 4.2.1-5132 Intel.dmg](Applications/Screen-Studio/Screen%20Studio%204.2.1-5132%20Intel.dmg) | `8f82e023d57e36d335f1b0e18368dc5ca5d61f09a044d8066300ced4fa1fbc1b` |

### Elgato Stream Deck

| Platform | Version | File | SHA-256 |
| --- | --- | --- | --- |
| macOS | 8.0.0.24582 | [Stream_Deck_8.0.0.24582.pkg](Applications/Elgato-Stream-Deck/Stream_Deck_8.0.0.24582.pkg) | `12f8d7533177bc0280f787754782d2bb6cdb6b60c71e18e3f25d62f4cb60aaf1` |

### Rufus

| Edition | Architecture | File | SHA-256 |
| --- | --- | --- | --- |
| Standard | x64 | [rufus-4.16_x64.exe](System-Utilities/Rufus/rufus-4.16_x64.exe) | `8351a56c134aa6dd26a930d702cc3fd57f11ef90b17e55a8de960d5a73d46cfc` |
| Standard | x86 | [rufus-4.16_x86.exe](System-Utilities/Rufus/rufus-4.16_x86.exe) | `bf7375002ba867327d86c32839cff8dd7dd798853ac750a918312ccdcc3bd86a` |
| Standard | ARM64 | [rufus-4.16_arm64.exe](System-Utilities/Rufus/rufus-4.16_arm64.exe) | `301e7bfe41d7fa15bf75da189302eb797986a77629ea4e41b172431beef2744c` |

## Verifying Downloads

Compare the downloaded file against its SHA-256 value:

```sh
sha256sum <filename>
```

## Licensing

All archived software remains subject to its respective vendor's license and distribution terms. This repository does not grant redistribution rights. Verify that you have permission to use and distribute any file.
