# Bekre VPN

Kendi Linux sunucumda kullanmak için geliştirdiğim kişisel VPN projesi. Normal kullanımda WireGuard, UDP bağlantısının kısıtlandığı ağlarda ise OpenVPN + Stunnel kullandım. Üniversite ağında WireGuard çalışmadığında ikinci mod üzerinden bağlantı kurdum.

Kullanıcı ekleme, IP dağıtımı ve yapılandırma dosyalarının hazırlanmasını Bash betikleriyle otomatikleştirdim. Bağlantıları yönetmek için Python ve CustomTkinter ile bir masaüstü arayüzü geliştirdim.

Mayıs 2026'da WireGuard ve OpenVPN + Stunnel modlarını gerçek bir VPS üzerinde kullandım. İki modda da çıkış IP'sinin sunucunun IP'si olduğunu ve IPv6 sızıntısı olmadığını kontrol ettim. Bu testler projenin önceki sürümüne ait. Güncel sürümü gerçek ortamda henüz tekrar test etmedim.

## Kullanılan teknolojiler

- WireGuard, OpenVPN, Stunnel, Easy-RSA, iptables
- Bash (kullanıcı yönetimi)
- Python 3, CustomTkinter (istemci arayüzü)
- PyInstaller, GitHub Actions (Windows EXE)

## Nasıl çalışır

```
WireGuard modu:  istemci -> UDP 443 -> WireGuard
OpenVPN modu:    istemci -> OpenVPN -> Stunnel (TLS) -> TCP 443 -> Stunnel -> OpenVPN
```

UDP ve TCP ayrı port alanları kullandığı için ikisi de 443'te dinleyebilir.

```
client/vpn_client.py          arayüz
client/build_windows.bat      elle EXE derleme
server/scripts/add-user.sh    anahtar, sertifika, IP ve istemci config'i üretir
server/scripts/remove-user.sh sertifikayı iptal eder, peer'ı siler
server/scripts/create-package.sh  istemci paketi ve SHA-256 özeti
server/scripts/list-users.sh  son handshake'e göre durum
server/configs/               WireGuard ve Stunnel sunucu şablonları
tests/                        Bash betikleri için mock testleri
docs/                         mimari, güvenlik ve test notları
.github/workflows/build-release.yml  tag push'unda EXE derler
```

## Kurulum ve çalıştırma

### Sunucu (Ubuntu 24.04, root olarak)

Kurulum adımları yeni bir Ubuntu sunucusu içindir. Kurulu bir sunucuda tekrar çalıştırırsan anahtarlar ve `wg0.conf` içindeki kullanıcılar silinir. WireGuard şablonu, tünel açıkken sunucunun tamamında IPv6'yı kapatır.

```bash
apt update
apt install -y git wireguard openvpn stunnel4 easy-rsa iptables python3 zip openssl
git clone https://github.com/bekirdalkilic/bekre-vpn.git
cd bekre-vpn
```

WireGuard:

```bash
(umask 077; wg genkey | tee /etc/wireguard/server_private.key | wg pubkey > /etc/wireguard/server_public.key)
install -m 600 server/configs/wg0.conf.template /etc/wireguard/wg0.conf
sed -i "s|<SUNUCU_OZEL_ANAHTARI>|$(cat /etc/wireguard/server_private.key)|" /etc/wireguard/wg0.conf
echo 'net.ipv4.ip_forward=1' > /etc/sysctl.d/99-bekre-vpn.conf
sysctl --system
```

NAT kuralı arayüzü `eth0` varsayar. `ip route | grep default` farklı bir ad gösteriyorsa `/etc/wireguard/wg0.conf` içinde değiştir. Sonra:

```bash
systemctl enable --now wg-quick@wg0
```

Sertifikalar (CA parolası sorulur):

```bash
cp -r /usr/share/easy-rsa /etc/openvpn/easy-rsa
(cd /etc/openvpn/easy-rsa && ./easyrsa init-pki && ./easyrsa build-ca && ./easyrsa build-server-full server nopass && ./easyrsa gen-dh && ./easyrsa gen-crl)
```

Stunnel:

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 365 -subj "/CN=bekre-vpn" \
  -keyout /etc/stunnel/stunnel.key -out /etc/stunnel/stunnel.pem
