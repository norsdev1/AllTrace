# AllTrace

[English](README.md) · **Türkçe**

AllTrace, hepsi bir arada bir Windows iz görüntüleyicisidir. Tek taramayla Windows'un programlar, dosyalar ve cihazlar hakkında tuttuğu kayıtları okur (Prefetch, BAM, Amcache, ShimCache, UserAssist, SRUM, USN Journal, MFT, Jump Lists, ShellBags, tarayıcılar, olay günlükleri ve fazlası) ve yakından bakılması gerekenleri en üste koyar.

https://github.com/user-attachments/assets/39d6bdd7-646d-4700-903f-43460817b6ad

Adli inceleme ve FiveM ile diğer oyunlardaki manuel PC kontrolü (screenshare) için yapılmıştır.

made by [Nors](https://github.com/norsdev1)

## Kullanım
`AllTrace.exe` dosyasını aç ve **Taramayı başlat**'a bas. Windows yönetici izni ister, çünkü izlerin çoğu ancak bu izinle okunabilir. 64 bit Windows 10 ya da 11 yeterlidir, başka bir şey gerekmez.

- Sadece okur: hiçbir şeyi değiştirmez, silmez, yüklemez.
- İnterneti yalnızca Tools sayfası ve VirusTotal araması (sadece hash) kullanır, o da sen tıklayınca.
- Program imzalı değildir, bu yüzden Windows SmartScreen ilk açılışta uyarabilir: **Ek bilgi**, sonra **Yine de çalıştır**.

Bulgu, yakından bakmak için bir sebeptir, kanıt değildir. Güncellemeler, tweak programları ve temizleyiciler de böyle izler bırakır.

## Sayfalar
| Grup | Sayfalar |
|---|---|
| Başlangıç | **Genel Bakış**: tarama, sıralı bulgular, bilgisayar bilgileri, kopyalanabilir rapor |
| Çalıştırma | **Zaman Çizelgesi** (her şey zaman sırasıyla), **Prefetch**, **BAM**, **Amcache**, **ShimCache**, **UserAssist**, **SRUM**, **Etkinlikler**, **Yollar** (her program yolu, bütün kaynaklarıyla) |
| Dosyalar | **Journal**, **Everything** (ada göre dosya bulma), **Kurtarma** (silinmiş dosyalar, içeriği kaydedilebilir), **Jump Lists**, **ShellBags**, **İndirilenler**, **Tarayıcı Geçmişi** |
| Sistem | **Olay Günlükleri**, **PowerShell**, **Kayıt Defteri**, **Başlangıç**, **İşlemler**, **Ağ** (DNS önbelleği, bağlantılar, hosts dosyası), **Sürücüler** (şu an yüklü olanlar), **Cihazlar**, **Sysmon**, **Çökmeler** |
| Araçlar | **Tools** (elle kontrolün programlarını indirir), **Mem Filter** (bir işlemin belleğindeki metinler ya da kaydedilmiş string dosyası) |

**Bypass** düğmesi olan sayfalar izin silinip silinmediğini, değiştirilip değiştirilmediğini ya da kapatılıp kapatılmadığını da kontrol eder. Düğmedeki sayı, başarısız kontrol sayısıdır.

## Listelerde
- Filtreler kaç satıra uyduklarını gösterir ve birlikte kullanılabilir. Sıralamak için sütuna tıkla, genişletmek için kenarından sürükle.
- Arama bütün değerlere bakar; `;` birden çok kelimeyi ayırır. **Everything** ve **Kurtarma** ayrıca `ext:exe`, `path:downloads`, `after:2026-01-31` ve `*` `?` bilir.
- Ayrıntılarını görmek için satıra tıkla. Bir değere tıklayınca kopyalanır; sağdaki metni seçip Ctrl+C yapabilir ya da kopyala düğmelerini kullanabilirsin.
- Metnin üstündeki kutu içinde arar (`Enter` sonraki, `Shift+Enter` önceki); hex görünümünde kelime, iki baytlık metin ve `4D 5A` gibi baytları bulur.
- Satıra sağ tıklayınca kopyalayabilir, klasörünü açabilir, hash'ini VirusTotal'da arayabilir ya da başka sayfada bulabilirsin. **Journal**'da bir dosyanın bütün geçmişini görebilir, **Kurtarma**'da içeriği kaydedebilirsin.

| Tuş | Ne yapar |
|---|---|
| `F5` | sayfayı yeniden okur |
| `Ctrl+F` | arar |
| `Enter` | ayrıntıları açar ya da kapatır |
| `Ctrl+C` | satırı ya da seçili metni kopyalar |
| `Ctrl+B` | yan menüyü kapatır ya da açar |

## Ayarlar
- **Tema**: Koyu, Açık, Siyah, Gece, Gri. **Vurgu rengi**: dokuz renk.
- **Dil**: İngilizce ya da Türkçe; yan menünün altındaki **TR / EN** düğmeleriyle de değişir.
- **Yan menü**: hep geniş kalır ya da fare üzerine gelince açılır.
- **İndirilenleri çıkar**: Tools sayfasından inen .zip dosyalarını kendi klasörüne çıkarır.
- **Rehber**: bütün sayfaların tanıtımı ve her sayfa için kısa açıklama.

## Gizlilik
**Mem Filter** tarayıcıları, sohbet programlarını, şifre yöneticilerini ve oyunları asla okumaz. **Etkinlikler** bir şeyin kopyalandığını gösterir, ne olduğunu göstermez.
