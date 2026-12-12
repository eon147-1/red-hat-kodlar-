# Zimbra 10.1 – RHEL 9 – Gerçek Domain (Cloudflare) Kurulumu

Bu doküman, lokal deneme kurulumunun (`deneme.local`) **gerçek bir domainle** nasıl yapılacağını anlatır.
Örnek domain: `example.com` → kendi domaininle değiştir. Mail sunucusu adı: `mail.example.com`.

> ⚠️ **Durum notu:** Lokal deneme kurulumundaki adımlar (install.sh, menü, native lookup düzeltmesi) sohbette **denendi ve çalıştı**.
> Bu dokümandaki **Cloudflare DNS, TLS sertifikası, port yönlendirme, DKIM/SPF/DMARC** adımları sohbette **denenmedi**; standart uygulama olarak yazıldı. Komutları ilk seferde test ortamında doğrula, gerekirse Zimbra/Let's Encrypt güncel dokümanına bak.

---

## 0. Başlamadan önce bilmen gerekenler

| Konu | Açıklama |
|---|---|
| **Lisans** | Deneme (evaluation) lisansı EULA'ya göre **sadece üretim dışı ortam** içindir. Gerçek kullanımda ücretli NETWORK lisansı ya da açık kaynak sürüm gerekir. |
| **Sabit public IP** | Mail sunucusunun dışarıdan erişilebilir, değişmeyen bir IP'si olmalı. |
| **Port 25** | Birçok ev interneti ve bulut sağlayıcı **giden/gelen 25'i engeller**. Kurmadan önce sağlayıcıdan kontrol et, yoksa mail alıp gönderemezsin. |
| **Reverse DNS (PTR)** | IP'nin PTR kaydı `mail.example.com` olmalı. Bunu Cloudflare'de değil, **IP'yi veren sağlayıcıda** ayarlarsın. Olmazsa Gmail/Outlook maillerini spam'e atar ya da reddeder. |
| **IP itibarı** | Yeni/ev IP'leri sık kara listede olur. mxtoolbox.com/blacklists ile kontrol et. |
| **RAM/Disk** | Lokal deneme ile aynı: 8 GB RAM, 30+ GB disk. |

---

## 1. Cloudflare DNS kayıtları

Cloudflare panel → domain → **DNS → Records**.

### 1.1 Zorunlu kayıtlar

| Tip | Name | Değer | Proxy |
|---|---|---|---|
| A | `mail` | `<SUNUCU_PUBLIC_IP>` | **DNS only (gri bulut)** |
| MX | `@` | `mail.example.com` (priority 10) | (MX proxylenemez) |
| TXT | `@` | `v=spf1 mx ip4:<SUNUCU_PUBLIC_IP> -all` | — |
| TXT | `_dmarc` | `v=DMARC1; p=none; rua=mailto:admin@example.com` | — |

> 🔴 **En kritik nokta:** `mail` A kaydında Cloudflare proxy'si (turuncu bulut) **KAPALI** olmalı. Cloudflare proxy sadece HTTP/HTTPS taşır; SMTP, IMAP, POP3 geçmez. Turuncu olursa mail çalışmaz, ayrıca gerçek IP'n de gizlenmez.

SPF'de önce `~all` (softfail), her şey çalışınca `-all` yapabilirsin. DMARC'ı önce `p=none` ile başlat, raporları gördükten sonra `quarantine` / `reject`'e geç.

### 1.2 DKIM (Zimbra kurulduktan sonra eklenecek)

Bölüm 8'de anlatılıyor. Şimdilik bırak.

### 1.3 Doğrula

Sunucudan veya kendi bilgisayarından:

```bash
dig +short A mail.example.com
dig +short MX example.com
dig +short TXT example.com
```

DNS yayılması birkaç dakika sürebilir. **Kurulumdan önce `mail.example.com` A kaydı ve MX doğru dönmeli**, aksi halde installer'daki DNS uyarıları çıkar.

---

## 2. Ağ ve firewall

### 2.1 Modem/router arkasındaysan (NAT)
Public IP'den sunucunun iç IP'sine port yönlendirmesi (port forwarding) yap:

