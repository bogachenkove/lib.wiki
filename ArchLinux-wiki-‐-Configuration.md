#### .Xresources
`.Xresources` is the settings file that lets the user configure settings for X client applications.

_For information - https://wiki.archlinux.org/title/X_resources; https://en.wikipedia.org/wiki/X_resources_
| Linux                     | Path                   |
| ------------------------- | -----------------------|
| Your profile              | `~/.Xresources`        |
| Root                      | `/root/.Xresources`    |


_Load a resource file (such as the conventional `.Xresources`), replacing any current settings:<br>_
_`xrdb ~/.Xresources`<br>_
_Load a resource file, and merge with the current settings:<br>_
_`xrdb -merge ~/.Xresources`_

##### i3config
To use `i3config`, need to move it (after renaming it from `i3config` to `config``) to your settings directory located in your profile folder.<br>

READ ME - https://i3wm.org/docs/userguide.html; https://wiki.archlinux.org/title/i3
| Linux                     | Path                   |
| ------------------------- | -----------------------|
| Your profile              | `~/.config/i3/config`        |
| Root                      | `/root/.config/i3/config`    |

##### firewall

# 22/tcp - SSH
# 21/tcp - FTP
# 631/tcp - Internet Printing Protocol
# 3000/tcp - AdGuard Home setup web page
# 67/udp - DHCP server v4
# 68/udp - DHCP client v4
# 546/udp - DHCP client v6
# 547/udp - DHCP server v6
# 123/udp - NTP
# 9050/tcp - TOR
# 5355 - LLMNR
# 853 - DoT is used for TCP port, DoQ is used for UDP port
# 443 - HTTPS and DNSCrypt
# 5443 - DNSCrypt old
# 80 - HTTP
# 8080-8081 - HTTP-alternative
# 53 - DNS
# 5353 - mDNS
# 8118/tcp - Privoxy
# 993 - IMAPS
# 465 - SMTP