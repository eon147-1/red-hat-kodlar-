# Zimbra NETWORK 10.1.0 – RHEL 9 Lokal Deneme Kurulumu

Ortam: RHEL 9 VM, 8 GB RAM, lokal ağ (192.168.1.x), sahte domain `deneme.local`, hostname `mail.deneme.local`, sunucu IP `192.168.1.5`.
Paket: `zcs-NETWORK-10.1.0_GA_4688.RHEL9_64.20240911074203.tgz` (deneme lisans anahtarıyla)

> Not: Lisans anahtarı kişiye özeldir, bu dosyada `<LISANS_ANAHTARI>` olarak yazıldı.

---

## 0. Gereksinimler

| Konu | Değer | Durum |
|---|---|---|
| RAM | En az 6 GB, rahat 8 GB | 1.7 GB ile başlandı, **yetmez**; 8 GB'a çıkarılınca sorun kalmadı |
| Disk | 30+ GB boş | `/` %47-58 dolu görünüyordu, sorun çıkmadı |
| Ağ | Sunucu internete çıkabilmeli (paket indirme + lisans aktivasyonu) | Çalıştı |
| Lisans | Mailden gelen **License Key** (dosya değil, anahtar) | Konfigürasyon menüsünde girildi |

---

## 1. Sistemi hazırla

```bash
dnf update -y
dnf install -y tar wget unzip perl-core nmap-ncat libaio sysstat gmp bind-utils net-tools
```

## 2. SELinux ve firewall'u kapat (sadece deneme için)

```bash
setenforce 0
sed -i 's/^SELINUX=.*/SELINUX=disabled/' /etc/selinux/config
systemctl disable --now firewalld
systemctl disable --now postfix 2>/dev/null
```

## 3. Hostname ve hosts (en kritik kısım)

```bash
hostnamectl set-hostname mail.deneme.local
echo "192.168.1.5  mail.deneme.local  mail" >> /etc/hosts
hostname -f        # mail.deneme.local yazmalı
```

IP'yi kendi sunucunun IP'siyle değiştir (`ip a` ile bak).

---

## 4. Paketi aç (DİKKAT: sunucuda aç)

```bash
cd /root
tar xzvf zcs-NETWORK-10.1.0_GA_4688.RHEL9_64.20240911074203.tgz
cd zcs-NETWORK-10.1.0_GA_4688.RHEL9_64.20240911074203
```

### ❌ Yaşanan hata: Permission denied
`.tgz` Windows'ta açılıp Linux'a kopyalanınca çalıştırma izinleri kayboldu:

```
./util/globals.sh: line 24: bin/get_plat_tag.sh: Permission denied
./util/utilfunc.sh: line 3000: [: =: unary operator expected
```

✅ Çözüm: Arşivi **Windows'ta açma**, `.tgz` dosyasını doğrudan RHEL'de `tar xzvf` ile aç. (Sonuç: hatalar kayboldu.)

---

## 5. Kurulumu başlat

```bash
./install.sh
```

Sırayla:

