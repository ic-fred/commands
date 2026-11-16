# Bluetooth & Pairing - Linux

## Step 1: Install the Bluetooth Software

Open your terminal and run the command that matches your Linux distribution.

```bash
sudo apt install bluetooth bluez
```


## Step 2: Start and Enable the Bluetooth Service

By default, the Bluetooth service may not run automatically at boot. Enable and start it using `systemctl`

1. Start Bluetooth immediately:

```bash
sudo systemctl start bluetooth.service
```

2. Enable Bluetooth to start on every boot:

```bash
sudo systemctl enable bluetooth.service
```

3. Check the status to ensure it is active:

```bash
sudo systemctl status bluetooth.service
```

## Step 3: Connect Your Devices

To pair and connect a Bluetooth keyboard in a headless Linux environment, use the interactive bluetoothctl command-line utility. Because you do not have a graphical screen to click confirmation prompts, registering a KeyboardOnly agent is essential to handle PIN codes smoothly.

1. Launch and configure:

```bash
bluetoothctl
```

Once inside the `[bluetooth]#` prompt, run the following commands one by one to power on the adapter and set up the pairing agent:

2. Turn on the bluetooth controller:

```bash
power on
```

3. Register a keyboard-capable agent and set it as default:

```bash
agent KeyboardOnly
default-agent
```

4. Scan and Locate Your Keyboard:

```bash
scan on
```

Put your Bluetooth keyboard into pairing mode (usually by holding down a dedicated Bluetooth button or Fn + a key until an LED flashes rapidly).

5. Identify your keyboard's MAC address:

Watch the terminal output for your keyboard's name and note its hardware address (formatted as `XX:XX:XX:XX:XX:XX`).

6. Stop scanning once you see it:

```bash
scan off
```

7. Initiate pairing:

```bash
pair 6a:5d:4f:3e:2c:1b
```

Note on PIN codes: The terminal will likely display a 6-digit passkey (e.g., Passkey: 123456). Type that exact number on the Bluetooth keyboard itself and press Enter on that keyboard

8. Trust the device so it reconnects automatically after reboots:

```bash
pair 6a:5d:4f:3e:2c:1b
```

9. Establish the connection:

```bash
pair 6a:5d:4f:3e:2c:1b
```
10. Exit the utility:

```bash
exit
```


## Troubleshooting Headless Reconnections

* Adapter stays off after reboot: If Bluetooth is disabled when your headless machine boots up, edit `/etc/bluetooth/main.conf` (using `sudo nano /etc/bluetooth/main.conf`), find the `[Policy]` section, and uncomment or add `AutoEnable=true`.

* Soft-blocked adapter: If `power on` fails with a `Blocked through rfkill` error, exit `bluetoothctl` and run `sudo rfkill unblock bluetooth`.
