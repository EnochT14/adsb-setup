cat > README.md << 'EOF'
# ADS-B Beast Receiver Setup

Patched beast-splitter and dump1090-fa configuration for running a
Mode-S Beast board (without GPS) on Ubuntu 22.04, feeding piaware,
FlightAware, ADSBExchange and FlightRadar24.

## Background

The stock beast-splitter disconnects every 60 seconds when no GPS
status frames are received. This repo contains a patch that disables
the liveness check for non-GPS Beast boards, plus a fully working
pipeline configuration.

## Hardware

- Mode-S Beast board (Silicon Labs CP2105 dual UART, no GPS antenna)
- USB cable connected to Linux server
- ADS-B antenna connected to Beast board

---

## Installation

### 1. Install dependencies

```bash
sudo apt update
sudo apt install -y build-essential debhelper libboost-system-dev \
  libboost-program-options-dev dump1090-fa piaware
```

### 2. Clone this repo

```bash
git clone https://github.com/YOUR_USERNAME/adsb-setup.git
cd adsb-setup
```

### 3. Create persistent USB device symlink

```bash
sudo cp configs/10-beast-splitter.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Verify the symlink was created:
```bash
ls -la /dev/beast
```

### 4. Add your user to dialout group

```bash
sudo usermod -aG dialout $USER
```

Log out and back in for this to take effect.

### 5. Build patched beast-splitter

```bash
cd beast-splitter-src
dpkg-buildpackage -b -uc -us
sudo dpkg -i ../beast-splitter_*.deb
cd ..
```

### 6. Apply configuration files

```bash
sudo cp configs/beast-splitter.default /etc/default/beast-splitter
sudo cp configs/dump1090-fa.default /etc/default/dump1090-fa
```

Edit dump1090-fa config and set your receiver coordinates:
```bash
sudo nano /etc/default/dump1090-fa
```

Change these two lines to your actual location:

RECEIVER_LAT=your_latitude
RECEIVER_LON=your_longitude

Find your coordinates at maps.google.com — right click your location
and copy the coordinates shown.

### 7. Start services in correct order

```bash
sudo systemctl enable beast-splitter dump1090-fa piaware
sudo systemctl start dump1090-fa
sleep 3
sudo systemctl start beast-splitter
sleep 3
sudo systemctl start piaware
```

### 8. Verify everything is running

```bash
sudo systemctl status beast-splitter dump1090-fa piaware
```

Check port layout — should match exactly:
```bash
ss -tlnp | grep -E '30001|30002|30003|30005|30006'
```

Expected output:
LISTEN  *:30001  dump1090-fa     ← Beast input from beast-splitter
LISTEN  *:30002  dump1090-fa     ← Raw output
LISTEN  *:30003  dump1090-fa     ← SBS output
LISTEN  *:30005  beast-splitter  ← piaware/mlat input
LISTEN  *:30006  dump1090-fa     ← Beast output

### 9. Access the map
http://your-server-ip/skyaware/ 

---

## Port Layout

Beast Board
↓ /dev/beast @ 1,000,000 baud
beast-splitter (patched)
↓ Beast format              ↓ Beast format
push → localhost:30001      listen → 0.0.0.0:30005
↓                              ↓
dump1090-fa                    piaware/mlat
(map/decode)             (FlightAware/FR24/ADSBExchange)
↓
lighttpd → /skyaware/

---

## What Was Patched in beast-splitter

### beast_input.cc
The liveness timer that triggers `disconnect()` now only arms itself
when the receiver has active GPS timestamps. Plain Beast boards without
a GPS antenna send one status frame on startup then none after, which
previously caused a disconnect every 300 seconds.

### beast_input.h
- `radarcape_liveness_interval` increased from 15s to 300s
- `reconnect_interval` decreased from 60s to 5s

---

## Troubleshooting

**beast-splitter keeps disconnecting:**
```bash
journalctl -fu beast-splitter | grep -E "connect|status|error"
```
Should show `disabling liveness check` on startup. If not, the patched
binary is not installed — repeat step 5.

**No aircraft on map:**
```bash
cat /run/dump1090-fa/aircraft.json | python3 -m json.tool | \
  grep -E "hex|flight|seen|messages"
```

**dump1090-fa won't start (address in use):**
```bash
ss -tlnp | grep -E '30001|30005'
```
Check no other process owns those ports.

**Web map not loading:**
```bash
sudo systemctl status lighttpd
sudo systemctl enable lighttpd
sudo systemctl start lighttpd
```

If Pi-hole or another service owns port 80, resolve the port conflict
first before starting lighttpd.

---

## Feeding Multiple Networks

This setup feeds simultaneously:
- **FlightAware** via piaware (port 30005)
- **FlightRadar24** via fr24feed (port 30005)
- **ADSBExchange** via adsbexchange feed client (port 30005)

All three pull Beast format data from beast-splitter on port 30005.
EOF
