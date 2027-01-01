Simple clone

```
git clone --depth=1 https://github.com/YuiMikuDev/local_manifest-Topaz.git -b lineage-zeyy .repo/local_manifests
```
Then
```
repo sync -c --no-clone-bundle --no-tags --optimized-fetch --prune --force-sync -j$(nproc --all)
```
