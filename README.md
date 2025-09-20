# Cyber-Security-Internship-Task-1

Cybersecurity Fundamentals Cheat Sheet
1️⃣ CIA Triad

The core principles of security:

Confidentiality 🔒

Ensures only authorized people can access data.

Example: Encrypting sensitive files, using strong passwords.

Integrity ✅

Ensures data is accurate and not tampered with.

Example: Hashing (SHA256), digital signatures, checksums.

Availability 🌐

Ensures systems and data are accessible when needed.

Example: Redundant servers, backups, DDoS protection.

2️⃣ Threat Types

Common ways attackers target systems:

Phishing 🎣 → Fake emails/websites tricking users into giving credentials.

Malware 🦠 → Malicious software (virus, worm, trojan) damaging or stealing data.

DDoS (Distributed Denial of Service) 🌊 → Overloading servers to crash services.

SQL Injection (SQLi) 🗃️ → Injecting malicious SQL queries into databases via input fields.

Brute Force Attack 🔑 → Guessing passwords repeatedly until success.

Ransomware 💰 → Encrypting victim’s files and demanding payment.

3️⃣ Attack Vectors

How attacks are delivered:

Social Engineering 🕵️

Manipulating humans into revealing confidential information.

Example: Pretending to be IT support to get a password.

Wireless Attacks 📡

Exploiting Wi-Fi (man-in-the-middle, Evil Twin, cracking weak WPA keys).

Insider Threats 👤


2. Lab environment Link :

3. Linux Fundamentals Cheat Sheet
🔹 Basic Commands

pwd → Show current directory (Print Working Directory)

ls → List files

ls -l → Long listing (permissions, size, date)

ls -a → Show hidden files

cd <dir> → Change directory

touch file.txt → Create empty file

mkdir dir → Create directory

rm file.txt → Remove file

rm -r dir → Remove directory recursively

cp file1 file2 → Copy file

mv old new → Rename or move

🔹 File Viewing & Editing

cat file.txt → Show file contents

less file.txt → View file (scrollable)

head -n 10 file.txt → Show first 10 lines

tail -n 10 file.txt → Show last 10 lines

nano file.txt → Edit file (simple editor)

vim file.txt → Edit file (advanced editor)

🔹 File Permissions

ls -l → Show permissions (r = read, w = write, x = execute)

chmod 755 file → Change permissions

chown user:group file → Change ownership

🔹 System Info

uname -a → Kernel + system info

hostname → Show system hostname

whoami → Show current user

id → Show user ID and groups

df -h → Disk usage

du -sh dir → Directory size

top → Show running processes

htop → Interactive process viewer (if installed)

🔹 User Management

adduser username → Add user

passwd username → Change password

su - user → Switch user

who → Show logged in users

groups → Show groups

🔹 Networking

ip a → Show IP addresses

ping google.com → Test connectivity

curl http://site.com → Fetch website data

wget http://site.com/file → Download file

scp file user@host:/path → Secure copy to remote

ssh user@host → Connect to remote machine

🔹 Package Management

Debian/Ubuntu (apt):

sudo apt update && sudo apt upgrade → Update system

sudo apt install pkg → Install package

sudo apt remove pkg → Remove package

RHEL/CentOS/Fedora (yum/dnf):

sudo yum install pkg / sudo dnf install pkg

sudo yum remove pkg

🔹 Process Management

ps aux → Show running processes

kill <pid> → Kill process

kill -9 <pid> → Force kill

jobs → Show background jobs

fg %1 → Bring job to foreground

bg %1 → Run job in background

🔹 File Search

find /path -name file.txt → Find file by name

grep "text" file.txt → Search text in file

grep -r "text" /dir → Search recursively

🔹 Archiving & Compression

tar -cvf archive.tar files → Create tar

tar -xvf archive.tar → Extract tar

gzip file → Compress

gunzip file.gz → Decompress

🔹 Shortcuts & Tricks

ctrl + c → Stop process

ctrl + z → Suspend process

!! → Run last command

!abc → Run last command starting with "abc"

history → Show command history

clear → Clear terminal


4.Networking Fundamentals Cheat Sheet
1️⃣ OSI Model Layers (7 Layers)

The Open Systems Interconnection (OSI) model explains how data travels through a network:

Physical (Layer 1) ⚡

Cables, switches, signals, bits.

Concern: Transmission of raw bits over media.

Data Link (Layer 2) 🔗

MAC addresses, Ethernet, ARP.

Concern: Node-to-node communication, error detection.

Network (Layer 3) 🌍

IP addressing, routing.

Concern: Deliver packets from source to destination.

Transport (Layer 4) 🚚

TCP, UDP (port numbers).

Concern: Reliable (TCP) vs. fast (UDP) delivery.

Session (Layer 5) 💬

Establish, manage, terminate sessions.

Example: Authentication, remote login sessions.

Presentation (Layer 6) 🎨

Data translation, encryption, compression.

Example: SSL/TLS encryption, character encoding.

