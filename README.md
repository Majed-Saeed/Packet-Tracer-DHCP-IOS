# Packet Tracer - Configuring DHCP Using Cisco IOS

## Objectives
- Configure a Router as a DHCP Server
- Configure DHCP Relay
- Configure a Router as a DHCP Client
- Verify DHCP and Connectivity

## Topology
- R1, R2, R3 (Cisco Routers)
- PC1, PC2
- DNS Server

## Addressing Table
| Device   | Interface | IPv4 Address   | Subnet Mask       | Default Gateway |
|----------|-----------|----------------|-------------------|-----------------|
| R1       | G0/0      | 192.168.10.1   | 255.255.255.0     | N/A             |
| R1       | S0/0/0    | 10.1.1.1       | 255.255.255.252   | N/A             |
| R2       | G0/0      | 192.168.20.1   | 255.255.255.0     | N/A             |
| R2       | G0/1      | DHCP Assigned  | DHCP Assigned     | N/A             |
| R2       | S0/0/0    | 10.1.1.2       | 255.255.255.252   | N/A             |
| R2       | S0/0/1    | 10.2.2.2       | 255.255.255.252   | N/A             |
| R3       | G0/0      | 192.168.30.1   | 255.255.255.0     | N/A             |
| R3       | S0/0/1    | 10.2.2.1       | 255.255.255.252   | N/A             |
| PC1      | NIC       | DHCP Assigned  | DHCP Assigned     | DHCP Assigned   |
| PC2      | NIC       | DHCP Assigned  | DHCP Assigned     | DHCP Assigned   |
| DNS      | NIC       | 192.168.20.254 | 255.255.255.0     | 192.168.20.1    |

## ⚙️ Steps
1. Configure excluded addresses on R2.  
2. Create DHCP pool for R1 LAN.  
3. Create DHCP pool for R3 LAN.  
4. Configure DHCP relay on R1 and R3.  
5. Configure R2 as DHCP client on G0/1.  
6. Verify DHCP bindings and connectivity between PCs.

