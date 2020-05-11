Prerequisites: [Using the source feed](Using-the-source-feed)

Package
=======
```bash
make menuconfig # select package(s)
make package/<PACKAGENAME>/compile
```

You can find the binary package(s) in `bin/packages/*/froonix/*.ipk`

Repository
==========
```bash
make package/index
```

You can find the repository in `bin/packages/*/froonix`