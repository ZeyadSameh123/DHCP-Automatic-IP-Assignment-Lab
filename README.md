# DHCP-Automatic-IP-Assignment-Lab

## Description
This project demonstrates how to configure a DHCP server to automatically assign IP addresses to multiple client devices. It focuses on dynamic IP allocation network management 

## Tools Used
- DHCP Server (Router Or Linux Server)
- Client Devices (Windows/Linux machines)
- CLI Commands (dhclient, ipconfig /renew)

## What I Did 
1. Configuration the DHCP server with a defined IP addrees range
2. Connected multiple client devices to the network
3. checked IP configrution on each device before DHCP assignment
4. Enable DHCP on each client device
5. Renewed IP addresses using system commands
6. Verified that each device received a unique IP automatically

## Steps
### Before DHCP Configurtion
- Device 1: No IP / Manual IP
  <img width="867" height="873" alt="Screenshot 2026-03-30 222859" src="https://github.com/user-attachments/assets/f975729a-0a28-405a-895a-b30f34ecebe6" />
- Device 2: No IP / Manual IP
  <img width="860" height="879" alt="Screenshot 2026-03-30 222945" src="https://github.com/user-attachments/assets/7f287b7e-b49a-4375-aa77-e98828c662ba" />
- Device 2: No IP / Manual IP
  <img width="863" height="886" alt="Screenshot 2026-03-30 223018" src="https://github.com/user-attachments/assets/668260b4-982c-4085-a2d1-6215ed9394ae" />
- Device 3: No IP / Manual IP
  <img width="863" height="886" alt="Screenshot 2026-03-30 223018" src="https://github.com/user-attachments/assets/54413253-d911-48f4-8439-120ebeb93ffa" />
- Device 4: No IP / Manual IP
  <img width="873" height="885" alt="Screenshot 2026-03-30 223048" src="https://github.com/user-attachments/assets/09a2011e-bb71-4f7f-b95d-b2ab54ea4f21" />

### After DHCP Configurtion 
- Device 1: Received IP automatically
  <img width="864" height="876" alt="Screenshot 2026-03-30 222924" src="https://github.com/user-attachments/assets/f561b057-5c2e-45ac-b41d-3c35158dd279" />
- Device 2: Received IP automatically
  <img width="867" height="880" alt="Screenshot 2026-03-30 223000" src="https://github.com/user-attachments/assets/56fad37f-1c57-4d5f-b450-d67e8dd6c907" />
- Device 3: Received IP automatically
  <img width="869" height="885" alt="Screenshot 2026-03-30 223034" src="https://github.com/user-attachments/assets/2160f96b-4695-4df9-a11b-60d30d50bf6f" />
- Device 4: Received IP automatically
  <img width="870" height="880" alt="Screenshot 2026-03-30 223059" src="https://github.com/user-attachments/assets/84391ef5-cab6-4b9a-97cb-f242548884b6" />

### CLI Output
<img width="865" height="842" alt="Screenshot 2026-03-30 223132" src="https://github.com/user-attachments/assets/6d385756-1d27-4ee1-b3ea-210267434123" />
*This screenshot shows the DHCP server configuration and the IPs assigned to the connected devices*

## Result
All devices successfully obtained IP addresses automatically from the DHCP server. This confirms that the DHCP configuration is working correctly and efficiently managing network IP allocation 

## Note 
This project demonstrates how DHCP simplifies network management by eliminating the need for manual IP configuration






  

  



