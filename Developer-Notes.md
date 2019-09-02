## Testing Oximeter Connection

To test Raspberry Pi with the Oximeter emulator:

`sudo python OximeterEmulator.py`

NOTE: sudo is required to fake a new serial port connection

## Getting systemd logs of Sleep Monitor

`journalctl -u sleep_monitor.service`

