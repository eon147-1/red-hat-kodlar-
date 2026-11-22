# Ansible ile 3 RHEL VM'e Dosya Dağıtma (Özet)

## Genel Bilgi
- **Ansible**: Agentless (ajan kurmaya gerek yok), SSH ile çalışır, YAML ile yazılır, idempotent'tir (aynı playbook tekrar çalışınca gereksiz değişiklik yapmaz).
- **Kontrol makinesi**: `kebabistan` (RHEL 9.0)
- **Hedef VM'ler**: `192.168.1.168`, `192.168.1.162`, `192.168.1.137`
- **Bağlantı kullanıcısı**: `root`
- **Dağıtılacak dosya**: `/data/metric.sh` → hedefte `/metric.sh`

---

## Adım 1: Ansible'ı kur (kontrol makinesinde)

Ayrıntı: Sistemde ISO'dan kalma `local-baseos` ve `local-appstream` repoları vardı ve hata veriyordu. Önce bunları kapat.

```bash
dnf config-manager --set-disabled local-baseos local-appstream
dnf repolist
dnf install ansible-core -y
ansible --version
```

Alternatif (config-manager çalışmazsa):

```bash
sed -i 's/^enabled *= *1/enabled=0/' /etc/yum.repos.d/local*.repo
```

---

## Adım 2: SSH anahtarı oluştur

```bash
ssh-keygen -t ed25519
```

Sorulara Enter ile geç.

## Adım 3: Anahtarı VM'lere kopyala

```bash
ssh-copy-id root@192.168.1.168
ssh-copy-id root@192.168.1.162
ssh-copy-id root@192.168.1.137
```

Test:

```bash
ssh root@192.168.1.168 hostname
```

### Sorun giderme
| Hata | Çözüm |
|---|---|
| Permission denied | `/etc/ssh/sshd_config` içinde `PermitRootLogin yes` yap, `systemctl restart sshd` |
| Connection refused | `systemctl enable --now sshd` |
| Güvenlik duvarı engeli | `firewall-cmd --permanent --add-service=ssh && firewall-cmd --reload` |

---

## Adım 4: Inventory dosyası

```bash
mkdir -p ~/ansible && cd ~/ansible

cat > inventory.ini << 'EOF'
[rhel]
192.168.1.168
192.168.1.162
192.168.1.137

[rhel:vars]
ansible_user=root
EOF
```

## Adım 5: Bağlantı testi

```bash
ansible -i inventory.ini rhel -m ping
```

Üç IP için de `SUCCESS` ve `pong` görmelisin.

---

## Adım 6: Playbook

```bash
cat > dosya-birak.yml << 'EOF'
- hosts: rhel
  tasks:
    - name: metric.sh dosyasını kök dizine kopyala
      copy:
        src: /data/metric.sh
        dest: /metric.sh
        owner: root
        group: root
        mode: '0755'
EOF
```

> Root ile bağlandığımız için `become: true` gerekmedi. Normal kullanıcıyla bağlanırsan ekle.

## Adım 7: Kuru çalıştırma (isteğe bağlı)

```bash
ansible-playbook -i inventory.ini dosya-birak.yml --check
```

## Adım 8: Çalıştır

```bash
ansible-playbook -i inventory.ini dosya-birak.yml
```

Sonunda her makine için `failed=0` olmalı.

## Kontrol

```bash
ansible -i inventory.ini rhel -m shell -a "ls -l /metric.sh"
```

Beklenen: `-rwxr-xr-x 1 root root ... /metric.sh`

---

## Faydalı Notlar
- Playbook'u tekrar çalıştırırsan dosya aynıysa `changed=0` çıkar.
- Dosyayı güncellersen tekrar çalıştırman yeterli, sadece değişenlere kopyalar.
- Script'i üç makinede birden çalıştırmak için:
  ```bash
  ansible -i inventory.ini rhel -m shell -a "/metric.sh"
  ```
- Güvenlik için anahtar dağıtıldıktan sonra `PermitRootLogin prohibit-password` yapılabilir.