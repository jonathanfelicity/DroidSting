# Lab Report — Android Payload & Post-Exploitation

**Course:** [Course name]  
**Lab:** Android Payload & Post-Exploitation  
**Name:** [Your name]  
**Date:** [Date]  
**Instructor:** [Instructor name]

---

## 1. Objectives

- Generate an Android Meterpreter reverse-TCP payload and sign it for installation.
- Start a listener and receive a Meterpreter session when the payload runs on the target.
- Execute commands on the target device and capture output.

*(Add or adjust objectives to match your course.)*

---

## 2. Environment

| Item | Description |
|------|-------------|
| **Host OS** | e.g. Linux (Ubuntu 22.04) |
| **Target** | e.g. Android emulator / physical device (model, Android version) |
| **Tools** | Metasploit Framework, OpenJDK, apk-tool.sh, run-on-target.py |

---

## 3. Procedure Summary

1. Started the Metasploit listener with LHOST and LPORT.
2. Generated the Android payload with the same LHOST/LPORT and signed the APK.
3. Transferred the signed APK to the target and installed it.
4. Launched the app on the target; a Meterpreter session was received.
5. Interacted with the session and ran commands on the target (e.g. `id`, `cat /proc/version`).

*(Add more detail or screenshots as required.)*

---

## 4. Results / Screenshots

### 4.1 Listener and payload generation

*(Paste or describe: listener started, payload generated and signed.)*

- Example: “Listener started with LHOST=… LPORT=4444. Payload generated and signed as fullperm-signed.apk.”

### 4.2 Session received

*(Screenshot or description: Meterpreter session opened when app was run on target.)*

### 4.3 Commands run on target

*(Screenshot or paste output of at least one command, e.g. `id` or `cat /proc/version`.)*

| Command | Output |
|--------|--------|
| `id` | *(paste output)* |
| *(optional)* | *(paste output)* |

---

## 5. Conclusions

- *(What you learned about payload generation, signing, and callback.)*
- *(Any difficulties and how you resolved them.)*
- *(How this lab relates to mobile security / penetration testing.)*

---

## 6. References

- Lab repository: [Link to your lab folder or README]
- Metasploit Framework: https://www.metasploit.com/
- Android APK signing: https://developer.android.com/studio/publish/app-signing

*(Add any other sources you used.)*
