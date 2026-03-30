# 🆘 Common Issues & Fixes

### Shortcut '0' is not working
If you have run the add-on once and the shortcut still doesn't work, the keymap hasn't been loaded into Kodi's memory yet.

#### Solution: Restart Kodi via SSH
For LibreELEC or OSMC users, you can force a refresh without a full reboot:
1. Connect to your Pi via SSH.
2. Run the following command:
   ```bash
   systemctl restart kodi
   ```