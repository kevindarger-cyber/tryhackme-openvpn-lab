# Commands Used

## OpenVPN Client Verification
```bash
sudo apt install openvpn
```

## Locate Downloaded Configuration
```bash
ls -la ~/Downloads
```

## Start OpenVPN
```bash
sudo openvpn <configuration-file>.ovpn
```

## Verify VPN Interface
```bash
ip addr show tun0
```

## Test Remote Reachability
```bash
ping -c 4 <LAB_MACHINE_IP>
```

## Test HTTP
```bash
curl http://<LAB_MACHINE_IP>
```

## Scan Assigned Lab Target
```bash
nmap -Pn <LAB_MACHINE_IP>
```

## Test Alternate HTTPS Service
```bash
curl -k https://<LAB_MACHINE_IP>:8443
```

## Notes
- `<configuration-file>` and `<LAB_MACHINE_IP>` are placeholders.
- The actual `.ovpn` profile is not stored in this repository.
- TryHackMe flags are intentionally omitted.
