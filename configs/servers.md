# Server settings

## HQ Server (VLAN 40)
| Setting | Value |
|---|---|
| IP / Mask | 10.10.1.162 / 255.255.255.240 |
| Gateway | 10.10.1.161 |
| DNS | 10.10.1.162 |
| Services | DNS (On), HTTP (On) |
| DNS record | `www.company.local` → A → `10.10.1.162` |

## Internet-Server (behind ISP-R)
| Setting | Value |
|---|---|
| IP / Mask | 8.8.8.8 / 255.255.255.0 |
| Gateway | 8.8.8.1 |
| Services | HTTP (On) |
