# [cite_start]Test Project [cite: 1]

## [cite_start]IT Network Systems Administration Module A, B – Linux Environment [cite: 2]

### [cite_start]Submitted by: [cite: 3]
* [cite_start]Nguyen Quoc Cuong [cite: 4]
* [cite_start]Nguyen Anh Tuan [cite: 5]
* [cite_start]Ta Ngoc Dung [cite: 6]
* [cite_start]Dinh Ngoc Hai [cite: 7]
* [cite_start]Do Tien Hung [cite: 8]

---

### [cite_start]Contents [cite: 9]
* [cite_start]Contents 2 [cite: 10]
* [cite_start]Introduction to Test Project 3 [cite: 11]
* [cite_start]Introduction 3 [cite: 12]
* [cite_start]Description of project and tasks 3 [cite: 13]
* [cite_start]General configuration 4 [cite: 14]
* [cite_start]Office Network 5 [cite: 15]
* [cite_start]Home network 7 [cite: 16]
* [cite_start]Private cloud 7 [cite: 17]
* [cite_start]Public cloud 8 [cite: 18]
* [cite_start]Service provider 9 [cite: 19]
* [cite_start]Appendix: Topology 10 [cite: 20]

---

### [cite_start]Introduction to Test Project [cite: 21]
[cite_start]The following is a list of sections or information that must be included in all Test Project proposals that are submitted to Vnskill. [cite: 22]
* [cite_start]Contents including list of all documents, drawings and photographs that make up the Test Project [cite: 23]
* [cite_start]Introduction/overview [cite: 24]
* [cite_start]Short description of project and tasks [cite: 25]
* [cite_start]Instructions to the Competitor [cite: 26]
* [cite_start]Equipment, machinery, installations and materials required to complete the Test Project [cite: 27]
* [cite_start]Marking scheme (incl. assessment criteria) [cite: 28]
* [cite_start]Other [cite: 29]

---

### [cite_start]Introduction [cite: 12, 30]
The competition has a fixed start and finish time. [cite_start]You must decide how to best divide your time. [cite: 31] [cite_start]Please carefully read the following instructions! [cite: 32] [cite_start]When the competition time ends, please leave your station in a running state. [cite: 33] [cite_start]The assessment will be done in the state as it is. [cite: 34] [cite_start]No reboot will be initiated as well as powered off machines will not be powered on! [cite: 35] [cite_start]Please use the information below for all the servers and clients. [cite: 36]

[cite_start]**LOGIN** [cite: 37]
* [cite_start]**Username:** root / skill20 [cite: 38]
* [cite_start]**Password:** Passw0rd$ [cite: 39]

[cite_start]**System Configuration** [cite: 40]
* [cite_start]**Region/timezone:** Vietnam/Hanoi (UTC+7) [cite: 41]
* [cite_start]**Locale:** Vietnam (UTF-8) [cite: 42]
* [cite_start]**Key Map:** English US [cite: 43]

[cite_start]When tasked with configuring SSL or TLS you can use a self-signed-certificate. [cite: 44] [cite_start]Please take care to hide any warnings if instructed to do so. [cite: 45]

[cite_start]**Software** [cite: 46]
* [cite_start]For testing purpose, all hosts have been installed with the following test tools: smbclient, curl, lynx, dnsutils, ldap-utils, ftp, lftp, wget, ssh, nfs-common, rsync, telnet, traceroute, tcptraceroute [cite: 47]
* [cite_start]You can find a phpldapadm.iso in the datastore which is contains the Debian install package of PhpLDAPAdmin configuration tool. [cite: 48]

---

### [cite_start]Description of project and tasks [cite: 13, 49]
You're a freelancing IT-professional. [cite_start]Today you have been tasked with implementing a complex IT-environment based on Linux and open source software. [cite: 50] [cite_start]The network consists of an office network with a private cloud for the internal e-mail server and intranet. [cite: 51] Remote access allows the employees to work remotely. [cite_start]A public cloud is used for the company's public website. [cite: 52] [cite_start]You're also tasked with configuring services provided by the ISP "Fast-Provider". [cite: 53]

