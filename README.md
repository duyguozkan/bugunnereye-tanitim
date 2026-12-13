# BugünNereye

**Yakınındaki yerleri keşfet, rotanı paylaş ve arkadaşlarınla şehir görevlerine katıl.** BugünNereye, şehir keşfini sosyal özellikler ve ekip görevleriyle birleştiren bir Android uygulaması.

[Uygulamayı keşfet ve Android sürümüne ulaş](https://bugunnereye.meccode.com) · [Ana proje deposu](https://github.com/duyguozkan/bugunnereye) (erişim gerekli)

## Uygulamadan ekranlar

| Ana Sayfa | FİRAR | KOMBO |
| :---: | :---: | :---: |
| [<img src="screenshots/home.webp" alt="BugünNereye ana sayfası" width="215">](screenshots/home.webp) | [<img src="screenshots/firar.webp" alt="FİRAR keşif haritası" width="215">](screenshots/firar.webp) | [<img src="screenshots/kombo.webp" alt="KOMBO ekip görevleri" width="215">](screenshots/kombo.webp) |
| Günün Keşfi ve modüllere hızlı erişim | Haritada yakın noktalar ve rotalar | Ekip kurma, ortak görevler ve sıralama |

<details>
<summary>Hareketli uygulama demosu</summary>

<img src="https://raw.githubusercontent.com/duyguozkan/duyguozkan/main/bugunnereye-demo.gif" width="226" alt="Ana sayfa, FİRAR ve KOMBO ekranlarının hareketli demosu">

</details>

## Uygulamada neler var?

- **FİRAR** · Haritada yakın yerleri keşfet ve rota oluştur.
- **KOMBO** · Arkadaşlarınla ekip kur ve ortak görevleri tamamla.
- **HERO X** · Şehir görevlerine katıl ve puan kazan.
- **KAOS ve RADAR** · Mesajlaş ve yeni insanlarla eşleş.
- **VİBE ve Dünyaya Açıl** · Hikâyeleri ve şehir keşiflerini paylaş.

## Geliştirme ekibi

| Ekip üyesi | Güncel sorumlulukları |
| --- | --- |
| **[Duygu Özkan](https://github.com/duyguozkan)** | Proje liderliği, iş bölümü, mobil arayüz tasarımı, modül entegrasyonu, Android test ve yayın. *Malikâne Sakinleri* oyun tasarımı. |
| [Toprak Tuğra Sezgin](https://github.com/topraktugrasezgin) | FİRAR, harita, mekân arama ve rota akışları. |
| [Nisa Yaşar](https://github.com/nisayasar104) | Hesap güvenliği, profil, VİBE gönderileri, hikâyeler ve keşif paylaşımları. |
| [Şaziye Nur Ekici](https://github.com/nurekici0saziye-ux) | Kullanıcı arama, arkadaşlık ve takip istekleri, RADAR eşleştirme, KAOS mesajlaşma ve OYUN. |
| [Emir Özlütıraş](https://github.com/emirozlutiras) | KOMBO ekip görevleri, HERO X iyilik görevleri, cüzdan ve ödüller. |

**Teknik danışmanlık ve geliştirme desteği** · [Emir Çeliksu](https://github.com/emirceliksu)

## Teknolojiler

| Katman | Teknoloji |
| --- | --- |
| **Mobil** | Flutter, Dart, Riverpod, go_router, flutter_map |
| **Sunucu** | Go, chi, pgx, sqlc, goose, asynq, WebSocket |
| **Veri ve medya** | PostgreSQL, PostGIS, Valkey, SeaweedFS (S3) |
| **Altyapı** | Docker Compose, Caddy, Prometheus, Loki |
| **API sözleşmesi** | OpenAPI |

Kurulum, demo verisi ve test komutları [ana proje deposunun README’sinde](https://github.com/duyguozkan/bugunnereye#kurulum-docker) yer alıyor.
