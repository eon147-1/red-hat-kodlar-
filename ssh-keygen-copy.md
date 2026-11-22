## 1. SSH anahtarı oluştur


```bash
ssh-keygen -t ed25519    # ssh anahtarı oluşturu
```


## 2. SSH anahtarını client tarafına kopyala

```bash
ssh-copy-id kullanici@VM1_IP    # client tarafına anahtarı kopyala
```

## 3. Test et

```bash
ssh kullanici@VM1_IP hostname   # test et
```