Application (Layer 7) 📱

End-user protocols: HTTP, FTP, DNS, SMTP.

2️⃣ TCP/IP Protocol Suite (4 Layers)

The real-world model used in the internet (simplified OSI):

Application Layer → HTTP, HTTPS, DNS, FTP, SMTP.

Transport Layer → TCP (reliable, connection-oriented), UDP (faster, no guarantee).

Internet Layer → IP (IPv4/IPv6), ICMP, ARP.

Network Access Layer → Ethernet, Wi-Fi, physical transmission.

3️⃣ DNS & HTTP/HTTPS Deep Dive

DNS (Domain Name System) 🌍

Converts domain names → IP addresses.

Hierarchy: Root → TLD (.com, .org) → Authoritative → Local DNS resolver.

Records: A (IPv4), AAAA (IPv6), MX (Mail), CNAME (Alias).

HTTP (Hypertext Transfer Protocol) 📄

Application layer protocol for web communication.

Works on port 80 (unencrypted).

HTTPS (HTTP Secure) 🔐

HTTP + SSL/TLS encryption → protects confidentiality & integrity.

Works on port 443.

4️⃣ IP Addressing, Subnetting, and NAT

IP Addressing

IPv4: 32-bit, e.g., 192.168.1.1.

IPv6: 128-bit, e.g., 2001:0db8::1.

Private IPv4 ranges:

10.0.0.0 – 10.255.255.255

172.16.0.0 – 172.31.255.255

192.168.0.0 – 192.168.255.255

Subnetting

Divides a network into smaller networks.

Example: /24 = 255.255.255.0 → 256 addresses.

Formula: 2^(32 - prefix) = number of hosts.

NAT (Network Address Translation)

Translates private IPs ↔ public IPs for internet access.

Types:

Static NAT → One-to-one mapping.

Dynamic NAT → Many private → pool of public IPs.

PAT (Port Address Translation) → Many-to-one, most common (home routers).

5.Concepts — short & clear

Symmetric encryption

Single shared secret (same key to encrypt & decrypt).

Fast, used for bulk data. Examples: AES (AES-128/192/256).

Key distribution is the hard part.

Asymmetric (public-key) encryption

Key pair: public (can share) and private (kept secret).

Public key encrypts, private key decrypts (or private signs, public verifies).

Slower; often used to exchange symmetric keys (hybrid crypto). Examples: RSA, ECC.

Hashing

One-way mapping data → fixed-length digest.

Used for integrity checks and password storage (with salts & slow KDFs).

MD5: obsolete for security (collisions).

SHA-256: secure standard for many uses.

Digital Certificates & SSL/TLS

X.509 certificate binds an identity (domain, org) to a public key; signed by a CA.

TLS (successor to SSL) uses asymmetric crypto for key exchange + symmetric for session encryption; provides confidentiality, integrity, and authentication.

🛠 OpenSSL Hands-On — commands & examples

Replace filenames and values where noted. These are runnable commands.

1) Install OpenSSL

Most Linux/macOS have it preinstalled. To check:

openssl version

2) Symmetric encryption (AES) — encrypt/decrypt files

Encrypt a file with a passphrase (AES-256-CBC):

# Encrypt
openssl enc -aes-256-cbc -salt -pbkdf2 -in plain.txt -out plain.txt.enc

# Decrypt
openssl enc -d -aes-256-cbc -pbkdf2 -in plain.txt.enc -out decrypted.txt


Notes:

-salt and -pbkdf2 improve key derivation from passphrase.

To supply a key & IV directly (advanced), use -K <hexkey> -iv <hexiv>.

Encrypt/decrypt a short message from stdin (quick test):

echo "hello secret" > msg.txt
openssl enc -aes-256-cbc -salt -pbkdf2 -in msg.txt -out msg.enc
openssl enc -d -aes-256-cbc -pbkdf2 -in msg.enc

3) Asymmetric encryption — RSA keypair, encrypt/decrypt
Generate RSA private key (2048 bits) and public key:
openssl genpkey -algorithm RSA -out private.pem -pkeyopt rsa_keygen_bits:2048
openssl rsa -in private.pem -pubout -out public.pem

Encrypt with public key (for small data)

RSA can only encrypt small messages (use hybrid approach in real apps):

# Encrypt (PKCS#1 v1.5)
openssl rsautl -encrypt -inkey public.pem -pubin -in small.txt -out small.txt.enc

# Decrypt
openssl rsautl -decrypt -inkey private.pem -in small.txt.enc -out small.txt.dec

Recommended hybrid pattern (generate symmetric key, encrypt data, encrypt key with RSA)
# 1) generate random AES key
openssl rand -out sym.key 32   # 32 bytes = 256 bits

# 2) encrypt file with AES using that key
openssl enc -aes-256-cbc -in bigfile.dat -out bigfile.dat.enc -pass file:./sym.key -pbkdf2

