# 04 - Enumeration

## الفكرة
المرحلة اللي بعد الـ scanning: بطلع معلومات أعمق عن النظام أو الشبكة. في الـ scanning عرفت "في منفذ 445 مفتوح"، في الـ enumeration بعرف "مين المستخدمين على الدومين وإيه الشيرز".

## الأنواع والأوامر

### 1. Network enumeration — مين موجود على الشبكة
- **Nmap ping sweep:** أشوف الأجهزة الحية قبل أي حاجة.
  - أدور على إيه: قايمة IPs شغالة، وده اللي هبني عليه كل فحص بعده.
  ```shell
  nmap -sn 192.168.1.0/24
  ```
- **Netdiscover:** لما مش عارف الـ IP range بالظبط.
  ```shell
  netdiscover -r 192.168.1.0/24
  ```
- **arp-scan:** أجهزة الشبكة المحلية عن طريق ARP. سريع جدًا في نفس الـ subnet.
  ```shell
  arp-scan -l
  ```

### 2. User enumeration — مين المستخدمين
- **rpcclient:** جلسة على جهاز عن طريق SMB من غير يوزر (null session) لو مسموح.
  - أدور على إيه: أسماء المستخدمين في الدومين، وبعدها أعمل عليهم brute force أو أستخدمهم في الهجوم.
  ```shell
  rpcclient -U "" 192.168.1.10
  enumdomusers
  ```
- **enum4linux:** تقرير شامل عن ويندوز: مستخدمين، جروبات، سياسات، شيرز.
  ```shell
  enum4linux -a 192.168.1.10
  ```
- **Nmap smb-enum-users:** نفس الفكرة من غير أداة زيادة، سكريبت جاهز.
  ```shell
  nmap --script smb-enum-users -p 445 192.168.1.10
  ```
- **Hydra:** لما يكون معايا users.txt و passwords.txt.
  - أدور على إيه: أي combi نجحت، وبعدها أدخل بيها.
  ```shell
  hydra -L users.txt -P passwords.txt 192.168.1.10 smb
  ```

### 3. Service enumeration — الخدمة نفسها
- **Nmap scripts:** لكل خدمة سكريبتات جاهزة. مثال FTP:
  - أدور على إيه: هل الـ anonymous login مسموح، وإصدار الخدمة.
  ```shell
  nmap --script ftp-anon,ftp-bounce,ftp-syst -p 21 192.168.1.10
  ```
- **Nikto:** سيرفرات الويب، صفحات وإعدادات غلط.
  ```shell
  nikto -h http://192.168.1.10
  ```
- **Metasploit auxiliary:** فحص منظم بداخل MSF، مثال شيرز الـ SMB.
  - أدور على إيه: أسماء الشيرز وإيه المسموح بالوصول ليه.
  ```
  use auxiliary/scanner/smb/smb_enumshares
  set RHOSTS 192.168.1.10
  run
  ```

### 4. Protocol enumeration
- **snmpwalk:** لو SNMP شغال بـ community string ضعيف (public).
  - أدور على إيه: مستخدمين، أجهزة، إعدادات راوتر، وأي strings مفيدة.
  ```shell
  snmpwalk -v 2c -c public 192.168.1.10
  ```
- **nbtscan:** أجهزة NetBIOS في الشبكة وأسماءها.
  ```shell
  nbtscan 192.168.1.0/24
  ```
- **ldapsearch:** Active Directory، مستخدمين وجروبات عن طريق LDAP.
  ```shell
  ldapsearch -x -h 192.168.1.10 -b "dc=example,dc=com"
  ```

## اللي هعمله بيه
كل لاب فيه SMB أو SNMP هبدأ بالـ enum قبل أي exploitation. الأوامر اللي هستخدمها أكتر من مرتين هسجلها في صفحة "أعلى 20 أمر" عندي في نوشن.