---

### [cite_start]General configuration [cite: 14, 54]

[cite_start]**Servers and clients** [cite: 55]
[cite_start]The following table: [cite: 56]

| Fully Qualified Domain Name | IP Address | Services |
| :--- | :--- | :--- |
| fw.skill20.net | 192.168.1.1, 192.168.2.1, 200.220.55.1 | Firewall, VPN, DHCP |
| client1.skill20.net | DHCP | --- |
| file.skill20.net | DHCP (192.168.1.2) | SAMBA, NFS, LDAP, DNS |
| private.skill20.net | 192.168.2.2 | WEB, MONITORING |
| public.vnskill.org | 10.10.10.1 | FTP, WEB |
| fw.vnskill.org | 10.10.10.30, 200.220.55.2 | FIREWALL, VPN |
| srvpv01.fast-provider.net | 200.220.55.3 | DNS |
| srvpv02.fast-provider.net | 200.220.55.4 | BACKUP, DNS |
| janes-pc.fast-provider.net | 200.220.55.5 | ---- |

[cite_start]**Networks** [cite: 57]
[cite_start]The following table: [cite: 58]

| network | CIDR | domain |
| :--- | :--- | :--- |
| OFFICE | 192.168.1.0/24 | skill20.net |
| PRIVATE CLOUD | 192.168.2.0/25 | skill20.net |
| PUBLIC CLOUD | 10.10.10.0/27 | vnskill.org |
| SERVICE PROVIDER / INTERNET | 200.220.55.0/28 | fast-provider.net |

---

### [cite_start]Module A: Linux Environment - Private cloud [cite: 60]

[cite_start]**Office Users** [cite: 61]
[cite_start]The following table: [cite: 62]

| username | password | e-mail | home directory |
| :--- | :--- | :--- | :--- |
| adam | Passw0rd$ | adam@skill20.net | /data/home/adam |
| jane | Passw0rd$ | jane@Vnskill.org | /data/home/jane |

#### [cite_start]Office Network [cite: 15, 63]
[cite_start]The office network is used for office work tasks and consists of a server and clients. [cite: 64] [cite_start]Your task is to install and configure services to make it easy for the office workers to collaborate. [cite: 65] [cite_start]You're also tasked with configuring a firewall and the connection to the upstream ISP. [cite: 66] [cite_start]Please refer to the "NETWORKS"-table for information about the subnets used. [cite: 67]

[cite_start]**fw.skill20.net** [cite: 68]
This is the firewall for the office network. [cite_start]It's shared with the private cloud network. [cite: 69]

[cite_start]*Openvpn* [cite: 70]
* [cite_start]Configure site-to-site VPN to fw.Vnskill.org using a tun device all traffic between the office network and the public cloud network should be routed through the tunnel. [cite: 71]
* [cite_start]Use UDP to minimize overhead in the tunnel. [cite: 72]
* Configure client VPN for janes-pc. [cite_start]When connected the user should have the same access to all resources as clients in the office network. [cite: 73]
* [cite_start]This includes the private cloud network and public cloud network. [cite: 74]

[cite_start]*DHCP* [cite: 75]
* Configure DHCP-service for the office network. [cite_start]Add all the necessary options to make all services work. [cite: 76]
* [cite_start]A and PTR records of the clients should be dynamically updated for DNS on file.skill20.net. [cite: 77]
* [cite_start]Make sure that file.skill20.net are always assigned the same address. [cite: 78]

