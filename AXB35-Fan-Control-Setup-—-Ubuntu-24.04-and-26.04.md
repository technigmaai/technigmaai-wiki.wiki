Target configuration:

* `fan1`: automatic
* `fan2`: automatic
* `fan3`: fixed at level `3`
* `power_mode`: `performance`
* Service name: `fan-control.service`

## 1. Install the driver

```bash
sudo apt update
sudo apt install -y git build-essential linux-headers-$(uname -r)

mkdir -p ~/Development/install
cd ~/Development/install

git clone https://github.com/cmetz/ec-su_axb35-linux.git
cd ec-su_axb35-linux

make
sudo make install
sudo modprobe ec_su_axb35
```

Verify:

```bash
ls /sys/class/ec_su_axb35
```

Expected:

```text
apu  fan1  fan2  fan3  temp1
```

## 2. Load the module automatically at boot

```bash
echo ec_su_axb35 | sudo tee /etc/modules-load.d/ec-su-axb35.conf
```

Verify:

```bash
cat /etc/modules-load.d/ec-su-axb35.conf
```

Expected:

```text
ec_su_axb35
```

## 3. Create the fan-control script

```bash
sudo tee /usr/local/bin/fan-control.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

SYSFS="/sys/class/ec_su_axb35"

modprobe ec_su_axb35

for i in {1..20}; do
    if [[ -e "$SYSFS/fan1/mode" &&
          -e "$SYSFS/fan2/mode" &&
          -e "$SYSFS/fan3/mode" &&
          -e "$SYSFS/apu/power_mode" ]]; then
        break
    fi

    sleep 0.5
done

if [[ ! -e "$SYSFS/fan3/mode" ]]; then
    echo "AXB35 sysfs interface is not available." >&2
    exit 1
fi

echo auto > "$SYSFS/fan1/mode"
echo auto > "$SYSFS/fan2/mode"

echo fixed > "$SYSFS/fan3/mode"
echo 3 > "$SYSFS/fan3/level"

echo performance > "$SYSFS/apu/power_mode"

echo "Fan configuration applied successfully."
EOF
```

Make it executable:

```bash
sudo chmod 755 /usr/local/bin/fan-control.sh
```

Test:

```bash
sudo /usr/local/bin/fan-control.sh
```

## 4. Create the systemd service

```bash
sudo tee /etc/systemd/system/fan-control.service >/dev/null <<'EOF'
[Unit]
Description=Configure AXB35 fan and power settings
After=systemd-modules-load.service
Wants=systemd-modules-load.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/fan-control.sh
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF
```

## 5. Enable and start the service

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now fan-control.service
```

Check status:

```bash
systemctl status fan-control.service --no-pager -l
```

Expected:

```text
Active: active (exited)
```

## 6. Verify the configuration

```bash
for fan in fan1 fan2 fan3; do
    echo "=== $fan ==="
    printf 'mode:  '
    cat "/sys/class/ec_su_axb35/$fan/mode"
    printf 'level: '
    cat "/sys/class/ec_su_axb35/$fan/level"
    printf 'rpm:   '
    cat "/sys/class/ec_su_axb35/$fan/rpm"
done

printf 'power_mode: '
cat /sys/class/ec_su_axb35/apu/power_mode
```

Expected configuration:

```text
fan1 mode: auto
fan2 mode: auto
fan3 mode: fixed
fan3 level: 3
power_mode: performance
```

## 7. Test after reboot

```bash
sudo reboot
```

After logging in:

```bash
systemctl status fan-control.service --no-pager -l
lsmod | grep ec_su_axb35
```

The service should show:

```text
Active: active (exited)
```

The module should show:

```text
ec_su_axb35
```

## Useful commands

Restart the configuration:

```bash
sudo systemctl restart fan-control.service
```

View logs:

```bash
journalctl -u fan-control.service -b --no-pager
```

Disable the service:

```bash
sudo systemctl disable --now fan-control.service
```