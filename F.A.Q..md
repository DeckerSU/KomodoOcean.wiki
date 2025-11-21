# Frequently Asked Questions (FAQ)

## Table of Contents
- [Repository Structure](#repository-structure)
- [Building from Source](#building-from-source)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)
- [Platform-Specific Issues](#platform-specific-issues)
- [Advanced Configuration](#advanced-configuration)

---

## Repository Structure

### Q: I can't understand the repository structure and its branches. I tried to build from the `master` branch, but it seems to have an old Windows-only version. What's the correct branch to use?

**A:** You are correct. Previously, we maintained three separate branches—one per operating system: `master` for Windows, `linux` for Linux, and `macos` for macOS. Since Komodo-Qt (KomodoOcean) now uses a new build subsystem with the ability to build static binaries for all three operating systems, these branches are deprecated.

You should use the `static` branch to build the latest Komodo-Qt. The [static](https://github.com/DeckerSU/KomodoOcean/tree/static) branch is the **default** branch.

The repository also contains `static-experimental` and `static-dev` branches. The typical development path is: `static-experimental` (bleeding edge) → `static-dev` (under testing) → `static` (stable). However, we do not recommend building from experimental or dev branches unless you are actively developing or testing.

---

## Building from Source

### Q: What's needed to build for Arch Linux?

**A:** Use the following commands:

```bash
sudo pacman -Syy
sudo pacman -Sy wget curl git base-devel pkg-config m4 python
cd KomodoOcean/
make -C ${PWD}/depends v=1 NO_PROTON=1 NO_QT=1 HOST=$(depends/config.guess) -j$(nproc --all)
./autogen.sh
CXXFLAGS="-g0 -O2" \
CONFIG_SITE="$PWD/depends/$(depends/config.guess)/share/config.site" ./configure --disable-tests --disable-bench --with-gui=no --without-miniupnpc
cd src/cc && ./makecustom && cd ../..
make V=1 -j$(nproc --all)
```

To build the Qt wallet in addition to the daemon, remove `NO_QT=1` and change `--with-gui=no` to `--with-gui=qt5` in the snippet above.

### Q: I'm from the Marmara (MCL) community. Where can I download the latest Windows binaries for Marmara-Qt, or can I compile the MCL wallet from sources?

**A:** Yes, you can compile the latest `marmara-qt` wallet from sources using the `static-mcl` branch. For example, to build Win64 binaries, use the following:

```bash
git clone https://github.com/DeckerSU/KomodoOcean/
cd KomodoOcean/
git checkout static-mcl
zcutil/build-win.sh -j$(nproc)
```

If you don't have Linux/programming/cross-compilation experience, or if the build process seems too difficult, you can download Win64 binaries from [https://download.kmd.sh/marmara/](https://download.kmd.sh/marmara/). Note that the _download.kmd.sh_ owners explicitly state that they **do NOT provide any warranties**. Use at your own risk.

---

## Configuration

### Q: After I start komodo-qt, I receive the following error: "Error: Cannot parse configuration file: Missing komodo.conf. Only use key=value syntax." What should I do?

**A:** Create a `komodo.conf` configuration file with the following content:

```
txindex=1
addnode=5.9.102.210
addnode=78.47.196.146
addnode=178.63.69.164
addnode=88.198.65.74
addnode=5.9.122.241
addnode=144.76.94.38
addnode=89.248.166.91
onlynet=ipv4
rpcuser=komodo
rpcpassword=local321 # don't forget to change password
rpcallowip=127.0.0.1
rpcbind=127.0.0.1
server=1
```

Place this file in one of the following locations (depending on your OS):

- **Linux:** `~/.komodo/komodo.conf`
- **Windows:** `%APPDATA%\Komodo\komodo.conf`
- **macOS:** `~/Library/Application Support/Komodo/komodo.conf`

---

## Troubleshooting

### Q: I have a modern Ubuntu 19.04 (Disco Dingo), and during the build of the latest Komodo-Qt (KomodoOcean), I encountered errors like this:

```
/usr/bin/ld: cannot find -lboost_system
collect2: error: ld returned 1 exit status
```

**A:** This issue has been fixed in the repository. Update your sources via `git pull` and rebuild.

If you still encounter this error, inside the KomodoOcean folder (repo folder), run the following commands:

```bash
sed -i 's/-lboost_system /-lboost_system-mt /' src/Makefile
make V=1
```

After successful linking with boost_system, your `komodo-qt` binary will be located in the `src/qt/komodo-qt` folder.

### Q: I'm having issues downloading ZCashParams via the `fetch-params` script. It doesn't seem to download `sprout-proving.key` and `sprout-verifying.key` files. Is there a solution available?

**A:** Try changing the URL in the `fetch-params` script from `https://z.cash/downloads` or `https://download.z.cash/downloads` to `https://komodoplatform.com/downloads`. Replace all occurrences of the mentioned pattern. After making this change, restart the script; the download should complete successfully.

If you are using the Windows Komodo Installer, it may also fail to obtain ZCashParams. In that case, extract the `fetch-params` script from the [latest release](https://github.com/DeckerSU/KomodoOcean/releases/latest) archive for your OS, make the modification above, and launch the `fetch-params` script.

---

## Platform-Specific Issues

### Q: I have a two-monitor configuration on Ubuntu 20.04.3 LTS. The first display has 2560x1440 (16:9) resolution, and the second has 1920x1080 (16:9). I also have "Fractional scaling" enabled with 125% scale set for the 1st display. When I launch Komodo-Qt, the application window appears to have wrong proportions. Can I solve this issue somehow?

**A:** Try launching Komodo-Qt with the following environment variables:

```bash
QT_DEVICE_PIXEL_RATIO=0 QT_AUTO_SCREEN_SCALE_FACTOR=1 QT_SCREEN_SCALE_FACTORS=1 QT_SCALE_FACTOR=1 ./komodo-qt &
```

Or simply:

```bash
QT_AUTO_SCREEN_SCALE_FACTOR=1 ./komodo-qt
```

### Q: I have Ubuntu 24.04.1 (Noble Numbat). The build was successful, but when I try to launch the `komodo-qt` binary, I get the following error:

```
error while loading shared libraries: libxcb-xinerama.so.0: cannot open shared object file: No such file or directory
```

**A:** Install the missing library by running:

```bash
sudo apt install libxcb-xinerama0
```

### Q: The `zsh: killed` message appears on macOS when running an `aarch64-apple-darwin` cross-compiled binary. What's the issue?

**A:** Cross-compiled `arm64` Darwin (macOS) binaries do not include a digital signature by default. To use these binaries on macOS, they must be signed before execution.

#### 1. Generate a Self-Signed Certificate

First, create a self-signed certificate that macOS will trust:

1. Open **Keychain Access** (found in Applications > Utilities).
2. From the **Keychain Access** menu, select **Certificate Assistant > Create a Certificate**.
3. Enter a name for your certificate (e.g., `My Local Code Signing Certificate`).
4. Set **Identity Type** to **Self Signed Root** and **Certificate Type** to **Code Signing**.
5. Click **Create** and then **Done**.

This certificate will now appear in your keychain, and you can use it to sign your binaries.

#### 2. Use `codesign` to Sign the Binary

Once your certificate is created, sign the binary in Terminal:

```zsh
codesign -s "My Local Code Signing Certificate" --deep --force ./your_binary_name
```

- Replace `"My Local Code Signing Certificate"` with the name of the certificate you created.
- Use the `--deep` option if your binary has nested components or libraries that also need to be signed.
- The `--force` option overwrites any existing signature on the binary.

#### 3. Verify the Signature

To verify that the binary is properly signed, run:

```zsh
codesign -dv --verbose=4 ./your_binary_name
```

This command displays detailed information about the signature and should confirm that it's valid.

#### 4. Remove Quarantine Attribute (If Necessary)

If macOS still restricts the binary, it might be due to the quarantine flag:

```zsh
xattr -d com.apple.quarantine ./your_binary_name
```

#### 5. Run the Binary

After completing the above steps, you should be able to run the binary successfully.

---

## Advanced Configuration

### Q: Can a node be configured to prevent outgoing connections?

**A:** Yes, you can prevent a node from establishing outgoing connections to other peers by using the `-connect` parameter with a non-existent address combined with disabling DNS seeding.

**Solution:**

```bash
./komodod -connect=127.0.0.1:1 -dnsseed=0
```

Or in the configuration file (`komodo.conf`):

```
connect=127.0.0.1:1
dnsseed=0
```
