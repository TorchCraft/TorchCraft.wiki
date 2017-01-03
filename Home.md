Welcome to the TorchCraft wiki!


# For devs

## Checklist for new release

- [ ] Checkout `develop`.
- [ ] Bump rockspeck.
- [ ] Update `quick_setup.sh` to use new release link.
- [ ] Update luarocks command at the end of `docs/user/installation.md`.
- [ ] Commit and merge into `master` (preferably with a PR, so that you can tag that).
- [ ] Build `Release` and `DLL-Release`, zip them together with the binaries in `BWEnv/bin`.
  - You should have something like:
    ```
$ tree torchcraft-v1.0-0
.
├── bin
│   ├── bwheadless.exe
│   ├── czmq.dll
│   ├── launch_x_sc.sh
│   ├── libsodium.dll
│   ├── libzmq.dll
│   ├── LICENSE-czmq
│   ├── LICENSE-libsodium
│   ├── LICENSE-libzmq
│   ├── README
│   └── self_play.bat
├── BWEnv.dll
└── BWEnv.exe

1 directory, 12 files
```
- [ ] Create new release in the form of `v1.0-0` (see previous releases, make tag == release).
- [ ] Now go enjoy a pint or something.
