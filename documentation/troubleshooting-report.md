1. Incident Description:
A user reports that their computer is connected to the office network but cannot access websites.

2. Objective:
To investigate the connectivity problem using Windows networking commands.

3. Commands Used

- ipconfig
- ping
- nslookup

4. Investigation and Findings
IP Configuration
Command: ipconfig /all
Purpose: To examine the computer's network configuration.
Findings: The network information displayed all the information needed including default gateway, dns server and IPv4 address

Connectivity Test
Command: ping 8.8.8.8
Purpose: To test external IP connectivity.
Findings: It didn't output any error message but confirmed pinging

DNS Resolution
Command: nslookup google.com
Purpose: To test DNS resolution.
Findings: The DNS server timed out

5. Conclusion
The network connectivity problem was due to a dns server resolution issue. 