# 3) encrypt sym.key with RSA public key (safe to transmit)
openssl rsautl -encrypt -inkey public.pem -pubin -in sym.key -out sym.key.enc

# Receiver:
# a) decrypt sym.key.enc with private key -> sym.key
openssl rsautl -decrypt -inkey private.pem -in sym.key.enc -out sym.key
# b) decrypt bigfile using sym.key
openssl enc -d -aes-256-cbc -in bigfile.dat.enc -out bigfile.dat -pass file:./sym.key -pbkdf2

4) Hashing (MD5, SHA256) — compute & verify

Compute:

# MD5 (not recommended for security)
openssl dgst -md5 file.txt
# SHA-256 (recommended)
openssl dgst -sha256 file.txt


Or using coreutils:

md5sum file.txt
sha256sum file.txt


Verify by comparing digests. For signed digests see next section.

5) Digital signatures — sign & verify (RSA + SHA256)
Create signature with private key:
# produces signature.sig
openssl dgst -sha256 -sign private.pem -out signature.sig document.txt

Verify signature with public key:
openssl dgst -sha256 -verify public.pem -signature signature.sig document.txt


If verification succeeds, OpenSSL prints Verified OK; otherwise Verification Failure.

6) Create a self-signed certificate (useful for local testing)
Generate a new private key and self-signed cert (valid 365 days):
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout server.key -out server.crt \
  -subj "/C=IN/ST=UP/L=Lucknow/O=MyOrg/OU=Dev/CN=example.com"


server.key = private key, server.crt = certificate.

CN should match the hostname (or use SANs for modern TLS).

View certificate contents:
openssl x509 -in server.crt -noout -text

7) Create a CSR (Certificate Signing Request) to get a cert from a CA
# generate key (if not already)
openssl genpkey -algorithm RSA -out mykey.pem -pkeyopt rsa_keygen_bits:2048

# create CSR (you’ll be asked subject info)
openssl req -new -key mykey.pem -out myrequest.csr -subj "/C=IN/ST=UP/L=Lucknow/O=MyOrg/CN=example.com"

# Send myrequest.csr to a CA. To inspect:
openssl req -in myrequest.csr -noout -text

8) Create a small local CA and sign server cert (testing)
1) Create CA key & self-signed cert:
openssl genpkey -algorithm RSA -out ca.key -pkeyopt rsa_keygen_bits:4096
openssl req -x509 -new -nodes -key ca.key -sha256 -days 3650 -out ca.crt -subj "/C=IN/ST=UP/L=Lucknow/O=MyTestCA/CN=MyTestCA"

2) Create server key & CSR, then sign with CA:
openssl genpkey -algorithm RSA -out server.key -pkeyopt rsa_keygen_bits:2048
openssl req -new -key server.key -out server.csr -subj "/C=IN/ST=UP/L=Lucknow/O=MyOrg/CN=test.local"

# sign CSR with CA (produces server.crt)
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out server.crt -days 825 -sha256


Now server.crt is signed by ca.crt. To make your browser/trusted system accept it, install ca.crt as a trusted root (only for local testing).

9) TLS test: start a simple OpenSSL server and connect
Start a TLS server (port 4443) using server.key & server.crt:
openssl s_server -accept 4443 -cert server.crt -key server.key -WWW

Connect with OpenSSL client:
openssl s_client -connect localhost:4443 -showcerts


You’ll see cert chain and can type GET / if using -WWW server mode.

10) Useful OpenSSL tips & security notes

Never use MD5 for security-sensitive integrity; use SHA-256+ and HMAC if needed.

Prefer AES-GCM (authenticated encryption) over AES-CBC when possible. Example: -aes-256-gcm (OpenSSL enc support depends on version).

Use -pbkdf2 when deriving keys from passphrases (enc command).

For password hashing/storage, use strong KDFs like bcrypt, scrypt, or argon2 (not raw SHA256).

Keep private keys protected (file perms 600).

Real TLS uses ephemeral keys and modern ciphers; for production obtain certificates from trusted CAs (Let’s Encrypt for automation).

✅ Quick reference — common commands summary

Symmetric encrypt: openssl enc -aes-256-cbc -salt -pbkdf2 -in file -out file.enc

Symmetric decrypt: openssl enc -d -aes-256-cbc -in file.enc -out file

Generate RSA key: openssl genpkey -algorithm RSA -out private.pem -pkeyopt rsa_keygen_bits:2048

Extract public key: openssl rsa -in private.pem -pubout -out public.pem

RSA encrypt/decrypt (small data): openssl rsautl -encrypt -inkey public.pem -pubin ... / rsautl -decrypt -inkey private.pem ...

Hash: openssl dgst -sha256 file

Sign: openssl dgst -sha256 -sign priv.pem -out sig file

Verify: openssl dgst -sha256 -verify pub.pem -signature sig file

Self-signed cert: openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout key -out cert

View cert: openssl x509 -in cert -noout -text
Employees or contractors misusing access to harm the organization.

Example: A disgruntled staff member leaking company data.
