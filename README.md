# Lab-6-C
# Queston 1: Analyse packet1.pcap and find the flag. 
The file packet1.pcap was analysed using Wireshark and the strings command in Kali Linux.
During the analysis, an encoded Base64 string was discovered:
U1VDVEYyMDIze2FpX2lzX2Nvb2x9
After decoding the string using the Base64 decoder, the flag was successfully obtained.

Flag: SUCTF2023{ai_is_cool}

<img width="495" height="433" alt="image" src="https://github.com/user-attachments/assets/ce8ae8ae-a9ec-4302-b7ec-0b02f8d8edf9" />

 <img width="559" height="90" alt="image" src="https://github.com/user-attachments/assets/00979ff7-e9bc-473f-91d9-a6f84409fee0" />

# Question 2: Analyse packet2.pcap and find the flag. 
The file packet2.pcap was analysed using Wireshark. During the analysis, an FTP data transfer containing a shortened URL was discovered.
The URL led to a Google Docs document titled "Club Tux", which contained Pigpen cipher symbols. The symbols were decoded to obtain the message "EX MACHINA AVA".

Flag: SUCTF2023{EX MACHINA AVA}

<img width="929" height="496" alt="image" src="https://github.com/user-attachments/assets/a908a471-1deb-4e4e-a644-21fcf7feb3d9" />

<img width="493" height="185" alt="image" src="https://github.com/user-attachments/assets/04bfebec-4719-45b5-8006-311f28dea1b8" />

<img width="1013" height="305" alt="image" src="https://github.com/user-attachments/assets/8761a0d8-deef-4c1b-bf6b-56ca9c1bc047" />



# Question 3: Interpret an Nmap Output 
 
PORT     STATE SERVICE VERSION 
21/tcp   open  6p     vs6pd 2.3.4 
22/tcp   open  ssh     OpenSSH 5.3p1 
80/tcp   open  hBp    Apache 2.2.8 
139/tcp  open  netbios-ssn 
445/tcp  open  microso6-ds Windows 7 Professional 7601 Service Pack 1 
 
Questions: 
## 1.	What can an attacker do with each port?
   
Port 21 – FTP (vsftpd 2.3.4)
An attacker may attempt anonymous login, access files, or exploit FTP vulnerabilities to gain unauthorized access.

Port 22 – SSH (OpenSSH 5.3p1)
An attacker may attempt password guessing or exploit weaknesses in the outdated SSH version.

Port 80 – HTTP (Apache 2.2.8)
An attacker may access the website, identify web vulnerabilities, and exploit outdated web server components.

Port 139 – NetBIOS
An attacker may gather network information, enumerate shared resources, and identify connected devices.

Port 445 – Microsoft-DS (Windows 7)
An attacker may enumerate SMB shares, access exposed files, or exploit SMB vulnerabilities to gain unauthorized access.


## 2.	What vulnerabilities are likely present based on the version?

   
vsftpd 2.3.4:CVE-2011-2523, a backdoor vulnerability that may allow remote command execution.
OpenSSH 5.3p1: Outdated SSH version with potential security weaknesses.
Apache 2.2.8: Multiple known vulnerabilities due to outdated software.
Windows 7 SP1 (SMB): Potential MS17-010 (EternalBlue) vulnerability if the system is unpatched.


## 3.	Which one is the highest risk and why? 

Port 21 (FTP – vsftpd 2.3.4) is considered the highest risk because it has a known backdoor vulnerability (CVE-2011-2523). An attacker may exploit this vulnerability to execute commands remotely and gain unauthorized access to the system.


## 4.	What attack path can be built from this?
   
Reconnaissance: Scan the target to identify open ports and services.

Initial Access: Attempt to exploit the vsftpd 2.3.4 vulnerability through port 21.

System Enumeration: Gather information about users, files, and network shares.

Further Exploitation: Investigate SMB vulnerabilities through ports 139 and 445.

System Compromise: Gain unauthorized access and potentially compromise sensitive information.


## 5.	What should be the remediation?


Port 21: Upgrade vsftpd to a secure version or disable FTP if unnecessary.

Port 22: Upgrade OpenSSH and enforce strong passwords or key-based authentication.

Port 80: Upgrade Apache and apply security patches.

Port 139: Disable NetBIOS if unnecessary and restrict network access.

Port 445: Apply MS17-010 security updates, disable SMBv1, and restrict SMB access.


 <img width="929" height="629" alt="image" src="https://github.com/user-attachments/assets/ffbf3715-2261-45d7-8803-07ece2813e3d" />



# Queston 4: Identify the OS (OS Fingerprinting) - TTL 
 
Image 1 

 <img width="792" height="278" alt="image" src="https://github.com/user-attachments/assets/28237e2d-c01a-4a18-9228-48f2d83f670f" />

 
Answer:  
•	 TTL Value: 64
•	Operating System: Linux

Image 2 

 <img width="442" height="302" alt="image" src="https://github.com/user-attachments/assets/5ec74384-928b-4887-8a59-11cd82f03563" />
 
 
Answer:  
•	 TTL Value: 255
•	Operating System: Network device (commonly associated with Cisco devices).

Image 3:

  <img width="810" height="186" alt="image" src="https://github.com/user-attachments/assets/e381f156-cc20-471b-bc90-7439112ca417" />

 
Answer:  
•	 TTL Value: 128
•	Operating System: Windows



# Question 5: Analyse the Nessus file  
 
Upload to your nessus (Network_Scan.nessus) and analyse the files. Focus on critical or high findings that was identifies in analysis named “Ghostcat”. 
 
## 1.	What is the affected Port number 
The affected port number is 8009.
## 2.	What is the Affected protocol  
The affected protocol is TCP using the AJP13 service.
## 3.	What is the CVSS Score of vulnerability found 
The CVSS v3 base score is 9.8 (Critical).
## 4.	Can you find any exploit related to this vulnerability? 
Yes. The Nessus report confirms that an exploit is available. The exploit code maturity is Proof of Concept (PoC).
## 5. Find CVE for this vulnerability. 

             The CVE numbers are:
•	CVE-2020-1938

•	CVE-2020-1745