[cite_start]*IPTABLES* [cite: 79]
* [cite_start]All traffic through the firewall should be blocked by default. [cite: 80]
* [cite_start]Traffic originating from the office network is always allowed. [cite: 81]
* [cite_start]Traffic originating from the office network and private cloud network should be translated to the external IP-address when visiting the internet. [cite: 82]
* [cite_start]The HTTPS traffic sourced from OpenVPN client destinated to public cloud network should not go through the Site-to-site VPN. [cite: 83]
* [cite_start]Other traffics sourced from OpenVPN client destinated to public cloud network should go through the Site-to-site VPN. [cite: 84]
* [cite_start]Add all necessary rules for the services to work as intended. [cite: 85]

[cite_start]**file.skill20.net** [cite: 86]
[cite_start]This is the local file and authentication server for the office network. [cite: 87] [cite_start]Please install and configure the following services on the server. [cite: 88]

[cite_start]*LDAP* [cite: 89]
* Install an LDAP-server using OpenLDAP. [cite_start]The LDAP server will be used for authentication for users to login to the local clients. [cite: 90]
* [cite_start]Add all office users to the LDAP database. [cite: 91]

[cite_start]*RAID* [cite: 92]
* Add three extra hard drives each 1GB in size. [cite_start]Configure a RAID 5 array /dev/md0. [cite: 93]

[cite_start]*LVM* [cite: 94]
* [cite_start]Add /dev/md0 as physical volume and make logical volume /dev/file/data. [cite: 95]
* [cite_start]Create necessary volume group and mount the logical volume on /data. [cite: 96]

[cite_start]*SAMBA* [cite: 97]
* [cite_start]Share the folder /data/public-files with public.vnskill.org. [cite: 98]
* [cite_start]Make the access read-only and that no other hosts can access the folder. [cite: 99]

[cite_start]*NFS* [cite: 100]
* [cite_start]Create a shared folder called documents that all authenticated users can access with both read and write permissions. [cite: 101]
* [cite_start]Create and share a home directory for each of the office users in /data/home. [cite: 102]
* [cite_start]The home directory should only be accessible by the respective users. [cite: 103]
* [cite_start]You only need to create home directories to the users found in the table office users above. [cite: 104]
* [cite_start]All shared folders should be located within /data. [cite: 105]

[cite_start]*DNS* [cite: 106]
* [cite_start]Configure DNS zone for skill20.net and add all necessary entries. [cite: 107]
* [cite_start]Lookups to all other zones should be forwarded to srvpv01.fast-provider.net. [cite: 108]
* [cite_start]Configure reverse lookup zone for the office network and private cloud network subnets. [cite: 109]

[cite_start]**client1.skill20.net** [cite: 110]
* Use GNOME as the desktop environment. [cite_start]Login as the user adam. [cite: 111]
* [cite_start]Users login in to the client (both command line and graphical interface) should be authenticated to the LDAP-server on file.skill20.net. [cite: 112]
* [cite_start]Prevent real local users (that are no service accounts) except root from logging in. Note that root is prevented from login in using the GUI per default, you are not to change this behavior. [cite: 113]
* [cite_start]The shared folder "documents" should be mounted for all office users in /mnt/documents. [cite: 114]
* [cite_start]Each user should have access to their home share using NFS. [cite: 115]

---

### [cite_start]Module B: Linux Environment - Public cloud [cite: 116]

#### [cite_start]Home network [cite: 16, 117]
[cite_start]This network is used to simulate a remote worker. [cite: 118]

[cite_start]**janes-pc** [cite: 119]
* Use GNOME as the desktop environment. [cite_start]Create a local user jane and login. [cite: 120]
* [cite_start]Create a script /usr/local/bin/startup.sh that is automatically run through systemd at startup. [cite: 121]
* Name the service loglastboot. [cite_start]The script should touch /last-boot. [cite: 122]
* [cite_start]We will test this by restarting the service. [cite: 123]
* [cite_start]Setup an OpenVPN connection to fw.skill20.net, that jane can open after logging into GNOME. [cite: 124]
* [cite_start]Use the GNOME network-manager. [cite: 125]

