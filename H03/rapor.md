# H03 · Kurulum günlüğü

- **Yöntem:** WSL2
- **Ubuntu sürümü:** Ubuntu 22.04.5 LTS
- **PX4 sürümü:** `v1.18.0-beta1-1889-gf41ad4397e`
- **Gazebo sürümü:** Gazebo Sim, version 8.15.0
- **Başlatma komutu:** `make px4_sitl gz_x500`

## Hatalar ve çözümler

| Hata mesajı | Neden oldu | Nasıl çözdüm |
|---|---|---|
| `Preflight Fail: No connection to the GCS` (QGC `Disconnected`) | WSL2 varsayılan NAT ağında çalıştığı için PX4'ün `localhost` MAVLink (UDP 14550) yayını Windows'taki QGroundControl'e ulaşmadı. | WSL Settings → Ağ bölümünden Ağ Modu `Mirrored` yapıldı ve `wsl --shutdown` ile yeniden başlatılınca QGC otomatik bağlandı. |

## Ekran görüntüsü

![Gazebo x500, PX4 SITL ve QGroundControl](./ortam.png)

## Seçmeli Görev (Deneme 2) · Sıralı Başlatma Komutları

### Başlatma sırası
1. PowerShell'de Ubuntu 22.04 ortamını aç:
   ```powershell
   wsl -d Ubuntu-22.04
   ```
2. PX4 proje klasörüne geç:
   ```bash
   cd ~/PX4-Autopilot
   ```
3. PX4 SITL ve Gazebo `x500` simülasyonunu başlat:
   ```bash
   make px4_sitl gz_x500
   ```
4. Windows'ta **QGroundControl** uygulamasını aç (`Mirrored` ağ modu sayesinde `UDP 14550` üzerinden araca otomatik bağlanır).

### Kapatma sırası
1. PX4 terminalinde `Ctrl + C` ile simülasyonu durdur.
2. `exit` yazarak Ubuntu oturumundan çık.
3. PowerShell'de `wsl --shutdown` ile arka plandaki WSL'yi kapat.