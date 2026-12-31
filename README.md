Simple clone

```
git clone --depth=1 https://github.com/YuiMikuDev/local_manifests -b shinkai-17.2 .repo/local_manifests
```
Then
```
repo sync -c --no-clone-bundle --no-tags --optimized-fetch --prune --force-sync -j$(nproc --all)
```
