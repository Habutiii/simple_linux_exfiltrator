
# simple_linux_exfiltrator

## Overview
This project demonstrates a simple proof-of-concept Linux exfiltration tool written in C. It is intended for educational and research purposes only.

**Warning: This code performs file system operations, network exfiltration, and leaves/removes a file as a footprint. Do not run on any system you do not own or have explicit permission to test.**

## How it works
1. Forks and detaches from the terminal to run in the background.
2. Writes a file `hacked.txt` in the user's `~/Documents` directory as a footprint.
3. Searches recursively for a file named `secret.txt` within the user's home directory (up to 3 levels deep).
4. Reads the contents of `secret.txt` if found.
5. Connects to a local server at `127.0.0.1:8080` via a TCP socket.
6. Sends the contents of `secret.txt` as a URL-encoded query parameter in an HTTP GET request.
7. Deletes the `hacked.txt` footprint file before exiting.

## Usage
**Reciving Server:**
```sh
python3 -m http.server 8080
```

**Build:**
```sh
gcc -o bad bad.c
```

**Run:**
```sh
./bad
```

You must have a file named `secret.txt` somewhere in your home directory (or a subdirectory up to 3 levels deep) for the exfiltration to succeed. You should also have a server listening on port 8080 to receive the exfiltrated data.

## Disclaimer
This code is for demonstration and educational purposes only. Running this code on systems without authorization is illegal and unethical. The author assumes no responsibility for any misuse.
