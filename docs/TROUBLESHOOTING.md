# Troubleshooting

Common issues and fixes for this lab.

---

## "App not installed as package appears to be invalid"

**Cause:** Unsigned APK, or v1-only signing on Android 7+ (Nougat and later).

**Fix:**

1. **Always install the signed APK** (e.g. `fullperm-signed.apk`), not the raw `fullperm.apk`.
2. **Use apksigner for v1+v2 signing** so modern devices accept the package:
   - Install Android build-tools so `apksigner` and `zipalign` are in your PATH.
   - Re-sign: `./apk-tool.sh sign fullperm.apk`
   - Install `fullperm-signed.apk` on the device.

---

## No session when the app runs

**Checks:**

- **Same LHOST/LPORT** for both payload and listener.
- **LHOST** is an IP the target can reach (e.g. your machine’s IP on the same network or VPN).
- **Firewall:** listener port (e.g. 4444) is not blocked on your machine.
- **Target network:** device can reach your IP (no client-side firewall blocking outbound).

---

## run-on-target.py: "Cannot connect to msfrpcd"

**Fix:**

1. Start the RPC daemon in another terminal: `msfrpcd -P yourpassword -S`
2. Use the same password in the script: `-p yourpassword` or `MSFRPC_PASSWORD=yourpassword`
3. If msfrpcd is on another host/port, use `-H` and `-P`.

---

## run-on-target.py: "No active sessions"

**Fix:**

1. Start the listener (e.g. `./apk-tool.sh listen`) and deploy the payload.
2. Open the app on the target so a session is created.
3. Then run `./run-on-target.py` (and optionally `-i SESSION_ID` if you have multiple sessions).

---

## pymetasploit3 / ModuleNotFoundError

**Fix:**

```bash
pip install -r requirements.txt
# or
pip install pymetasploit3
```

Use the same Python (e.g. `python3`) you use to run the script.

---

## msfvenom or msfconsole not found

**Fix:** Install Metasploit Framework (e.g. from [metasploit.com](https://www.metasploit.com/) or your distro’s package). Ensure `msfvenom` and `msfconsole` are in your PATH.

---

## keytool / jarsigner not found

**Fix:** Install OpenJDK, e.g.:

```bash
sudo apt-get install openjdk-17-jdk
```

---

## Keystore passphrase forgotten

**Fix:** Create a new keystore by removing the old one (you will need to re-sign all APKs with the new keystore):

```bash
rm ~/keystores/android-release.keystore
```

Next run of `./apk-tool.sh sign` will create a new keystore and ask for a new passphrase.
