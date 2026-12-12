<p align="center"><img src="logo.png" alt="FPS Kasa" width="520"></p>

# FPS Kasa

Windows için oyun ve PC optimizasyon programı (eski adı: **Donanım Testi**). Bilgisayarınızı tarar, FPS'i ve akıcılığı düşüren ayarları ve sorunlu donanımı gösterir; **tek tıkla** güvenli, kanıtlanmış ve **geri alınabilir** iyileştirmeler uygular. Placebo "tweak" yoktur.

## İndir

**[⬇ FPSKasa-Kurulum.exe (son sürüm)](https://github.com/ecrp-maker/donanim-testi/releases/latest/download/FPSKasa-Kurulum.exe)**

Tüm sürümler: [Releases](https://github.com/ecrp-maker/donanim-testi/releases)

## Gereksinimler

- Windows 10 (1809 ve üzeri) veya Windows 11, 64 bit
- Yönetici yetkisi (disk S.M.A.R.T., TPM, sürücü ve sistem ayarları için gerekir)
- Ayrıca bir şey kurmanız gerekmez; .NET programın içindedir.

## Kurulum

1. `FPSKasa-Kurulum.exe` dosyasını indirip çalıştırın.
2. Kurulum dosyası dijital olarak imzalı olmadığı için Windows **"Windows bilgisayarınızı korudu"** uyarısı gösterebilir. **Ek bilgi → Yine de çalıştır** ile devam edin.
   - Windows 11'de **Akıllı Uygulama Denetimi** açıksa imzasız programlar tamamen engellenir; bu durumda program çalıştırılamaz.
3. Kurulum sihirbazını tamamlayın. Eski "Donanım Testi" kuruluysa üzerine yüklenir; ayarlarınız ve yedekleriniz korunur.

Kaldırmak için: **Ayarlar → Uygulamalar → FPS Kasa → Kaldır**.

## Neler yapar

| Bölüm | İçerik |
|---|---|
| **Ana Sayfa** | Sistem sağlığı puanı, sistem ve bellek özeti. **Tek tıkla optimize**: Rekabetçi / Akıcı / Dengeli profili seçin; oyun ayarları (NVIDIA + Windows), RAM rahatlatma, gereksiz dosya temizliği, en hızlı DNS ve ağ kartı güç ayarı tek seferde uygulanır. Önce neyin değişeceği listelenir, her adım tek tek seçilebilir. **Tümünü geri al** her şeyi ilk hâline döndürür. Tüm taramaların bulduğu sorunlar tek listede. |
| **Oyun** | Hazır profiller, NVIDIA ayarları (G-SYNC, V-Sync, düşük gecikme, shader önbelleği vb.), oyunu etkileyen Windows ayarları, oyun içi FPS / %1 en düşük FPS / takılma ölçümü ve önce-sonra karşılaştırması, sisteminize göre rehber. |
| **Temizlik ve Hız** | RAM'in nereye gittiği, uygulama kapatma, **RAM'i rahatlat** ve otomatik rahatlatma; başlangıç programları, gereksiz dosyalar, Microsoft dışı servisler ve zamanlanmış görevler. |
| **Ağ** | Gecikme / paket kaybı teşhisi, yük altında gecikme (bufferbloat), DNS hız karşılaştırması ve otomatik en hızlı DNS (şifreli DNS dahil), ağ kartı güç ayarları. **Discord Erişimi**: Discord engelini VPN kullanmadan, oyun pingini etkilemeden aşar. |
| **Donanım ve Testler** | İşlemci, RAM, ekran kartı, diskler (S.M.A.R.T., sıcaklık, yıpranma), anakart/BIOS, TPM, ağ, Aygıt Yöneticisi, hata günlüğü; sürücü güncellemeleri, performans testi ve XMP / D.O.C.P. sonrası RAM kararlılık testi. |

## Önemli notlar

- Değiştirilen ayarların eski değerleri `%LocalAppData%\DonanimTesti` klasöründe saklanır ve program içinden geri alınabilir. **Programı kaldırmak uygulanmış ayarları geri almaz**; geri almak istediklerinizi kaldırmadan önce **Tümünü geri al** ile geri alın.
- Değişikliklerden önce Windows sistem geri yükleme noktası oluşturulmaya çalışılır.
- Program internete yalnızca sizin başlattığınız ağ testleri, DNS testleri, sürücü güncellemeleri ve onayınızla yapılan araç indirmeleri için bağlanır.

## Üçüncü taraf bileşenler

Oyun FPS ölçümü için [Intel PresentMon](https://github.com/GameTechDev/PresentMon) 2.6.0 (MIT lisansı, Copyright © 2017-2024 Intel Corporation) değiştirilmeden programla birlikte dağıtılır. Lisans metni kurulum klasöründeki `THIRD_PARTY_NOTICES.txt` dosyasındadır.

Discord Erişimi bölümü [zapret](https://github.com/bol-van/zapret) (MIT) ve [GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI) (Apache-2.0) araçlarını kullanır. Bu araçlar kurulum dosyasına **dahil değildir**; ilk kullanımda, onayınız alınarak resmi GitHub sürümlerinden indirilir ve kurulum klasöründeki `Tools\dpi` altına çıkarılır. WinDivert sürücüsü bazı antivirüslerce "riskli araç" olarak işaretlenebilir; bu durumda o klasörü antivirüs istisnalarına ekleyin.
