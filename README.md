# toshi-kasa-agy

Toshiba Satellite L735 üzerindeki fiziksel touchpad kilidi tuşunu (`XF86Launch1`) kullanarak touchpad kilidini açan ve QTerminal içinde `kasa` sunucusuna SSH bağlantısı kurup `agy` CLI başlatan yardımcı betik ve udev/hwdb yapılandırması.

## Dosyalar
- `toshi-kasa-agy` — `~/.local/bin/toshi-kasa-agy` konumuna kurulacak ana betik.
- `61-keyboard-local.hwdb` — `/etc/udev/hwdb.d/61-keyboard-local.hwdb` için tuş eşlemesi (`f2` → `prog1`, `f1` → `f24` döngü önleme).
- `99-toshi-touchpad-unlock.rules` — `/etc/udev/rules.d/99-toshi-touchpad-unlock.rules` için `TOS1900:00/touchpad` yazma izni ve açılışta kilit açma kuralı.

## Özellikler (Son Sürüm)
- `unlock_touchpad` fonksiyonu debounce kontrolünden **önce** çalışır; hızlı çift basışlarda touchpad `0` (kilitli) durumunda kalmaz.
- EC geçiş çakışmasını önlemek için `setsid -f` ile arka planda `0.12s`, `0.23s`, `0.45s` aralıklarla touchpad kilidi kontrol edilip açılır.
- `--inner` argümanı ve `TOSHI_KASA_AGY_INNER=1` birlikte desteklenir; terminal açılır açılmaz durum mesajı basılır.
- Gereksiz WAN probe gecikmesini önlemek için LAN varsa `kasa-lan`, yoksa doğrudan `kasa-ts` hedefi kullanılır.
- SSH bağlantı parametreleri sertleştirilmiştir (`ConnectTimeout=6`, `ConnectionAttempts=2`, `ServerAliveInterval=10`, `ServerAliveCountMax=3`, `GSSAPIAuthentication=no`, `IdentitiesOnly=yes`).
- Bağlantı hatasında 2 saniye bekleyip 1 kez otomatik yeniden dener.

## Kurulum
```bash
install -m 755 toshi-kasa-agy ~/.local/bin/toshi-kasa-agy
sudo install -m 644 61-keyboard-local.hwdb /etc/udev/hwdb.d/61-keyboard-local.hwdb
sudo install -m 644 99-toshi-touchpad-unlock.rules /etc/udev/rules.d/99-toshi-touchpad-unlock.rules
sudo systemd-hwdb update
sudo udevadm trigger
```

LXQt Global Shortcuts (`~/.config/lxqt/globalkeyshortcuts.conf`) altında:
```ini
[XF86Launch1.43]
Comment=Touchpad tusu ile ssh kasa + agy
Enabled=true
Exec=/home/toshi/.local/bin/toshi-kasa-agy
```
