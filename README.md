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

| Ekip üyesi | Sorumlulukları | Tasarladığı oyun |
| --- | --- | --- |
| **[Duygu Özkan](https://github.com/duyguozkan)** | Proje liderliği, iş bölümü, arayüz tasarımı ve modül entegrasyonu. Ortak API ve veri altyapısının koordinasyonu, medya ve bildirim altyapısı, yönetim paneli, kalite kontrol, Android testleri, yayın süreci ve tanıtım sitesi. Şaziye Nur ile birlikte OYUN sayfasının yönetimi. | Malikâne Sakinleri |
| [Toprak Tuğra Sezgin](https://github.com/topraktugrasezgin) | FİRAR haritası, mekân arama, mesafe ve tahmini varış süresi. Keşfet filtreleri, Günün Keşfi, etkinlikler ve Rotayı Devret. Dünyaya Açıl’ın konum ve harita özellikleri, SİNYAL yakınlık hesabı, Adımsayar, adım düelloları, ekip yarışları, yürüyüş ve GPS ile koşu takibi. | Kim Bu Katil? |
| [Nisa Yaşar](https://github.com/nisa-yasar) | Hesap güvenliği, gizlilik, profil düzenleme, engelleme ve şikâyet işlemleri. VİBE gönderileri, yorumlar, tepkiler ve hikâyeler. SİNYAL ve FREKANS için hikâye içerikleri, Dünyaya Açıl’da fotoğraflı keşif paylaşımları ve yayın öncesi inceleme. | Kül Dağı |
| [Şaziye Nur Ekici](https://github.com/saziyenurekici) | VİBE’de kullanıcı arama, arkadaşlık ve takip istekleri. RADAR’da eşleşme ve güven puanı, KAOS’ta birebir ve grup sohbetleri, sesli ve görüntülü aramalar, birlikte YouTube izleme. Duygu ile birlikte OYUN sayfasının yönetimi. | Kayıp Mektup |
| [Emir Özlütıraş](https://github.com/emirozlutiras) | KOMBO’da ekip yönetimi, duraklı görevler, haftalık sıralama ve ekip adım toplamının gösterimi. HERO X iyilik görevleri, fotoğraflı kanıtların incelenmesi ve görev takibi. Keşif Cüzdanı, puan işlemleri, ödüller, kuponlar, rozetler ve teslim takibi. | Frekans 09: Yankı Protokolü |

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
