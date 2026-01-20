# graphest-Appimage

Appimage build of https://github.com/unageek/graphest (release 1.8.2) on Archlinux:

### Install dependencies

```
sudo pacman -S curl git clang m4 gtk3 nss nodejs npm rustup yarn
```

You must use nightly build or it will fail:

```
rustup toolchain install nightly
```

### Build graphest

```
git clone https://github.com/unageek/graphest.git
```

```
cd graphest
```

```
rustup override set nightly
```

```
yarn
```

```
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

```
sed -i '/"scripts": {/i \
  "build": {\
    "files": ["dist/**/*", "package.json"],\
    "linux": { "target": ["AppImage"] }\
  },' package.json

```

Lastly, run:

```
npx electron-builder --linux AppImage
```

And you can find the Appimage file at `./dist/graphest-1.8.2.AppImage`
