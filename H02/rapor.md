# H02 - PX4 Positian ve Ardupilot Loiter 

## Kavramlar

|Bileşen|Sınıfı|Görevi|
|---|---|---|
|Pixhawk|Donanım|Uçuş Kontrol Kartı.|
|PX4|Yazılım|Uçuş kontrol kartı üzerinde çalışan Otopilot yazılımı.|
|Jetson|Donanım|Görev Blgisayarı.|
|ROS 2|Yazılım|Linux tabanlı bir framework görev bilgisayarında çalışır.
|QGroundControl|Yazılım|Karadan aracı kontrol edebildiğimiz açık kaynaklı yazılım.|
|MAVLink|Protokol|Pixhawk ile Yer istasyonu arasındaki iletişimde kullanılan haberleşme protokolu.|
|MAVSDK|Kütüphane|MAVlink mesajlarını okumak ve göndermek için kullandıgımız yüksek seviyeli programlama kütüphanesi.|
|XRCE-DDS|Protokol|Pixhawk ile Jetson arasında haberleşmede kullanılan protokol.|



## Karşılastırma 

|Uçuş Modu|Ne iş yapar|İhtiyaç duyduğu konum bilgisi|
|---|---|---|
|PX4-Position|Stick'lerle yatay ivme/hız ve dikey tırmanma hızı kontrol edilir; stick'ler bırakıldığında araç frenleyip 3B konumunu ve irtifasını rüzgara karşı sabit tutar.|Geçerli 3B konum tahmini , irtifa ve yöneli bilgisi gerekir.|
|Ardupilot-Loiter|Stick'lerle konum, irtifa ve yön kontrol edilir; stick bırakıldığında araç yavaşlayıp durarak yerini korur.| İyi bir 3D GPS kilidi veya GPS dışı konum sensörü, irtifa ve sağlıklı pusula bilgisi gerekir.|
|PX4 Offboard| Aracın kumanda yerine harici bir yazılımdan gelen konum, hız veya yönelim komutlarıyla otonom uçmasını sağlar.|Konum/hız komutları için geçerli yerel 3B konum tahmini , irtifa , pusula ve harici sistemden sürekli komut akışı gerekir.|


## Kaynakça

[**PX4 Position**](https://docs.px4.io/main/en/flight_modes_mc/position)

[**Ardupilot Loiter**](https://ardupilot.org/copter/docs/loiter-mode.html#loiter-mode)

[**PX4 Offboard**](https://docs.px4.io/main/en/flight_modes/offboard)