| Port | Servis | Dışarı açılacak mı |
|---|---|---|
| 25 | SMTP (mail alma) | Evet |
| 80 | HTTP (sertifika doğrulaması / yönlendirme) | Evet |
| 443 | Webmail (HTTPS) | Evet |
| 465 / 587 | SMTP gönderim (submission) | Evet |
| 993 | IMAPS | Evet (mail istemcisi kullanacaksan) |
| 995 | POP3S | İsteğe bağlı |
| 143 / 110 | Şifresiz IMAP/POP3 | Hayır, açma |
| **7071** | **Admin paneli** | **Hayır, internete açma** (VPN ya da sadece iç ağdan eriş) |

### 2.2 Firewall (lokal denemede kapatmıştık, burada AÇIK tut)

```bash
systemctl enable --now firewalld
firewall-cmd --permanent --add-port={25,80,443,465,587,993,995}/tcp
firewall-cmd --reload
```

Admin paneli için sadece iç ağ:
```bash
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.0/24" port port="7071" protocol="tcp" accept'
firewall-cmd --reload
```

> Zimbra, firewalld açıkken de çalışır; sadece ilgili portlar açık olmalı. SELinux ise Zimbra için **kapalı** kalmalı (aşağıda).

---

## 3. Sistemi hazırla (lokal kurulumla aynı)

```bash
dnf update -y
dnf install -y tar wget unzip perl-core nmap-ncat libaio sysstat gmp bind-utils net-tools

setenforce 0
sed -i 's/^SELINUX=.*/SELINUX=disabled/' /etc/selinux/config
systemctl disable --now postfix 2>/dev/null
```

### Hostname ve hosts

```bash
hostnamectl set-hostname mail.example.com
```

`/etc/hosts` dosyasına **iç IP** ile kayıt ekle (NAT arkasındaysan şart):
```bash
echo "192.168.1.5  mail.example.com  mail" >> /etc/hosts
hostname -f        # mail.example.com
```

Sunucu doğrudan public IP'deyse buraya public IP'yi yaz.

> Lokal denemede yaşadığımız "Host not found" bounce sorunu için **bölüm 7'deki `native` ayarı** gerçek domainde de uygulanmalı (hosts kaydı kullanıyorsan).

---

## 4. Zimbra paketini aç ve kur

```bash
cd /root
tar xzvf zcs-NETWORK-10.1.0_GA_4688.RHEL9_64.20240911074203.tgz   # SUNUCUDA aç, Windows'ta değil
cd zcs-NETWORK-10.1.0_GA_4688.RHEL9_64.20240911074203
./install.sh
```

Windows'ta açıp kopyalarsan izinler gider (`get_plat_tag.sh: Permission denied`).

| Soru | Cevap |
|---|---|
| License agreement | `yes` |
| Use Zimbra's package repository | `y` |
| ldap, logger, mta, snmp, license-daemon, store, apache, spell, convertd, memcached, proxy | `y` |
| dnscache | `n` (system resolver kullanılsın) |
| archiving, onlyoffice | `n` (ihtiyacın yoksa) |
| `The system will be modified. Continue?` | `y` |

---

## 5. Konfigürasyon menüsü

DNS kayıtları doğruysa lokaldeki "DNS ERROR" uyarıları **çıkmamalı**. Çıkarsa:
- `Change hostname` uyarısı → A kaydı yanlış/yayılmamış demektir, düzelt (cevap `no`).
- `Change domain name` (MX uyarısı) → MX kaydı yanlış/yayılmamış, düzelt.

Domain adı olarak `example.com` (başında `mail.` yok) kullan.

Ana menü → `7` (zimbra-store):
- `4) Admin Password` → **güçlü** bir şifre belirle (gerçek sunucu!)
- `25) License Activation` → `1) Activate license with installation` → lisans anahtarı

Ana menü → `5` (dnscache) kurduysan `Disabled`.

Sonra `a` → `Save config` Enter → `continue?` → `yes`.