| Soru | Cevap |
|---|---|
| License agreement `[N]` | `yes` (Enter'a basma, varsayılan N) |
| Use Zimbra's package repository `[Y]` | `y` |
| `zimbra-ldap`, `logger`, `mta`, `snmp`, `license-daemon`, `store`, `apache`, `spell`, `convertd`, `memcached`, `proxy` | `y` |
| `zimbra-dnscache` | `n` önerilir (aşağıya bak) |
| `zimbra-archiving` | `n` |
| `zimbra-onlyoffice` | `n` önerilir (rabbitmq + epel çeker, RAM yer) |
| `The system will be modified. Continue? [N]` | `y` (Enter'a basma) |

### ⚠️ Yaşanan sorunlar
- Bu soruya boş Enter basılınca `Exit?` sorusu çıktı. `Y` ile çıkıp tekrar başlamak gerekti.
- dnscache ve onlyoffice için `y` denildi, 8 GB RAM'de sorunsuz kuruldu. dnscache'i sonradan konfigürasyon menüsünden kapattık (bkz. 6.3).
- Kurulumun "downloading packages" aşaması birkaç dakika sürer, ekran takılmış gibi durur, normal.

---

## 6. Konfigürasyon menüsü

Paketler kurulunca `Running Post Installation Configuration` başlar.

### 6.1 DNS uyarıları (beklenen, sorun değil)

```
DNS ERROR resolving mail.deneme.local
Change hostname [Yes]     → no
DNS ERROR resolving MX for mail.deneme.local
Change domain name? [Yes] → yes
Create domain:            → deneme.local
DNS ERROR resolving MX for deneme.local
Re-Enter domain name? [Yes] → no
```

Sonuç: hostname `mail.deneme.local`, domain `deneme.local`.

### 6.2 Zorunlu ayarlar (kırmızı `*******` satırlar)

Ana menü → `7` (zimbra-store):

| Satır | Ne yapılır |
|---|---|
| `4) Admin Password` | `4` yaz, şifre belirle (min 6 karakter) |
| `25) License Activation` | `25` → `1) Activate license with installation` → anahtarı yapıştır |

#### ❌ Yapılan hata
- Lisans anahtarı yanlışlıkla **admin şifresi** alanına yapıştırıldı. Sonra `zmprov sp` ile değiştirildi (bkz. 8).
- Lisans anahtarı EULA sorusunda değil, **sadece bu menüde** (`25`) soruluyor.

### 6.3 dnscache'i kapat

Ana menü → `5` (zimbra-dnscache) → `1` (Status) → `Disabled` → `r`.

Sebep: Zimbra'nın dnscache'i `/etc/hosts` okumaz, `mail.deneme.local` çözülmez.

### 6.4 Uygula

```
a                                   (apply)
Save configuration data to a file?  Enter
Save config in file                 Enter
The system will be modified - continue?  yes   (varsayılan No!)
```

10-20 dakika sürer. Terminali kapatma.

Bitince: `Configuration complete - press return to exit`.

### 6.5 Kontrol

```bash
su - zimbra -c "zmcontrol status"
```

✅ Sonuç: tüm servisler `Running` (amavis, ldap, license-daemon, mailbox, mta, proxy, onlyoffice, vb.)

---

## 7. Giriş adresleri

Windows'taki `C:\Windows\System32\drivers\etc\hosts` dosyasına (Notepad yönetici olarak) ekle:

```
192.168.1.5  mail.deneme.local
```

| Ne | Adres | Kim girer |
|---|---|---|
| Admin paneli | `https://mail.deneme.local:7071` | Sadece `admin@deneme.local` |
| Webmail | `https://mail.deneme.local` (alternatif `:8443`) | Normal kullanıcılar |

Sertifika uyarısı normal (self-signed), "Gelişmiş → devam et".

### ❌ Yaşanan hata: Kullanıcı hesabı giremiyor
Normal kullanıcı (`eon147`) `:7071` adresinden girmeye çalışıyordu. Log:

```
Admin Authentication failed for eon147@deneme.local as the account doesn't have admin rights
```

✅ Çözüm: Normal kullanıcılar **port yazmadan** `https://mail.deneme.local` adresinden, **tam e-posta adresiyle** girer.

---

## 8. Hesap ve şifre işlemleri

Admin panelinde: Accounts → New → Account name, Last name → Finish.

Komut satırından:

```bash
# Şifre belirle / sıfırla
su - zimbra -c "zmprov sp eon147@deneme.local Deneme123"

# Admin şifresi değiştir
su - zimbra -c "zmprov sp admin@deneme.local YeniSifre123"

# Hesap durumu
su - zimbra -c "zmprov ga eon147@deneme.local zimbraAccountStatus zimbraMailHost"
```

---

## 9. İç mail teslim sorunu (en önemli düzeltme)

### ❌ Belirti
İç mail gönderilince alıcıya ulaşmadı, `mailq` boştu. Log:

```bash
grep -E "postfix|lmtp" /var/log/zimbra.log | tail -n 30
```
```
lmtp ... status=bounced (Host or domain name not found.
Name service error for name=mail.deneme.local type=A: Host not found)
```

Sebep: Postfix, `mail.deneme.local` adını sadece DNS'ten arıyor, `/etc/hosts` okumuyor. Modem DNS'i de bu adı bilmiyor.

### ✅ Çözüm

```bash
su - zimbra -c "zmprov mcf zimbraMtaLmtpHostLookup native"
su - zimbra -c "zmprov mcf zimbraMtaSmtpHostLookup native"
su - zimbra -c "zmmtactl restart"
```

Kontrol (yeni mail attıktan sonra):

```bash
grep lmtp /var/log/zimbra.log | tail -n 5
```
Beklenen: `status=sent (250 2.1.5 Delivery OK)`.

Notlar:
- Bounce olan eski mailler kendiliğinden tekrar denenmez, yeniden gönder.
- Denenip işe **yaramayan**: `zimbraMtaMyDestination` değiştirmek bu sorunu çözmedi.
- ✅ Sonuç: iç mailler gidip geliyor.

---

## 10. Faydalı komutlar

```bash
su - zimbra -c "zmcontrol status"      # servis durumu
su - zimbra -c "zmcontrol stop"        # durdur
su - zimbra -c "zmcontrol start"       # başlat
su - zimbra -c "mailq"                 # mail kuyruğu
su - zimbra -c "zmlicense -p"          # lisans bilgisi
tail -f /opt/zimbra/log/audit.log      # giriş denemelerini izle
tail -n 50 /opt/zimbra/log/mailbox.log
grep postfix /var/log/zimbra.log | tail -n 30
```

---

## 11. Hızlı kontrol listesi (sıfırdan kurulum)

1. [ ] VM: 8 GB RAM, 30+ GB disk, internet var
2. [ ] `dnf update`, bağımlılık paketleri
3. [ ] SELinux ve firewalld kapalı
4. [ ] Hostname `mail.deneme.local`, `/etc/hosts` kaydı, `hostname -f` doğru
5. [ ] `.tgz` doğrudan **sunucuda** açıldı (Windows'ta değil)
6. [ ] `./install.sh`: EULA `yes`, dnscache/archiving/onlyoffice `n`, son soru `y`
7. [ ] DNS uyarıları: hostname `no`, domain `yes` → `deneme.local`, re-enter `no`
8. [ ] Menü `7`: admin şifresi + `25` lisans (kurulumla aktive)
9. [ ] Menü `5`: dnscache `Disabled`
10. [ ] `a` → `yes`, 10-20 dk bekle
11. [ ] `zmcontrol status` hepsi Running
12. [ ] Windows hosts kaydı, admin paneli `:7071`
13. [ ] Normal kullanıcı girişi portsuz adresten
14. [ ] **LMTP/SMTP host lookup `native`** ayarı + `zmmtactl restart`
15. [ ] İç mail testi, `status=sent` kontrolü
16. [ ] VM snapshot

---

## 12. Sınırlamalar

- Sadece **iç mail** çalışır. Dış adreslere gitmez, dışarıdan gelmez (gerçek domain, MX kaydı, port 25 gerekir).
- Sunucu IP'si değişirse hem sunucudaki hem Windows'taki hosts kaydını güncelle.
- Evaluation lisansı süreli ve sadece üretim dışı kullanım içindir.
