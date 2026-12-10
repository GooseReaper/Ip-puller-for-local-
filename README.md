# Local IP finder

Prints this computer's local (LAN) IP address, for example `192.168.1.42`. Handy when setting up port forwarding, SSH, or a dev server you want to reach from your phone.

It only finds **your own** machine's address. It doesn't look up anyone else's.

## Usage

```bash
python local_ip.py
```

## How it works

It opens a UDP socket "toward" `8.8.8.8` and asks the OS which local interface it would use. No packets are actually sent.
