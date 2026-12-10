# TryHackMe Writeups
 
My walkthroughs from [TryHackMe](https://tryhackme.com/) challenges, rewritten as follow-along guides rather than just personal notes.
 
---
 
## Keylogger Traffic Analysis "Packed Light" — Finding the Flag
 
**Challenge type:** Network forensics / packet analysis
**Tools used:** Wireshark, Notepad, CyberChef
 
### Overview
 
This challenge gives you a packet capture (`.pcap`). A script called `updates.py` turns out to be a keylogger that encodes and encrypts everything typed, then sends it to a command-and-control (C2) server hidden inside an HTTP cookie. The goal is to pull that data out, decode it, decrypt it, and reveal the flag.
 
| Tool | Purpose |
|---|---|
| Wireshark | Open the capture, find `updates.py` and the cookies |
| Notepad | Store the script and the cookie values |
| CyberChef | From Base64, then XOR to decrypt |
 
---
 
### Part 1: Finding the Keylogger
 
**Step 1 — Extract and open:** Extract the downloaded file, then open the capture in Wireshark.
 
**Step 2 — Filter for HTTP:** Type `http` in the filter bar and press Enter. Find the `updates.py` file in the list.
 
**Step 3 — Follow the TCP stream:** Right-click the `updates.py` packet → **Follow → TCP Stream**. Copy everything from `import requests` down, and paste it into Notepad.
 
**Step 4 — Read the script.** A few details give away what it does:
 
- `pynput` is a library that can log keystrokes — this is a keylogger.
- `C2_URL` is a command-and-control server: a computer or network hub an attacker uses to send instructions to infected devices and receive stolen data back.
- `.encode` shows the data is being encoded.
- The data is put into a value called `hotel_sess_state` and sent to the C2 server.
- A function logs every keystroke typed — classic keylogging.
 
**Flow of the script:** keystroke → captured → Base64 encoded → placed in a cookie → sent to the C2 server.
 
---
 
### Part 2: Retrieving the Stolen Data
 
**Step 5 — Filter for the cookies:**
 
```
http.cookie contains "hotel_sess_state"
```
 
This finds every packet carrying a cookie with that name.
 
**Step 6 — Inspect a packet:** Select the first result, expand **Hypertext Transfer Protocol**, and find the cookie value, e.g.:
 
```
Cookie: hotel_sess_state=HA==
```
 
**Step 7 — Collect every value.** Go through the packets one by one and record each cookie value in Notepad.
 
Full cookie list:
 
```
HA==,AA==,BQ==,Mw==,Hg==,ew==,Og==,fA==,Fw==,eQ==,Ow==,Fw==,Pw==,fA==,PA==,Kw==,IA==,eQ==,Jg==,Lw==,Fw==,eA==,Pg==,LQ==,Gg==,Fw==,MQ==,eA==,PQ==,NQ==
```
 
---
 
### Part 3: Decoding and Decrypting
 
**Step 8 — Decode from Base64 in CyberChef:** Paste a value like `HA==` into the Input section, search for **base64**, and drop in **From Base64**. The output is still encrypted — it needs XOR decryption next.
 
**Step 9 — Understand the XOR key.** The key is made of two parts joined together:
 
```
p1 = "H0t3lSt@ff0Nly"
p2 = "K3epS3cr3t!"
```
 
Full key: `H0t3lSt@ff0NlyK3epS3cr3t!`
 
Each keystroke was encrypted with the first character of this key — e.g. if the first keystroke was `X`, it was XORed with `H`.
 
**Step 10 — Decrypt with XOR in CyberChef:** Search for **XOR** and drag it into the recipe. Set the key to `H`, and change the output format to **UTF8**.
 
**Step 11 — Get the flag:** Copy each full cookie value into CyberChef with the recipe above applied. The decrypted output reveals the flag.
 
---
 
### Quick Recap
 
- **Wireshark:** filter `http`, follow the TCP stream of `updates.py`, and read the keylogger script.
- **Wireshark:** filter `http.cookie contains "hotel_sess_state"` to find the stolen keystrokes.
- **CyberChef:** From Base64, then XOR with the key, output in UTF8.
- **Result:** the flag.
 
---
 
*Part of my [cybersecurity club lab series](https://github.com/alexandertech56) — see also: [Wireshark-labs](https://github.com/alexandertech56/Wireshark-labs), [Cisco-Packet-Tracer-Labs](https://github.com/alexandertech56/Cisco-Packet-Tracer-Labs)*
 
