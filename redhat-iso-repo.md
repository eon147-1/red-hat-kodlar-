red hat iso yu repo olarak ekleme

lsblk  #bağlı şeyleri listeler


mkdir -p /mnt/rhel
mount /dev/sr1 /mnt/rhel	#iso yu dizine mount ediyoruz

ls /mnt/rhel	#içinde BaseOS ve AppStream olması lazım

şimdi repo doyası oluşturucaz

"""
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
"""

dnf clean all
dnf repolist	#repolara eklenmişmi bakıyoruz

dnf install vsftpd --disablerepo="*" --enablerepo="local--baseos,local-appstream"

artık kurulması gerek ftp server