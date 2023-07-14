The secure transfer of data between devices is paramount within all sectors of the computer industry.  The use of SSH Protocols allows for peace of mind when remotely accessing, transferring, and controlling sensitive content.

Windows is the most popular operating system used in the world and therefore being able to remotely access Windows devices is an important tool within the digital age.  On a related note to that, Windows products are also the most common target of remote security attacks.  Therefore, a firm understanding of how to remotely access Windows devices is important to many different types of computer industry professionals, both cybersecurity, IT, and coding professionals.


## Answers to the Homework Questions:
**What is the Secure Shell (SSH) Protocol?**

Answer: It is an encrypted route for two devices to communicate with each other.

<br>

**What are the typical uses of the SSH protocol?**

Answer:  Remote administration, secure file transfers, secure access to Git repositories, and "managing network infrastructure and other mission-critical system components."

<br>

**How does the SSH protocol work?**

Answer:  It is a client-server relationship where the client is initiating everything.  The client initiates the connection and verifies the identity of the server. Passwords and public key authentication are used.  The two negotiate the parameters and open a secure channel of communication.  After that the two can exchange data with each other.

<br>

**How is the data kept safe when transmitted between the SSH client and server?**

Answer:  Encryption, user authentication, integrity checks, and host key verification.  "During the negotiation the client and server agree on the symmetric encryption algorithm to be used and generate the encryption key that will be used" (see link below for source of quote).

<br>

**What is SFTP?**

Answer:  SSH File Transfer Protocol.  It's a secure, confidential method for transferring files, using the SSH protocol to include encryption and authentication mechanisms.  It has pretty much replaced the previous method of file transfers (FTP), since it is more secure, reliable, and involves easier configurations.

<br>

**What is Windows Remote Desktop Connection?**

Answer:  A built-in tool within the Microsoft OS that allows users to access and remotely control a server or pc over the internet or a local network.  It's possible due to RDP.

<br>

**What is RDP?**

Answer:  Remote Desktop Protocol is Microsoft's proprietary protocol that allows users in a different location to access and control a Windows device thru a GUI, accessing the device's keyboard and mouse as if they were sitting right in front of the computer.  Both an RDP server (such as the Windows computer being targeted) and an RDP client (a client app is needed on the machine doing the accessing).  Due to the propriety nature of it, there are several restrictions to using it. 

<br>

**What is the RDP port number?**

Answer:  3389

It is a well-known number and therefore several security strategies are needeod in order to ensure private connections.  Security strategies include:  setting up a Virtual Private Network (VPN); enabling Network Level Authentication (NLA); restricting access, settings, and software installation to administrators only; limiting the number of incorrect password attempts allowed; setting the highest level of encryption; and/or possibly setting up a non-standard port.

<br><br>

## Links to Sources:
[SSH Protocol](https://www.ssh.com/ssh/protocol/)

[What is RDP? And how to use it](https://www.comparitech.com/net-admin/what-is-rdp/)

<br><br>

## Things I want to know more about
[ChatGPT](https://chat.openai.com/) claims that "Administrators can choose to use a different port if they have specific security requirements or to avoid conflicts with other services using the default port," but the assigned article didn't seem to detail that option.  So I'm curious to learn more about its potential.