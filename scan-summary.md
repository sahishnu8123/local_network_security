
# Local Network Scan Summary

## Objective

To discover active devices on my local network and identify their open ports using Nmap

## Tools Used

- Kali Linux
- Nmap
- Wireshark

## Scanning Method

First, I identified my local network range and performed a host discovery scan

After identifying active devices, I performed a TCP SYN scan to check their port states

I also used Nmap service detection to identify services running on selected ports

## Results

The initial network discovery identified 7 active hosts

The TCP SYN scan identified 6 active hosts during the subsequent scan

### Observed Open Ports

| Device | Open Ports | Identified Services |

| Router | 53, 80, 443 | DNS, HTTP, HTTPS |
| Device 02 | 80, 554, 8000, 9010 | HTTP, RTSP, device service, unidentified |
| Scanning machine | 22 | SSH |

Other discovered devices had closed or filtered TCP ports

## Observations

- Multiple devices were discovered on the network
- Different devices exposed different services
- Some ports were filtered or closed
- Wireshark was used to observe TCP SYN, SYN-ACK and RST packets