chmod 600 /etc/stunnel/stunnel.key
cp server/configs/stunnel-server.conf.template /etc/stunnel/stunnel.conf
systemctl enable stunnel4
systemctl restart stunnel4
```

OpenVPN için `/etc/openvpn/server/server.conf` repoda yok, elle yazman gerekir. En az şunları sağlamalı: `127.0.0.1:1194` üzerinde TCP dinlemesi ve `crl-verify /etc/openvpn/easy-rsa/pki/crl.pem`. Yazdıktan sonra:

```bash
systemctl enable --now openvpn-server@server
```

Betikler (`203.0.113.10` yerine sunucunun IP'sini yaz):

```bash
mkdir -p /root/scripts
cp server/scripts/*.sh client/vpn_client.py /root/scripts/
chmod +x /root/scripts/*.sh
sed -i 's/^SERVER_IP="<SUNUCU_IP>"/SERVER_IP="203.0.113.10"/' /root/scripts/add-user.sh
```

### İstemci (Linux)

Paketler, Fedora:

```bash
sudo dnf install -y git wireguard-tools openvpn stunnel curl python3-tkinter
```

Paketler, Ubuntu/Debian:

```bash
sudo apt install -y git wireguard-tools openvpn stunnel4 curl python3-tk python3-venv
```

Sonra:

```bash
git clone https://github.com/bekirdalkilic/bekre-vpn.git
cd bekre-vpn
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
mkdir -p client/configs
```

`wg0.conf`, `client.ovpn` ve `stunnel.conf` dosyalarını `client/configs/` içine koy ve çalıştır:

```bash
.venv/bin/python client/vpn_client.py
```

İstemci yetki isteyen komutlar için `pkexec` (polkit) kullanır.

Dikkat: WireGuard modu `/etc/wireguard/wg0.conf` dosyasının üzerine yazar.

### İstemci (Windows)

1. WireGuard, OpenVPN ve Stunnel'i kur.
2. [Releases](../../releases) sayfasından `BekreVPN.exe` indir.
3. EXE'nin yanına `configs` klasörü aç, üç config dosyasını içine koy.
4. EXE'yi yönetici olarak çalıştır.

EXE imzasızdır. Kendin derlemek istersen, depo klasöründe:

```bat
cd client
build_windows.bat
```

## Örnek kullanım

Sunucuda:

```bash
/root/scripts/add-user.sh ahmet
/root/scripts/create-package.sh ahmet    # /root/packages/ahmet.zip
/root/scripts/list-users.sh
```

Kullanıcıyı silmek gerektiğinde, ayrıca:

```bash
/root/scripts/remove-user.sh ahmet
```

`add-user.sh` çıktısının sonu:

```
✅ 'ahmet' kullanıcısı oluşturuldu!
📁 Dosyalar: /root/clients/ahmet/
   ├── wg0.conf       (WireGuard — hızlı mod, UDP 443)
   ├── client.ovpn    (OpenVPN — engel atlatma)
   └── stunnel.conf   (Stunnel — TCP 443 üzerinden)
🌐 WireGuard IP: 10.0.0.4
```

<!-- Ekran görüntüsü: istemci arayüzü (IP adresini kapat) -->

Testler (root gerekmez, gerçek VPN bağlantısını test etmez):

```bash
bash tests/run_all.sh
```

## Bilinen eksikler / Yapılacaklar

- OpenVPN `server.conf` şablonu yok. `crl-verify` eksikse silinen kullanıcı bağlanmaya devam eder.
- Arayüz bağlantı durumunu güvenilir göstermiyor: WireGuard handshake doğrulanmıyor, OpenVPN kapanırsa durum güncellenmiyor.
- İstemci `stunnel.conf` sunucu sertifikasını doğrulamıyor. Sunucuyu yalnızca içteki OpenVPN TLS katmanı doğruluyor.
- İstemci özel anahtarları sunucuda ve zip paketinde duruyor, CA anahtarı da aynı sunucuda.
- Kill switch yalnızca Linux, WireGuard modu ve IPv4 için var. Gerçek ortamda test edilmedi.

Teknik dokümantasyon: [docs/SECURITY.md](docs/SECURITY.md), [docs/TESTING.md](docs/TESTING.md), [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

Öğrenme amaçlı bir proje; üretim için doğrulanmadı. Kod incelemeleri yapay zeka (Claude) desteğiyle yapıldı. Ticari kullanım yasak, bkz. [NOTICE.md](NOTICE.md).