#### [cite_start]Private cloud [cite: 17, 126]
[cite_start]The private cloud is used to provide public services to the office users. [cite: 127] [cite_start]For security purposes it's isolated in its own network segment. [cite: 128] [cite_start]Please refer to the "NETWORKS"-table for information about the subnets used. [cite: 129]

[cite_start]**private.skill20.net** [cite: 130]
This is the local web server. [cite_start]It serves the office users under the domain skill20.net. [cite: 131] [cite_start]The office user adam should be able to login using SSH to the root account from client1.skill20.net using private-key authentication. [cite: 132]

[cite_start]*MYSQL* [cite: 133]
* Install a MySQL database server. [cite_start]Use the root user with the password Passw0rd$ to login. [cite: 134]
* [cite_start]Import the database skill20 found in /root/skill20-backup.sql found on your host. [cite: 135]

[cite_start]*Web server* [cite: 136]
* Install an Apache2 webserver and serve the site intranet.skill20.net. [cite_start]Use /www/intranet as the document root. [cite: 137]
* [cite_start]The office users should be authenticated using the LDAP-server on file.skill20.net. [cite: 138]

[cite_start]*Monitoring* [cite: 139]
* To monitor the network setup Icinga2. [cite_start]The web-interface must be accessible on port 8080 and listen for any hostname /ip. [cite: 140]
* Use the username icingaadmin with the password Passw0rd$. [cite_start]Add the following checks: [cite: 141]
* [cite_start]Monitor fw.skill20.net using ICMP. [cite: 142]
* [cite_start]Monitor the status of the website intranet.skill20.net. [cite: 143]

[cite_start]*SSH* [cite: 144]
* [cite_start]To make it possible to manage the website intranet.skill20.net add a user called webmaster with the password Passw0rd$ and give it SSH access. [cite: 145]
* [cite_start]The users home directory should be the same as the document-root of the website. [cite: 146]
* [cite_start]The user should not be allowed to leave the home directory. [cite: 147]
* [cite_start]The user should only be allowed to use the command ping. [cite: 148]

#### [cite_start]Public cloud [cite: 18, 149]
[cite_start]The public cloud is used for production services. [cite: 150] [cite_start]Please refer to the "NETWORKS"-table for information about the subnets used. [cite: 151]

[cite_start]**fw.Vnskill.org** [cite: 152]

[cite_start]*Openvpn* [cite: 153]
* [cite_start]Configure site-to-site VPN to fw.skill20.net - office network. [cite: 154]

[cite_start]*IPTABLES* [cite: 155]
* [cite_start]All traffic through the firewall should be blocked by default. [cite: 156]
* [cite_start]Traffic to and from public.vnskill.org should be hidden behind the external IP-address. [cite: 157]
* [cite_start]Add all necessary rules for the services and tunnels to work as intended. [cite: 158]

[cite_start]*Reverse-Proxy* [cite: 159]
* [cite_start]janes-pc [cite: 160]
* [cite_start]fw.worldskills.org [cite: 161]
* [cite_start]public.worldskills.org [cite: 162]
* [cite_start]HTTPS [cite: 163]
* [cite_start]HTTP [cite: 164]
* [cite_start]Install nginx and create HTTPS reverse-proxy for public.vnskill.org and www.vnskill.org. [cite: 165]
* [cite_start]To external users the websites should only be accessible securely. [cite: 166]
* [cite_start]Use a self-signed certificate and make sure that no certificate warnings are shown when browsing from janes-pc (user jane) using Firefox when not connected to the VPN. [cite: 167]

[cite_start]**public.vnskill.org** [cite: 168]

[cite_start]*SAMBA* [cite: 169]
* [cite_start]Mount /data/public-files on file.skill20.net to the local directory /data/public-files. [cite: 170]
* [cite_start]Make sure the traffic is routed through the site-to-site tunnel. [cite: 171]

