# 🛡️ Code Academy Cybersecurity – Final Project

Korporativ şəbəkə mühitinin **sıfırdan qurulması, təhlükəsizliyinin təmin edilməsi, monitorinqi və hücum/müdafiə testləri**. Layihə Windows və Linux sistem administrasiyasından başlayaraq NGFW, SIEM/XDR, WAF, PAM və Red Team / Blue Team ssenarilərinə qədər tam təhlükəsizlik infrastrukturunu əhatə edir.

---

## 📑 Mündəricat

1. [Şəbəkə arxitekturası və IP planı](#-şəbəkə-arxitekturası-və-ip-planı)
2. [Windows System Administration](#1-windows-system-administration)
3. [Linux System Administration](#2-linux-system-administration)
4. [Palo Alto NGFW](#3-palo-alto-ngfw)
5. [Blue Team – SIEM & XDR (Splunk, Wazuh)](#4-blue-team--siem--xdr)
6. [WAF (SafeLine)](#5-waf-safeline)
7. [PAM (Apache Guacamole)](#6-pam-apache-guacamole)
8. [Admin Workstation](#7-admin-workstation)
9. [JuiceShop və Red Team testləri](#8-juiceshop-və-red-team)
10. [Ən çox rast gəlinən problemlər və həllər](#9-ən-çox-rast-gəlinən-problemlər-və-həllər)
11. [İstifadə olunan texnologiyalar və mənbələr](#-texnologiyalar-və-mənbələr)

---

## 🌐 Şəbəkə arxitekturası və IP planı

Şəbəkə **Palo Alto NGFW** vasitəsilə zonalara bölünüb. Bütün zonalararası trafik firewall üzərindən keçir.

| VMnet | Zona | Şəbəkə | Təyinatı |
|---|---|---|---|
| VMnet8 | **Outside** (WAN) | `192.168.148.0/24` | İnternet çıxışı |
| VMnet11 | **DMZ** | `192.168.10.0/24` | İnternetə açıq serverlər |
| VMnet12 | **Internal** | `192.168.20.0/24` | Daxili istifadəçilər və AD |
| VMnet13 | **MGMT** | `192.168.30.0/24` | Monitorinq və idarəetmə |
| VMnet14 | Firewall idarəetməsi | `192.168.40.0/24` | Palo Alto management |

**Firewall interfeysləri:** `ethernet1/1` → Internal · `ethernet1/2` → DMZ · `ethernet1/3` → MGMT · `ethernet1/4` → Outside

### IP ünvanları

| Zona | Maşın | IP |
|---|---|---|
| **DMZ** | IIS Server | `192.168.10.11` |
| | RHEL Apache (Docker) | `192.168.10.21` |
| | JuiceShop | `192.168.10.30` |
| | WAF (SafeLine) | `192.168.10.40` |
| **Internal** | ADDC | `192.168.20.10` |
| | Replicate ADDC | `192.168.20.11` |
| | RHEL Server | `192.168.20.20` |
| | RHEL Client | `192.168.20.110` |
| | Windows Client-lər (DHCP) | `192.168.20.120 – 192.168.20.240` |
| | Default Gateway | `192.168.20.254` |
| **MGMT** | Splunk Server | `192.168.30.10` |
| | Wazuh Server | `192.168.30.20` |
| | PAM | `192.168.30.45` |
| | Admin Workstation | `192.168.30.60` |

**Domain:** `cffcs.local`

---

## 1. Windows System Administration

### 1.1 Active Directory Domain Services
- **Server Manager → Add Roles and Features** ilə **AD DS** rolu quraşdırılır.
- **“Add a new forest”** seçilir, domain adı (`cffcs.local`) təyin edilir.
- **DSRM parolu** və **NetBIOS adı** təyin edilir, quraşdırma tamamlanır.

### 1.2 OU strukturu və istifadəçilərin skriptlə əlavə edilməsi
- HR-ın verdiyi **100 nəfərlik `.xlsx`** siyahısı `.csv`-yə çevrilir.
- Departamentlərə uyğun **OU**-lar yaradılır.
- **PowerShell skripti** CSV-ni oxuyaraq hər istifadəçini müvafiq OU-da avtomatik yaradır (sürət, minimal insan xətası).

### 1.3 DHCP
| Parametr | Dəyər |
|---|---|
| Scope | `192.168.20.120 – 192.168.20.240` |
| Subnet mask | `255.255.255.0` |
| Gateway | `192.168.20.254` |
| Lease Duration | 2 saat |

### 1.4 Client-in domain-ə qoşulması
`Win + R → sysdm.cpl → Change` ilə maşın Workgroup-dan çıxarılıb `cffcs.local`-a əlavə edilir; yenidən başladıqdan sonra domain istifadəçisi ilə giriş yoxlanılır.

### 1.5 Administrator hesabının təhlükəsizliyi
Yeni **Domain Admin** hesabı yaradılır, işlədiyi təsdiqləndikdən sonra standart **Administrator** hesabı **deaktiv edilir**.

### 1.6 Group Policy (GPO) siyasətləri

| Departament | Siyasət | GPO yolu |
|---|---|---|
| **IT** | USB yalnız **Read-Only** | `Computer Config > Admin Templates > System > Removable Storage Access > Removable Disks: Deny write access` |
| **Finance** | **120 saniyə** sonra avtomatik ekran kilidi | `User Config > Admin Templates > Control Panel > Personalization > Password protect the screen saver` + timeout `120` |
| **HR** | **CMD** və **PowerShell** bloklanır | `User Config > Admin Templates > System > Prevent access to the command prompt` / `Don't run specified Windows applications` |
| **Security (Mühafizə)** | Control Panel, Settings və şəbəkə adapteri bloklanır (Kiosk) | `User Config > Admin Templates > Control Panel > Prohibit access to Control Panel and PC settings` |
| **Bütün istifadəçilər** | Təsdiqlənməmiş `.exe` proqramlar bloklanır | `User Config > Admin Templates > System > Don't run specified Windows applications` (AppLocker / SRP) |
| **Customer Support** | RDP-də **Clipboard** bloklanır | `Computer Config > ... > Remote Desktop Session Host > Device and Resource Redirection > Do not allow Clipboard redirection` |
| **Engineering** | **Admin Approval Mode** – təkrar şifrə tələbi | `Computer Config > Windows Settings > Security Settings > Local Policies > Security Options > UAC: Behavior of the elevation prompt...` |
| **Rəhbər işçilər** | **Bluetooth Dynamic Lock** | `Computer Config > Admin Templates > Windows Components > Windows Hello for Business > Configure electronic distance factor` |
| **Əməliyyat qrupu** | Saat və sistem parametrləri qadağandır | `User Config > Admin Templates > Control Panel > Prohibit access to Control Panel and PC settings` |
| **Bütün Windows maşınlar** | Mərkəzləşdirilmiş **Proxy** (`Corporate_Proxy_Policy`) | Squid proxy `:3128`, lokal ünvanlar bypass |

```cmd
gpupdate /force     :: siyasətlərin dərhal tətbiqi
gpresult /r         :: tətbiq olunmuş siyasətlərin yoxlanılması
```

### 1.7 IIS və CFF_Portal
- **Web Server (IIS)** rolu quraşdırılır, servis hesabı (`iis_service`) yaradılır, server `cffcs.local`-a qoşulur və **Windows Authentication** aktivləşdirilir.
- Sayt: **CFF_Portal** · hostname `portal.cffcs.local` · port **8888**
- **DNS A Record** (`portal`) yaradılır, **Windows Firewall**-da **TCP 8888** açılır.
- Portalda 100 işçi üzrə axtarış (ad, soyad, vəzifə, daxili nömrə). Windows Client və domain-ə qoşulmuş **RHEL**-dən əlçatandır.

**Rol əsaslı giriş (`admin_data`):**
1. Həssas data üçün `admin_data` qovluğu yaradılır və IIS-də `admin` **alias**-ı verilir.
2. **Anonymous Authentication söndürülür.**
3. **URL Authorization** modulu quraşdırılır.
4. `admin_data` yalnız **HR qrupuna** açılır; digər qruplar üçün də eyni prinsiplə öz bölmələrinə giriş qaydaları qurulur (least privilege).

### 1.8 ADDC Replication
İkinci Domain Controller (`192.168.20.11`) **“Add a domain controller to an existing domain”** ilə əlavə edilir, istifadəçi/qrup/siyasət məlumatlarının replication ilə sinxronlaşması yoxlanılır. Replica maşında da Splunk Forwarder və Wazuh Agent quraşdırılır.

### 1.9 Backup
Windows Server üçün backup server konfiqurasiya edilir.

---

## 2. Linux System Administration

**RHEL Server & Linux Client**

### 2.1 NFS və AutoFS
- **Server:** `dnf install nfs-utils -y`, `/etc/exports` (`rw`, `no_root_squash`), `exportfs -rav`, `showmount -e`, firewall-da `rpc-bind, mountd, nfs` servisləri.
- **Client:** `autofs` quraşdırılır; `/etc/auto.master` → `/shared /etc/auto.shared`. AutoFS **on-demand** işləyir (`cd /shared/share` zamanı mount olur).

### 2.2 SSH təhlükəsizliyi (`/etc/ssh/sshd_config`)
| Parametr | Dəyər | Məqsəd |
|---|---|---|
| `AllowUsers` | `vugara` | Yalnız bir istifadəçi |
| `Port` | `2020` | Brute-force-un azaldılması |
| `MaxAuthTries` | `3` | Parol cəhdi limiti |
| `ClientAliveInterval` | `300` | Aktivlik yoxlaması |
| `ClientAliveCountMax` | `2` | Boş bağlantıların kəsilməsi |

Firewall (`--add-port=2020/tcp`) və SELinux (`semanage port -a -t ssh_port_t -p tcp 2020`) tənzimlənir.

### 2.3 Apache – Domain-based Virtual Host
- Server `realmd, sssd, oddjob, adcli` ilə **domain-ə qoşulur** (ADUC → Computers-də görünür).
- `/var/www/site1..3` + `/etc/httpd/conf.d/site{1,2,3}.conf` (`<VirtualHost *:80>`, `AllowOverride None`).
- `chown apache:apache`, **SELinux** konteksti `httpd_sys_content_t` (`semanage fcontext` + `restorecon`), firewall-da `http`.
- ADDC-də `site1/2/3.cffcs.local` **A Record**-ları yaradılır.

### 2.4 Apache – Podman konteyneri (rootless)
- `container-tools`, **rootless Podman** (`vugara`), `loginctl enable-linger`.
```bash
podman run -d --name apache-container --hostname apache -p 8080:80 \
  -v /home/vugara/podman_site:/usr/local/apache2/htdocs/:Z httpd:latest
```
- Firewall-da `8080` açılır; `podman generate systemd` ilə **systemd servisi** yaradılır, reboot-dan sonra avtomatik başlayır.

### 2.5 Local Repository
- ISO `/Layihe/Repo`-ya mount edilir (`/etc/fstab` ilə qalıcı), `cff.repo` (`file:///Layihe/Repo/BaseOS`, `AppStream`).
- Repo **NFS (ro)** ilə paylaşılır; client **AutoFS** (`/mnt/repo`) ilə qoşulur və internetsiz paket yükləyir.

### 2.6 Domain inteqrasiyası
RHEL Server və Client `cffcs.local`-a qoşulur, ADUC-də **Computer Object** kimi təsdiqlənir. Server backup konfiqurasiya edilir.

### 2.7 Proxy (Squid) və Reverse Proxy
**Squid** (`dnf install squid`, port `3128`):
- ⏰ **Zaman əsaslı giriş:** iş saatlarında (09:00–18:00) əyləncə saytları bloklanır, fasilədə açılır.
- 📦 **Fayl limitləri:** `.mp4, .avi, .iso, .zip` bloklanır; **2 GB**-dan böyük yükləmələr qadağandır.

**Apache Reverse Proxy:** `proxy_module`/`proxy_http_module`, `/etc/httpd/conf.d/local_proxy.conf`, `setsebool -P httpd_can_network_connect 1`, `apachectl configtest`.

---

## 3. Palo Alto NGFW

### 3.1 Əsas konfiqurasiya
- **Zonalar (Layer 3):** `Internal`, `DMZ`, `MGMT`, `Outside`; Virtual Router: `default`.
- **Statik marşrut:** `0.0.0.0/0` → `192.168.148.2` (`ethernet1/4`).
- **SNAT:** Internal/MGMT/DMZ → Outside, **Dynamic IP and Port**, Interface Address (`ethernet1/4`).
- DNS: `1.1.1.1`, `8.8.8.8` · NTP: `az.pool.ntp.org` · Saat qurşağı: `Asia/Baku`.
- **Service Route:** DNS, NTP, EDL → `ethernet1/4`.
- Management IP statik; `palo.cff.local` hosts faylı ilə; yeni **superuser admin** yaradılır.
- Obyektlər, rəngli **Tag**-lar; DHCP Reservation (problemli VM-lər üçün).

### 3.2 Security Policy (Zero Trust / Default Deny)

| Qayda | Source → Destination | Təyinat |
|---|---|---|
| `internal_to_internet` | Internal → Outside | İstifadəçilərin internet çıxışı (+ DLP profili) |
| `internal_dmz` | Internal → DMZ (`.11`, `.21`) | Yalnız SSL / web-browsing |
| `inside_wazuh` | DMZ, Internal → MGMT | Portlar `1514, 1515, 8089, 9997` |
| `dmz_to_internal` | DMZ → Internal, MGMT | **Drop** (DMZ kompromis olsa içəri keçid yoxdur) |
| `MGMT_ALL` | MGMT → DMZ, Internal, Outside | SSH, DNS, ICMP, Splunk, Wazuh-agent |
| `dmz_outside` | DMZ → Outside | apt-get, DNS, SSL, web-browsing |
| `outside_to_dmz` | Outside → DMZ | HTTP/HTTPS |
| `mail` | MGMT (`.30.10`, `.30.20`) → Outside | SMTPS `465, 587` |
| `Any_Block` | any → any | **Drop** (Cleanup / Default Deny) |

### 3.3 DLP, URL Filtering və SSL Decryption
- **DLP (Data Filtering):** `Card` (credit-card-number) və məxfi açar söz regex pattern-ləri; `alert/block`; `internal_to_internet` qaydasına bağlanır.
- **URL Filtering:** PAN-DB olmadığı üçün fərdi `Block_sayt` kateqoriyası (18+, mərc, kazino) və standart kateqoriyalar bloklanır.
- **SSL Forward Proxy:** `Forward Trust` / `Forward Untrust` sertifikatları, **Decryption Profile** (SHA1 deaktiv), **Decryption Policy** (Internal → Outside, HTTPS).
- **QUIC bloklanır** (decryption düzgün işləsin deyə).
- `Forward Trust` sertifikatı ADDC-də **Trusted Root CA** anbarına əlavə edilir.

### 3.4 Hardening
- **Zone Protection:** SYN/UDP/ICMP flood, TCP Port Scan, Host Sweep, UDP Port Scan, IP Protocol Scan.
- **Security profillər** (Antivirus, Vulnerability Protection, Anti-Spyware) `outside_to_dmz`, `dmz_outside`, `DNAT_for_JuiceShop` qaydalarında aktivdir.
- **DNAT:** `192.168.148.254:3000` → `192.168.10.30` (JuiceShop), sonradan WAF-a yönləndirilir.

---

## 4. Blue Team – SIEM & XDR

### 4.1 Splunk (SIEM) – `192.168.30.10`
- **Splunk Enterprise** (Ubuntu `.deb`), `enable boot-start`, web: port `8000`, receiving port **9997**.
- **Universal Forwarder** bütün maşınlarda: Windows (ADDC, Client, IIS, Replica, Admin WS) və Linux (Server, Client, Apache, WAF, PAM, JuiceShop).

| Parametr | Dəyər |
|---|---|
| Deployment | On-premises Splunk Enterprise |
| Xidmət hesabı (Windows) | Local System |
| İmtiyazlar | `SeBackupPrivilege`, `SeSecurityPrivilege`, `SeImpersonatePrivilege` |
| Deployment Server | `192.168.30.10:8089` |
| Receiving Indexer | `192.168.30.10:9997` |

```bash
./splunk add forward-server 192.168.30.10:9997
./splunk add monitor /var/log
./splunk set deploy-poll 192.168.30.10:8089
```
```spl
host="ADDC"    host="Client"    host="IIS"
```
- **Dashboard** (CFF): auto-refresh 5 saniyə, *Shared in App*, Home Page-ə əlavə.
- **Splunk Mobile:** QR ilə autentifikasiya, mobil alert və dashboard.
- **Mail inteqrasiyası:** `smtp.gmail.com:465` (SSL), 2FA + **App Password**, alert → *Trigger Actions → Email*.
- **Telegram inteqrasiyası:** @BotFather bot, Chat ID (`getUpdates`), **Telegram Chat Alert Action** (Splunkbase) → *Trigger Actions → Telegram*.

### 4.2 Wazuh (XDR) – `192.168.30.20`
- Quraşdırma skripti ilə **Indexer + Manager + Dashboard**; hamısı `active (running)`.
- **Agent qrupları:** `WindowsMachine(s)`, `LinuxMachines`.
- **Agentlər:** `Windows_ADDC`, `Windows_Client`, `Windows_IIS`, `Linux_Server`, `Linux_Client`, `Apache_Server`, WAF, PAM, JuiceShop, Admin WS.
- **SIEM Dashboard:** `wazuh-alerts-*` Data Table (Rule ID, Timestamp, `subjectUserName`, `workstationName`, `ipAddress`, `failureReason`).
- **FIM + VirusTotal:** `agent.conf`-da `<directories check_all="yes" realtime="yes">` (Downloads), VirusTotal API inteqrasiyası (hash yoxlaması).
- **Mail:** Postfix (Gmail relay, SASL, `chmod 0600`) → `ossec.conf` `<email_notification>`.
- **Telegram:** `/var/ossec/integrations/custom-telegram.py` (`chmod 750`, `chown root:wazuh`) + `ossec.conf` integration bloku.
- Alert səviyyəsi spam olmasın deyə `mail_level`/`level` artırılır (5 → 10).

### 4.3 Wazuh Hardening və Custom Rule-lar
Offensive report və SIEM loglarına əsasən yazılmış qaydalar:

| Hadisə | Aşkarlama |
|---|---|
| 💉 **SQL Injection** | Apache/WAF access log (`<localfile>`) üzərindən custom rule |
| 🔨 **Brute Force** | Uğursuz giriş cəhdləri + avtomatik cavab |
| 🧹 **Terminal tarixçəsinin silinməsi** | Linux agent rule |
| 🔑 **`/etc/shadow` dəyişikliyi** | FIM ilə dərhal alert |
| 👤 **Administrators qrupuna yeni istifadəçi** | Windows **Sysmon** custom rule |
| ⚡ **Şübhəli PowerShell əmrləri** | Windows **Sysmon** custom rule |
| 🔥 **Firewall Drop** hadisələri | Manager-də log mənbəyi + Rule ID |
| 🛰️ **Port skan / kəşfiyyat** | **Suricata** → Wazuh Dashboard |
| 🕷️ **XSS / SQLi (WAF logları)** | WAF access log + yeni rule |

---

## 5. WAF (SafeLine)

**SafeLine WAF** – `192.168.10.40` (panel: `:9443`) JuiceShop-un qarşısına reverse proxy kimi qoyulur.

- **Application:** `JuiceShop`, port `80`, upstream `http://192.168.10.30:3000`.
- **HTTP Flood:** Basic Attack Limit, Access Limit, Error Limit.
- **Bot Protect:** Anti-Bot Challenge, HTML Dynamic Encryption.
- **Attack qorunması (Strict Mode):** SQL Injection, XSS, File Upload, Command Injection, Java Code Injection, Java Unserialize.
- **Access Log və Error Log** aktivdir.
- **Palo Alto inteqrasiyası:** DNAT qaydası WAF IP-sinə yönləndirilir; JuiceShop-a birbaşa giriş bloklanır, **yalnız `192.168.10.40 → 192.168.10.30`** icazəlidir (qayda sırası vacibdir – istisna bloklayıcı qaydadan **yuxarıda** olmalıdır).
- **Monitorinq:** WAF-da Wazuh Agent və Splunk Forwarder; SQLi/XSS üçün Wazuh rule; alertlər Mail və Telegram ilə.

---

## 6. PAM (Apache Guacamole)

**PAM** – `pam.cffcs.local` (`192.168.30.45`), Docker Compose ilə qurulmuş **Apache Guacamole** (HAProxy arxasında).

- ADDC-də `pam.cffcs.local` **A Record**-u.
- İki qrup: **`Linux_Machines`** (SSH, port 22) və **`Win_Machines`** (RDP, port 3389).
- Bütün Linux və Windows maşınlar PAM-ə əlavə edilir, brauzer üzərindən SSH/RDP sessiyaları açılır.
- PAM serverində **Splunk Forwarder** və **Wazuh Agent** quraşdırılıb.

---

## 7. Admin Workstation

- Statik IP: `192.168.30.60` (MGMT zonası).
- **Palo Alto qaydaları:** `192.168.30.60`-dan `any`-ə giriş icazəli; digər bütün mənbələrdən bu IP-yə giriş **drop** edilir.
- Wazuh Agent (PowerShell ilə) və Splunk Forwarder (`8089`, `9997`) quraşdırılıb.

---

## 8. JuiceShop və Red Team

**System Admin:** JuiceShop `DMZ` zonasında Docker ilə, port `3000`-də qurulur.
**Defensive Team:** Splunk Forwarder və Wazuh Agent qurulur, loglar dashboard-a gəlir.

### 8.1 Kəşfiyyat
- `netdiscover -r 192.168.10.0/24` → `192.168.10.1` (Palo Alto gateway), `192.168.10.30` (JuiceShop)
- `nmap` → `3000/tcp` açıq, **Node.js (Express)**

### 8.2 Aşkarlanan zəifliklər

| # | Zəiflik | Təsvir / sübut |
|---|---|---|
| 1 | **Gizli Score Board** | `/#/score-board` URL-i avtorizasiyasız açılır |
| 2 | **SQL Injection (Admin login)** | Email: `' or 1=1--` ilə parolsuz admin girişi |
| 3 | **DOM-based XSS** | Axtarışa `<iframe src="javascript:alert(...)">` payload-u icra olunur (SoundCloud iframe bonus payload) |
| 4 | **Broken Access Control / IDOR** | `/#/administration` hər kəsə açıq; API-də səlahiyyət yoxlanmır (`DELETE /api/Feedbacks/1`) |
| 5 | **Sensitive Data Exposure** | `/ftp/acquisitions.md` — açıq qovluqda məxfi sənəd |
| 6 | **Security Misconfiguration** | `/metrics` endpoint-i açıq (Node.js versiyası, API sorğu statistikası) |
| 7 | **Missing Encoding** | Photo Wall-da `#` simvolu `%23` kimi kodlanmadığı üçün şəkillər yüklənmir |

### 8.3 Müdafiə nəticələri

| Mərhələ | Vəziyyət |
|---|---|
| **İlkin** | SQLi, XSS, IDOR və məlumat sızması mümkün idi |
| **Palo Alto Hardening** | Internal → DMZ ICMP/HTTP bloklanır; `netdiscover` JuiceShop-u görmür; Zone Protection port skanı tutur |
| **+ Wazuh** | Hücum cəhdləri alert kimi görünür (Mail/Telegram) |
| **+ SafeLine WAF** | SQLi (`' OR 1=1 --`) və XSS (`<script>alert(5)</script>`) → **Access Forbidden** (hücum ID-si ilə) |

**Yekun:** Palo Alto + Wazuh + SafeLine WAF üçlüsü hücumçunun həm şəbəkə səviyyəsində görünməsinin, həm də tətbiq səviyyəsində zərərli sorğuların qarşısını aldı – tətbiqin öz zəiflikləri olsa belə.

---

## 9. Ən çox rast gəlinən problemlər və həllər

| Problem | Həll |
|---|---|
| **Windows:** Palo Alto IP konfiqurasiyasından sonra DNS/internet yoxdur | ADDC DHCP-də DNS olaraq `1.1.1.1` əlavə et; ADDC və IIS-in öz DNS-inə də `1.1.1.1` yaz |
| **Linux:** DNS və xarici şəbəkə görünmür | Primary DNS = `192.168.20.10` (ADDC), Secondary = `1.1.1.1`; bütün maşınlar eyni LAN adapterində olmalıdır |
| **Palo Alto:** VMware-də adapterlərin yeri dəyişir, portlar işləmir | Palo Alto interfeysindəki **MAC ünvanını** VM adapterinin MAC-ı ilə eyniləşdir |
| VM internetə çıxa bilmir / IP dəyişir | `Network > DHCP > DHCP Server > Reserved Addresses` (MAC + statik IP) |

---

## 🛠️ Texnologiyalar və mənbələr

`Windows Server` · `Active Directory` · `DNS` · `DHCP` · `Group Policy` · `IIS` · `PowerShell` · `RHEL` · `NFS/AutoFS` · `Apache` · `Podman` · `Squid` · `SELinux` · `Palo Alto NGFW` · `Splunk` · `Wazuh` · `Suricata` · `Sysmon` · `VirusTotal` · `SafeLine WAF` · `Apache Guacamole` · `Docker` · `OWASP Juice Shop` · `Kali Linux`

**Mənbələr:**
- Wazuh: https://documentation.wazuh.com/
- WAF (SafeLine): https://docs.waf.chaitin.com/en/GetStarted/Deploy
- PAM (Guacamole): https://theko2fi.medium.com/apache-guacamole-manual-installation-with-docker-compose-222cef1894e3

---

> ⚠️ **Qeyd:** Bu repoda parollar, API açarları (VirusTotal), Telegram bot token-ləri və Gmail App Password-ları **paylaşılmamalıdır**. Onları `.env` faylında saxlayın və `.gitignore`-a əlavə edin.

