## **Protocols Used in Email System**
The email communication is done via three protocols in general. They are listed below.
* IMAP
* POP3
* SMTP

**IMAP**:
INTERNET MESSAGE ACESS PROTOCOL. This protocol is used while receiving an email. When one uses IMAP, the emails will be present in the server and not get downloaded to the user’s mail box and deleted from the server. This helps to have less memory used in the local computer and server memory is increased.By default, the IMAP protocol works on two ports:
* Port 143 - this is the default IMAP non-encrypted port
* Port 993 - this is the port you need to use if you want to connect using IMAP securely

**POP3**:
POST OFFICE PROTOCOL VERSION 3.This protocol is also used for incoming emails. The main difference with the both protocols is that POP downloads the entire email into the local computer and deletes the data on the server once it is downloaded. This is helpful in a server with less free memory. Current version of POP is POP3.By default, the POP3 protocol works on two ports:
* Port 110 - this is the default POP3 non-encrypted port
* Port 995 - this is the port you need to use if you want to connect using POP3 securely

**SMTP**:
SIMPLE MAIL TRANSFER PROTOCOL.It is used to send mails to email servers.
By default, the SMTP protocol works on three ports:
* Port 25 - this is the default SMTP non-encrypted port
* Port 2525 - this port is opened on all SiteGround servers in case port 25 is filtered (by your ISP for example) and you want to send non-encrypted emails with SMTP
* Port 465 - this is the port used if you want to send messages using SMTP securely 

### Terms Used:
**MailServer:**
A mail server is a computer application. This application receives incoming emails from the local users (people within same domain) as well as remote senders and forwards outgoing email for delivery. A computer having such an application installed can also be called as a mail server. 

**DNS:**
The DNS stands for Domain Name System. The purpose of the DNS is to translate the domain names to the IP addresses and vice-versa. The DNS is used here to find out the mail server of the other side. This information is retrieved from the DNS and the email message is sent to the particular email address.

****## How Email Works:****