[cite_start]*Web server* [cite: 172]
* [cite_start]Install an Apache2 webserver and add two sites: public.vnskill.org and www.vnskill.org. [cite: 173]
* Both sites must be HTTP only. [cite_start]The web-root directory for www.vnskill.org must be set to /var/www. [cite: 174]
* [cite_start]When visiting public.vnskill.org a directory listing of /data/public-files should be displayed. [cite: 175]
* [cite_start]As a basic security measure, make sure that no sensitive information is displayed in the HTTP headers and the footer. [cite: 176]

[cite_start]*FTP* [cite: 177]
* [cite_start]Install an FTP-server using proftpd and add a user called webmaster with the password Passw0rd$. [cite: 178]
* [cite_start]Make sure the root directory is the same directory as the web-root for www.vnskill.org. [cite: 179]
* [cite_start]The user must not leave its home directory. [cite: 180]
* [cite_start]When uploading files, make sure the owner is set to www-data and group www-data. [cite: 181]
* [cite_start]All communication to the FTP server should be encrypted (Explicit SSL). [cite: 182]
* [cite_start]Use Fail2Ban to block a user after three (3) failed login attempts. [cite: 183]
* The user should be blocked for 1 minute. [cite_start]The time limit will not be subject to marking. [cite: 184]

#### [cite_start]Service provider [cite: 19, 185]
[cite_start]The service provider network represents the internet in this scenario. [cite: 186]

[cite_start]**srvpv01.fast-provider.net** [cite: 187]
[cite_start]Provides ISP-services. [cite: 188]

[cite_start]*DNS* [cite: 189]
* Configure DNS zones for vnskill.org and fast-provider.net. [cite_start]Add all necessary entries. [cite: 190]
* [cite_start]Requests for skill20.net should be forwarded to file.skill20.net. [cite: 191]

[cite_start]**srvpv02.fast-provider.net** [cite: 192]
[cite_start]This server is used only for remote backup. [cite: 193]

[cite_start]*DNS* [cite: 194]
* [cite_start]Setup the DNS-server to be a secondary server for the zone vnskill.org. [cite: 195]
* [cite_start]When adding entries to the primary server, they should automatically synchronize. [cite: 196]

---

### [cite_start]Appendix: Topology [cite: 20, 197]
[cite_start]*(Sơ đồ mạng từ mã nguồn được đặt tại đây - xem hình ảnh trong tài liệu gốc).* [cite: 59]

---

### [cite_start]Equipment, machinery, installations and materials required [cite: 198]

[cite_start]**Standard/Administration-PC** [cite: 199]
* [cite_start]Intel i5 processor [cite: 200]
* [cite_start]16GB RAM [cite: 201]
* [cite_start]500GB SSD-Drive [cite: 202]
* [cite_start]1x24 inch LED-Monitors [cite: 203]
* [cite_start]US Keyboard [cite: 204]
* [cite_start]Mouse [cite: 205]

[cite_start]**Highspec/Host-PC** [cite: 206]
* [cite_start]Intel i7 processor [cite: 207]
* [cite_start]32GB RAM [cite: 208]
* [cite_start]500GB SSD-Drive [cite: 209]
* [cite_start]1x24 inch LED-Monitor [cite: 210]
* [cite_start]US Keyboard [cite: 211]
* [cite_start]Mouse [cite: 212]

[cite_start]**SOFTWARE** [cite: 213]
* [cite_start]Debian 9.3 [cite: 214]
* [cite_start]Windows Server 2016 [cite: 215]
* [cite_start]Cisco Virl 1.6.x [cite: 216]
* [cite_start]Microsoft Office 2016 [cite: 217]
* [cite_start]VMWare WorkStation v15.x [cite: 218]
* [cite_start]PDF Reader [cite: 219]
* [cite_start]Putty [cite: 220]
* [cite_start]WinSCP [cite: 221]
* [cite_start]VMWare Esxi 6.7 [cite: 222]