Kontrol:
```bash
su - zimbra -c "zmcontrol status"     # hepsi Running
```

---

## 6. TLS sertifikası (Let's Encrypt)

Zimbra'nın kendi imzalı sertifikası tarayıcıda ve mail sunucularında uyarı verir. Gerçek sertifika al.

### 6.1 Certbot kur

```bash
dnf install -y epel-release
dnf install -y certbot
```

### 6.2 Seçenek A: HTTP doğrulaması (port 80 gerekir)

Zimbra proxy 80'i kullandığı için geçici durdur:
```bash
su - zimbra -c "zmproxyctl stop"
certbot certonly --standalone -d mail.example.com
su - zimbra -c "zmproxyctl start"
```

### 6.3 Seçenek B: Cloudflare DNS doğrulaması (port 80 gerekmez)

Cloudflare → My Profile → API Tokens → **Edit zone DNS** yetkisiyle token oluştur.

```bash
dnf install -y python3-certbot-dns-cloudflare
mkdir -p /root/.secrets && chmod 700 /root/.secrets
cat > /root/.secrets/cloudflare.ini <<'EOF'
dns_cloudflare_api_token = <CLOUDFLARE_API_TOKEN>
EOF
chmod 600 /root/.secrets/cloudflare.ini

certbot certonly --dns-cloudflare \
  --dns-cloudflare-credentials /root/.secrets/cloudflare.ini \
  -d mail.example.com
```

### 6.4 Sertifikayı Zimbra'ya yükle

```bash
mkdir -p /opt/zimbra/ssl/letsencrypt
cp /etc/letsencrypt/live/mail.example.com/*.pem /opt/zimbra/ssl/letsencrypt/
cp /opt/zimbra/ssl/letsencrypt/privkey.pem /opt/zimbra/ssl/zimbra/commercial/commercial.key
chown -R zimbra:zimbra /opt/zimbra/ssl/letsencrypt /opt/zimbra/ssl/zimbra/commercial/commercial.key

su - zimbra -c "/opt/zimbra/bin/zmcertmgr verifycrt comm /opt/zimbra/ssl/zimbra/commercial/commercial.key /opt/zimbra/ssl/letsencrypt/cert.pem /opt/zimbra/ssl/letsencrypt/chain.pem"
```

`verifycrt` zincir hatası verirse (kök sertifika eksik), Let's Encrypt'in kök sertifikasını (ISRG Root X1) `chain.pem` sonuna ekleyip tekrar dene.

Başarılıysa:
```bash
su - zimbra -c "/opt/zimbra/bin/zmcertmgr deploycrt comm /opt/zimbra/ssl/letsencrypt/cert.pem /opt/zimbra/ssl/letsencrypt/chain.pem"
su - zimbra -c "zmcontrol restart"
```

### 6.5 Otomatik yenileme
Let's Encrypt sertifikası ~90 gün geçerli. `certbot renew` için bir cron/systemd timer kur ve yenileme sonrası yukarıdaki kopyalama + `deploycrt` + restart adımlarını çalıştıran bir `--deploy-hook` betiği ekle. Yoksa sertifika süresi dolar.

---

## 7. İç teslimat düzeltmesi (lokalde çalıştı)

Lokal denemede `mail.deneme.local` adı DNS'te olmadığı için LMTP teslimatı bounce oldu. Gerçek DNS'te ad çözülüyorsa gerekmeyebilir. `/etc/hosts` ile iç IP kullanıyorsan (NAT) yine de uygula:

```bash
su - zimbra -c "zmprov mcf zimbraMtaLmtpHostLookup native"
su - zimbra -c "zmprov mcf zimbraMtaSmtpHostLookup native"
su - zimbra -c "zmmtactl restart"
```

Kontrol:
```bash
grep lmtp /var/log/zimbra.log | tail -n 5     # status=sent (250 2.1.5 Delivery OK)
```

### Servis adresini ayarla (webmail/admin linkleri için)
```bash
su - zimbra -c "zmprov md example.com zimbraPublicServiceHostname mail.example.com zimbraPublicServiceProtocol https"
```

