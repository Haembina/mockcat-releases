<p align="center">
  <img src="icons/icon.png" alt="Mockcat logo" width="128">
</p>

# Mockcat — downloads

The installers for [Mockcat](https://github.com/Haembina/mockcat), and nothing
else. There is no source code in this repository. Every file here is build
output, published by the release workflow in the source repository, which is
private.

## Getting it

The permanent link always resolves to the newest Windows installer:

```text
https://github.com/Haembina/mockcat-releases/releases/latest/download/Mockcat-x64-setup.exe
```

Each release also carries the installer under its version number, the Linux
packages, and `latest.json`: the version, the download URL and a detached
signature that an installed copy checks before it accepts an update.

## On Android

Phones without Google Play, GrapheneOS among them, install the same APK Google
Play hands out:

```text
https://github.com/Haembina/mockcat-releases/releases/latest/download/Mockcat-android.apk
```

Obtainium installs and updates it from this repository's address.

Google holds the signing key. Check the file against its SHA-256 certificate
fingerprint before the first install, with AppVerifier or `apksigner verify
--print-certs`.

Up to Android 16:

```text
7B:34:0C:69:CB:1A:63:4A:76:3D:E1:2D:0F:A1:4A:6B:29:6A:2D:1C:4D:17:5B:71:33:B9:74:4C:83:B7:2B:2B
```

Android 17 and later:

```text
96:A9:D5:5B:FC:2C:07:06:96:B5:E8:0C:25:00:A2:A9:DD:F4:0E:FE:B5:42:16:32:9C:B0:AA:B8:BF:45:33:E1
```

## What the signature is, and is not

The `.sig` beside each installer is an updater signature. A running copy
verifies it against a public key compiled into the app, which proves an update
came from this pipeline and from nowhere else.

It is not an Authenticode certificate. It identifies no publisher to Windows,
so a fresh download shows an unknown-publisher warning.

## The app

Every mockup of every project in one window: browse them, see when and why each
was made, and answer an agent's question about them.
