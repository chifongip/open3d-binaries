# Open3D 0.14.1 Binary Packages

Prebuilt Linux packages for Open3D 0.14.1.

| Archive | Target |
| --- | --- |
| `open3d141.zip` | Standard Linux build; includes the Open3D desktop application |
| `open3d141_arm.zip` | ARM Linux development build |

## Download

This repository stores the archives with Git LFS. Install Git LFS before
cloning, then retrieve the binary objects:

```bash
git lfs install
git clone https://github.com/chifongip/open3d-binaries.git
cd open3d-binaries
git lfs pull
```

## Verify downloads

```text
ed370e9606202b2afba6d1790c048d975d7ca8caffd2c9f2595becd0be17a5e2  open3d141.zip
79fa97c9a2683c3efc5fc7e5025411578ca04e6772bb8635322dca34fe745d5e  open3d141_arm.zip
```

Use `sha256sum -c` with the relevant checksum after downloading an archive.