---

## 8. DKIM

```bash
su - zimbra -c "/opt/zimbra/libexec/zmdkimkeyutil -a -d example.com"
```

Çıktıda bir **selector** adı ve `v=DKIM1; k=rsa; p=...` şeklinde bir TXT değeri verir. Cloudflare'e ekle:

| Tip | Name | Değer |
|---|---|---|
| TXT | `<selector>._domainkey` | çıktıdaki tüm değer (tırnaksız, tek parça) |

Sonra kontrol:
```bash
su - zimbra -c "/opt/zimbra/libexec/zmdkimkeyutil -q -d example.com"
dig +short TXT <selector>._domainkey.example.com
```

---

## 9. Hesaplar ve giriş

| Ne | Adres |
|---|---|
| Webmail | `https://mail.example.com` |
| Admin paneli | `https://mail.example.com:7071` (sadece iç ağ/VPN) |

Normal kullanıcılar `:7071`'e giremez (lokalde yaşadığımız `account doesn't have admin rights` hatası). Kullanıcı adı **tam adres** olmalı: `kullanici@example.com`.

```bash
su - zimbra -c "zmprov ca kullanici@example.com Sifre123 displayName 'Ad Soyad'"
su - zimbra -c "zmprov sp kullanici@example.com YeniSifre"
```

---

## 10. Test

1. **Dış mail testi:** Gmail'den `kullanici@example.com`'a mail at; sonra Gmail'e geri gönder.
2. Gmail'de maili aç → **Orijinali göster** → SPF, DKIM, DMARC hepsi `PASS` olmalı.
3. **mail-tester.com**: Verdiği adrese mail gönder, puan 9-10/10 hedefle.
4. **mxtoolbox.com**: `MX`, `SPF`, `DKIM`, `Blacklist`, `SMTP Test` kontrolleri.
5. Port erişimi (dışarıdan): `nc -vz mail.example.com 25` / `443` / `993`.

Sorun olursa:
```bash
su - zimbra -c "mailq"
grep postfix /var/log/zimbra.log | tail -n 50
tail -n 50 /opt/zimbra/log/mailbox.log
```

---

## 11. Güvenlik ve bakım

- Admin şifresi güçlü olsun; 7071'i internete açma.
- Açık relay testi: mxtoolbox "Test Email Server" ya da `telnet mail.example.com 25` ile dışarıdan yetkisiz relay denemesi reddedilmeli (Zimbra varsayılanı kapalıdır, `zimbraMtaMyNetworks` değerini genişletme).
- Brute-force koruması için `fail2ban` değerlendir.
- Düzenli yedek (hesap/posta/`/opt/zimbra` anlık görüntüsü) ve OS güncellemesi.
- Sertifika yenilemeyi takip et (bölüm 6.5).

---

## 12. Hızlı kontrol listesi

1. [ ] Lisans türü üretim için uygun mu
2. [ ] Sabit public IP + port 25 açık + PTR `mail.example.com`
3. [ ] Cloudflare: `mail` A (**gri bulut**), MX, SPF, DMARC
4. [ ] `dig` ile A ve MX doğrulandı
5. [ ] Port yönlendirme + firewalld (7071 hariç)
6. [ ] SELinux kapalı, hostname `mail.example.com`, `/etc/hosts` kaydı
7. [ ] `.tgz` sunucuda açıldı, `./install.sh` (dnscache/archiving/onlyoffice `n`)
8. [ ] Domain `example.com`, admin şifresi güçlü, lisans (menü `25`)
9. [ ] `zmcontrol status` hepsi Running
10. [ ] Let's Encrypt sertifikası alındı ve `deploycrt` ile yüklendi
11. [ ] Otomatik yenileme kuruldu
12. [ ] `native` lookup ayarı (hosts kullanıyorsan) + `zmmtactl restart`
13. [ ] DKIM üretildi ve Cloudflare'e eklendi
14. [ ] Gmail ile iki yönlü test, SPF/DKIM/DMARC `PASS`
15. [ ] mail-tester ve blacklist kontrolü
