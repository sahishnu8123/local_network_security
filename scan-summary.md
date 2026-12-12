
# Service Research

During the network scan, I found different open ports on the router, other connected devices and my own scanning machine

I researched the common purposes of these services to understand why they are used.

 Port  Service Purpos|

 22 - SSH- Allows secure remote access to a system |
 53 - DNS - Helps translate domain names into IP addresses |
 80 - HTTP - Used to access web pages and device web interfaces |
 443 - HTTPS -Provides encrypted web communication |
 554 - RTSP - Commonly used for video streaming |
 8000 - Hikvision IPCam service - Identified by Nmap as a camera control service |
 9010- Unidentified - Nmap reported an uncertain service identification |

## My Observations

The router had web and DNS-related ports open

Another discovered device exposed web, RTSP and camera-related services. Nmap identified it as a possible Hikvision NVR or camera

Port 22 was found open on my Kali scanning machine

Port 9010 could not be identified with confidence

