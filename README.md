# graphest-Appimage

Appimage build of https://github.com/unageek/graphest (release 1.8.2) on Archlinux:

### Install dependencies

```bash
sudo pacman -S curl git clang m4 gtk3 nss nodejs npm rustup yarn
```

You must use nightly build or it will fail:

```bash
rustup toolchain install nightly
```

### Build graphest

```bash
git clone https://github.com/unageek/graphest.git
```

```bash
cd graphest
```

```bash
rustup override set nightly
```

```bash
yarn
```

```bash
npx cross-env NODE_ENV=development yarn build
```

### Build Appimage

Edit `package.json`，add:

```json
  "build": {
    "files": [
      "dist/**/*",
      "package.json"
    ],
    "linux": {
      "target": ["AppImage"]
    }
  },
```

You can use the `sed` command:

```bash
sed -i '/"scripts": {/i \
  "build": {\
    "files": ["dist/**/*", "package.json"],\
    "linux": { "target": ["AppImage"] }\
  },' package.json

```

Lastly, run:

```bash
npx electron-builder --linux AppImage
```

And you can find the Appimage file at `./dist/graphest-1.8.2.AppImage`

### Install Appimage

The Appimage build above has 2 issues:

- The icon is 1024x1024, which is too large that the system would not show it on taskbar or application launcher
- The "Categories" in `.desktop` file is not "Utilities"

So I provide a new icon and a new `.desktop` file, which will be installed via the `PKGBUILD` file:

```bash
makepkg -si
```