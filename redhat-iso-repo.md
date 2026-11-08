# RHEL ISO'yu Yerel Repo Olarak Ekleme

İnternete çıkamayan RHEL sunucuda, takılı ISO'yu repo yapıp paket kurma.

## 1. ISO'yu bul

```bash
lsblk    # bağlı diskleri/ISO'ları listeler (ISO genelde sr0, sr1... olarak görünür)
```

## 2. ISO'yu dizine mount et

GUI ISO'yu otomatik bağlamışsa önce onu kaldır (`/run/media/...` altındaki yol):

```bash
umount /run/media/<kullanici>/<iso-adi>
```

Sonra kalıcı dizine bağla:

```bash
mkdir -p /mnt/rhel
mount /dev/sr1 /mnt/rhel    # "write-protected, read-only" uyarısı normal
ls /mnt/rhel                # içinde BaseOS ve AppStream olmalı
```

## 3. Repo dosyasını oluştur

```bash
cat > /etc/yum.repos.d/local.repo << 'EOF'
[local-baseos]
name=Local BaseOS
baseurl=file:///mnt/rhel/BaseOS
enabled=1
gpgcheck=0

[local-appstream]
name=Local AppStream
baseurl=file:///mnt/rhel/AppStream
enabled=1
gpgcheck=0
EOF
```

## 4. Repoları kontrol et

```bash
dnf clean all
dnf repolist    # local-baseos ve local-appstream görünmeli
```

## 5. Paketi sadece yerel repodan kur

```bash
dnf install vsftpd --disablerepo="*" --enablerepo="local-baseos,local-appstream"
```

Sonunda `Complete!` yazmalı.

## 6. Servisi başlat

```bash
systemctl enable --now vsftpd
systemctl status vsftpd    # active (running) olmalı, çıkmak için q
```

## Notlar

- Sunucu yeniden başlarsa mount düşer, repo çalışmaz. Kalıcı yapmak için `/etc/fstab` satırı eklenebilir.
- Aynı ISO iki kez bağlanmışsa (sr1, sr2) birini kullanmak yeterli.
- Firewall (port 21) ve SELinux ayarları ayrı adım.
