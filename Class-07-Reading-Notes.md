# Readings: Network Connectivity
## It is extremely important for administrators to ensure their networks are setup correctly, securely, and with the ability to remote in to support users.

## Reading: [SSH Protocol](https://www.ssh.com/ssh/protocol/)

## What is the Secure Shell (SSH) Protocol?
- SSH is a protocol that allows administrators to securely remote into another computer in order to provide support.

## What are the typical uses of the SSH protocol?
- Typical uses include providing secure access for users and automated processes, interactive and automated file transfers, 
issuing remote commands, and managing network infrastructure and other mission-critical system components. 
### Source: https://www.ssh.com/academy/ssh/protocol

## How does the SSH protocol work?
- Using the client-server model, a client computer connects securely to a server using SSH.  It provides public key cryptography to ensure authentication to the server during setup, and, after setup's complete, SSH utilizes encryption and hashing to ensure integrity of communications between the client and server.

## How is the data kept safe when transmitted between the SSH client and server?
- Data is kept safe by first requiring authentication, usually in the form of private and public keys, before connection's established and ensuring the integrity and security of communications using encryption such as Advanced Encryption Standard, or AES.

## What is SFTP?
- Secure File Transfer Protocol is used to send files securely.

## Reading: [What is RDP? And how to use it](https://www.comparitech.com/net-admin/what-is-rdp/)

## What is Windows Remote Desktop Connection?
- It enables users to connect to Windows devices in different locations through the Internet or local network.

## What is RDP?
- Remote Desktop Protocol enables users to connect to devices in different locations and use it as though they were sitting in front of it.

## What is the RDP port number?
- 3389

## Things I want to know more about
- I would like to gain a better understanding of various encryption technologies and the different integrity protocols