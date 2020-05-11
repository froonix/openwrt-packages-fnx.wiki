Add this feed to your `feeds.conf`:

```bash
# Adds the openwrt-19.07 branch to your local feed configuration
src-git froonix https://github.com/froonix/openwrt-packages-fnx;openwrt-19.07
```

Update feeds:

```bash
./scripts/feeds update froonix
./scripts/feeds install -a -p froonix
```

