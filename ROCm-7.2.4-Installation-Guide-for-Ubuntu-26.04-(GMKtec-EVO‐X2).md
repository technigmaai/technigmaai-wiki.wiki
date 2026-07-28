> **Tested on**
>
> * Ubuntu 26.04
> * Linux kernel 7.0.x
> * AMD Ryzen AI MAX+ 395
> * Radeon 8060S (gfx1151)
> * Official AMD ROCm 7.2.4


---

# 1. Prerequisites

Update the system:

```bash
sudo apt update
sudo apt full-upgrade
sudo reboot
```

Install required tools:

```bash
sudo apt install -y \
  wget curl gpg ca-certificates \
  build-essential pciutils git
```

Verify the GPU driver:

```bash
lsmod | grep amdgpu
lspci -k | grep -A3 VGA
```

Verify groups:

```bash
groups
```

If required:

```bash
sudo usermod -aG render,video "$USER"
sudo reboot
```


---

# 2. Remove Ubuntu ROCm Packages

```bash
sudo apt purge 'rocm*' 'hip*' 'roc*' 'miopen*'
sudo apt autoremove --purge
sudo apt clean
```


---

# 3. Configure AMD Repository

```bash
sudo mkdir -p /etc/apt/keyrings

wget -qO- https://repo.radeon.com/rocm/rocm.gpg.key \
| gpg --dearmor \
| sudo tee /etc/apt/keyrings/rocm.gpg >/dev/null
```

Create:

`/etc/apt/sources.list.d/rocm.list`

```text
deb [arch=amd64 signed-by=/etc/apt/keyrings/rocm.gpg] https://repo.radeon.com/rocm/apt/7.2.4 noble main
```

Update:

```bash
sudo apt update
```

Verify:

```bash
apt policy rocm7.2.4
```


---

# 4. Install ROCm

```bash
sudo apt install rocm7.2.4
```


---

# 5. Verify Installation

```bash
readlink -f /opt/rocm
```

Expected:

```
/opt/rocm-7.2.4
```

```bash
hipcc --version
```

```bash
rocminfo | grep -E 'gfx1151|8060S|Marketing Name'
```

```bash
amd-smi version
amd-smi static
```

Expected:

* ROCm 7.2.4
* gfx1151
* Radeon 8060S

> Note: `amd-smi` may report **512 MB VRAM** on Strix Halo. This is expected because it reports the firmware-visible aperture rather than total shared memory.


---

# 6. Configure Shell

For **zsh** (`~/.zshrc`):

```bash
export ROCM_PATH=/opt/rocm
export PATH="$ROCM_PATH/bin:$ROCM_PATH/lib/llvm/bin:$PATH"
export LD_LIBRARY_PATH="$ROCM_PATH/lib:$ROCM_PATH/lib64${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
```

Reload:

```bash
source ~/.zshrc
```

For Bash, place the same entries in `~/.bashrc`.


---

# 7. Ubuntu 26.04 Compatibility Fix

## Problem

ROCm 7.2.4 ships LLVM linked against:

```
libxml2.so.2
```

Ubuntu 26.04 provides only:

```
libxml2.so.16
```

**Do not symlink the libraries.**


---

## Download Compatibility Package

```bash
mkdir -p ~/Downloads/rocm724
cd ~/Downloads/rocm724
```

```bash
wget -O libxml2-noble.deb \
https://mirror.cs.jmu.edu/pub/ubuntu/pool/main/libx/libxml2/libxml2_2.12.7+dfsg+really2.9.14-0.4_amd64.deb
```

Verify:

```bash
dpkg-deb -c libxml2-noble.deb | grep libxml2.so.2
```


---

## Extract Privately

```bash
sudo mkdir -p /opt/rocm-compat/libxml2

sudo dpkg-deb -x \
libxml2-noble.deb \
/opt/rocm-compat/libxml2
```

Verify:

```bash
ls -l /opt/rocm-compat/libxml2/usr/lib/x86_64-linux-gnu/libxml2.so.2*
```


---

## Configure Compatibility Library

Append to `~/.zshrc`:

```bash
export ROCM_COMPAT_LIB=/opt/rocm-compat/libxml2/usr/lib/x86_64-linux-gnu
export LD_LIBRARY_PATH="$ROCM_COMPAT_LIB:$LD_LIBRARY_PATH"
```

Reload:

```bash
source ~/.zshrc
```


---

# 8. HIP Test

Create:

```cpp
#include <hip/hip_runtime.h>
#include <iostream>

int main() {
    int count;
    if (hipGetDeviceCount(&count) != hipSuccess) return 1;

    std::cout << "HIP devices: " << count << "\n";

    for(int i=0;i<count;i++){
        hipDeviceProp_t p{};
        if (hipGetDeviceProperties(&p,i)!=hipSuccess) return 1;
        std::cout << p.name << "\n";
        std::cout << p.gcnArchName << "\n";
        std::cout << p.multiProcessorCount << "\n";
    }
}
```

Compile:

```bash
hipcc hip-test.cpp -o hip-test
```

Run:

```bash
./hip-test
```

Expected:

```
HIP devices: 1
Device 0: Radeon 8060S Graphics
Architecture: gfx1151
Compute units: 20
```

> HIP reporting 20 compute units while `amd-smi` reports 40 is expected because they report different hardware groupings.


---

# 9. PyTorch Verification

```python
import torch

print(torch.__version__)
print(torch.version.hip)
print(torch.cuda.is_available())
print(torch.cuda.get_device_name(0))
```


---

# 10. Health Check

```bash
hipcc --version
rocminfo | grep gfx1151
amd-smi version
```


---

# 11. Troubleshooting

## libxml2.so.2 missing

```bash
echo $ROCM_COMPAT_LIB
ls "$ROCM_COMPAT_LIB"/libxml2.so.2*
source ~/.zshrc
```

## launchpadlibrarian.net unavailable

Use:

https://mirror.cs.jmu.edu/pub/ubuntu/pool/main/libx/libxml2/

instead.

## Permission problems

```bash
groups
```

Should include:

```
video
render
```


---

# 12. Uninstall

```bash
sudo apt purge rocm7.2.4
sudo apt autoremove --purge
sudo rm -rf /opt/rocm-compat
sudo rm /etc/apt/sources.list.d/rocm.list
sudo rm /etc/apt/keyrings/rocm.gpg
sudo apt update
```

Remove the ROCm environment variables from your shell configuration.


---

# 13. Known Issues

* ROCm 7.2.4 officially targets Ubuntu 24.04 (`noble`).
* Ubuntu 26.04 requires the private `libxml2.so.2` compatibility library.
* Do **not** replace or symlink Ubuntu's `libxml2.so.16`.
* `amd-smi` reporting 512 MB VRAM on Strix Halo is expected.


---

# 14. Final Expected State

* `/opt/rocm -> /opt/rocm-7.2.4`
* `hipcc` works
* `rocminfo` detects `gfx1151`
* `amd-smi` reports ROCm 7.2.4
* HIP programs compile and execute successfully.

