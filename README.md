# Donanım Testi

Windows için donanım test, teşhis ve iyileştirme programı. Bilgisayarın bileşenlerini tarar, sorunlu veya risk taşıyan donanımı işaretler, güncelleme notları ve performans raporu verir; ardından güvenli ve geri alınabilir iyileştirmeler sunar.

## İndir

**[⬇ DonanimTesti-Kurulum.exe (son sürüm)](https://github.com/ecrp-maker/donanim-testi/releases/latest/download/DonanimTesti-Kurulum.exe)**

Tüm sürümler: [Releases](https://github.com/ecrp-maker/donanim-testi/releases)

## Gereksinimler

- Windows 10 (1809 ve üzeri) veya Windows 11, 64 bit
- Yönetici yetkisi (program her açılışta yönetici olarak başlar: disk S.M.A.R.T., TPM ve sistem ayarları için gerekir)
- Ayrıca bir şey kurmanız gerekmez; .NET programın içindedir.

## Kurulum

1. `DonanimTesti-Kurulum.exe` dosyasını indirip çalıştırın.
2. Kurulum dosyası dijital olarak imzalı olmadığı için Windows **"Windows bilgisayarınızı korudu"** uyarısı gösterebilir. **Ek bilgi → Yine de çalıştır** ile devam edin.
3. Kurulum sihirbazını tamamlayın. Program Başlat menüsüne (isteğe bağlı olarak masaüstüne) eklenir.

Kaldırmak için: **Ayarlar → Uygulamalar → Donanım Testi → Kaldır**.

## Neler yapar

| Sekme | İçerik |
|---|---|
| **Özet / Bileşenler** | İşlemci, RAM, ekran kartı, diskler (S.M.A.R.T., sıcaklık, yıpranma), anakart/BIOS, TPM, batarya, ağ, Aygıt Yöneticisi, son 30 günün hata günlüğü (WHEA, ani kapanma, mavi ekran, disk hataları). Sorunlu bileşenler renkle işaretlenir; düğmeyle ilgili ayar sayfası açılır. |
| **Güncelleme Notları** | Sürücü, BIOS, SSD firmware ve Windows Update durumu; eski sürücüleri Windows Update üzerinden tek tuşla güncelleme. |
| **Performans Raporu** | İşlemci (tek/çok çekirdek, yük altında ısıl kararlılık), bellek bant genişliği ve gecikmesi, disk hızı. |
| **İyileştirme** | Başlangıç programları, gereksiz dosya temizliği, sistem ayarları, Microsoft dışı servisler ve zamanlanmış görevler. Her değişiklik geri alınabilir. |
| **Ağ** | Gecikme / paket kaybı teşhisi, yük altında gecikme (bufferbloat), DNS hız karşılaştırması ve otomatik en hızlı DNS (şifreli DNS dahil), ağ kartı güç ayarları. |
| **Ağ → Discord Erişimi** | Discord engelini VPN kullanmadan, oyun pingini etkilemeden aşar. Bilgisayardaki VPN'leri (Cloudflare WARP vb.), eski GoodbyeDPI / zapret kurulumlarını ve kalıntılarını bulup temizler; ardından birden fazla yöntemi sırayla deneyip çalışanı kurar. Ping karşılaştırma testi içerir. |
| **Oyun Performansı** | Oyun hazırlık kontrolü ve oyun içi FPS / %1 en düşük FPS / takılma (frametime) ölçümü, önce-sonra karşılaştırması. |
| **RAM Testi** | XMP / D.O.C.P. sonrası bellek kararlılık testi. |

## Önemli notlar

- Değiştirilen ayarların eski değerleri `%LocalAppData%\DonanimTesti` klasöründe saklanır ve program içinden geri alınabilir. **Programı kaldırmak uygulanmış ayarları geri almaz**; geri almak istediklerinizi kaldırmadan önce program içinden geri alın.
- Program internete yalnızca sizin başlattığınız ağ testleri, DNS testleri ve sürücü güncellemeleri için bağlanır.
- Sürücü kurulumu ve sistem ayarı değişikliklerinden önce Windows sistem geri yükleme noktası oluşturulmaya çalışılır.

## Üçüncü taraf bileşenler

Oyun FPS ölçümü için [Intel PresentMon](https://github.com/GameTechDev/PresentMon) 2.6.0 (MIT lisansı, Copyright © 2017-2024 Intel Corporation) değiştirilmeden programla birlikte dağıtılır. Lisans metni kurulum klasöründeki `THIRD_PARTY_NOTICES.txt` dosyasındadır.

Discord Erişimi bölümü [zapret](https://github.com/bol-van/zapret) (MIT) ve [GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI) (Apache-2.0) araçlarını kullanır. Bu araçlar kurulum dosyasına **dahil değildir**; ilk kullanımda, onayınız alınarak resmi GitHub sürümlerinden indirilir ve kurulum klasöründeki `Tools\dpi` altına çıkarılır. WinDivert sürücüsü bazı antivirüslerce "riskli araç" olarak işaretlenebilir; bu durumda o klasörü antivirüs istisnalarına ekleyin.
