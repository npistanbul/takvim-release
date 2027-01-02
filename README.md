<p align="center">
  <img src="gorseller/ikon.png" width="128" alt="NP Takvim ikonu">
</p>

<h1 align="center">NP Takvim</h1>

<p align="center">
  Masa takviminin dijital hâli: masaüstünüzde duran, her ay yeni bir görsel ve sözle açılan,<br>
  Outlook takviminize bağlı küçük bir uygulama.
</p>

<p align="center">
  <a href="https://github.com/npistanbul/takvim-release/releases/latest"><b>Son sürümü indir</b></a>
  &nbsp;·&nbsp;
  <a href="NP-Takvim-Kullanim-Kilavuzu.pdf"><b>Kullanım kılavuzu (PDF)</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/npistanbul/takvim-release/releases">Tüm sürümler ve sürüm notları</a>
</p>

<p align="center">
  <img src="gorseller/ay-gorunumu.png" width="380" alt="NP Takvim ay görünümü: üstte ayın görseli ve sözü, altında takvim ve günün etkinlikleri">
  &nbsp;&nbsp;
  <img src="gorseller/kucuk-boy.png" width="380" alt="NP Takvim küçük boy: günün tarihi ve sıradaki etkinlik">
</p>

## Neler yapar?

- **Takviminiz hep gözünüzün önünde.** Masaüstünde, diğer pencerelerin arkasında durur; açıp kapatmanız gerekmez.
- **Outlook / Office 365 ile iki yönlü çalışır.** Toplantılarınız burada görünür; buradan eklediğiniz, değiştirdiğiniz ya da sildiğiniz etkinlik Outlook'a da yansır.
- **Toplantı başlamadan haber verir.** Ekranın köşesinde küçük bir hatırlatma çıkar; kapatabilir ya da beş dakika erteleyebilirsiniz.
- **Yazarak etkinlik eklenir.** "Yarın 14:00 demo" ya da "cuma tüm gün eğitim" yazmanız yeterli.
- **Müsait olmadığınız günleri kapatırsınız.** Güne çift tıklayın; gün taralı görünür ve Outlook'a "Müsait değil" olarak yazılır.
- **İstediğiniz boyda durur.** Pencereyi büyüttükçe ay ya da hafta görünümü, küçülttükçe yalnızca bugün ve sıradaki etkinlik görünür.
- **Her ay yeni bir sayfa.** Basılı masa takvimindeki gibi her ayın kendi görseli, sözü ve rengi vardır.
- **Kendini günceller.** Yeni sürüm çıktığında takvimde bir "Güncelle" düğmesi belirir.

## Kurulum

Ekran görüntülü anlatım için [kullanım kılavuzuna](NP-Takvim-Kullanim-Kilavuzu.pdf) bakabilirsiniz.

[Son sürüm sayfasından](https://github.com/npistanbul/takvim-release/releases/latest) bilgisayarınıza uygun dosyayı indirin.

| Bilgisayarınız | İndireceğiniz dosya |
|---|---|
| **Windows** 10 / 11 | `NPTakvim-…-windows-setup.exe` |
| **Mac** (Intel ve Apple Silicon) | `NPTakvim-…-macos.dmg` |

Sayfadaki `guncelleme-…` ve `latest.json` dosyaları otomatik güncelleme içindir; indirmenize gerek yok.

### Windows

1. İndirdiğiniz `.exe` dosyasını açın.
2. "Windows kişisel bilgisayarınızı korudu" uyarısı çıkarsa **Ek bilgi** > **Yine de çalıştır**'a basın.
3. Windows yönetici izni isterse onaylayın. Yönetici değilseniz kurulumu bilgi işlem biriminizden isteyin.
4. Kurulum adımlarını tamamlayın.

Uygulama bilgisayara bir kez kurulur, o bilgisayarı kullanan herkesin masaüstünde simgesi olur. Takvim ve ayarlar her kullanıcının kendisine özeldir.

**Toplu kurulum (BT ekipleri için):** `NPTakvim-…-windows-setup.exe /S /AUTOSTART=1` sessizce kurar ve takvimi oturum açılınca başlatır. Sessiz kurulumda "Güncelle" düğmesi kapalıdır; açık kalması için `/INAPPUPDATE=1` ekleyin.

### Mac

1. İndirdiğiniz `.dmg` dosyasını açın.
2. Açılan pencerede **NP Takvim**'i **Applications** klasörüne sürükleyin.
3. Uygulamayı ilk açışınızda engellenirse **Sistem Ayarları** > **Gizlilik ve Güvenlik** bölümünün altındaki **Yine de Aç**'a basın.

> Bu uyarılar, uygulama henüz Microsoft ve Apple tarafından imzalanmadığı için çıkar. Yalnızca ilk kurulumda görünür; güncellemelerde tekrarlanmaz. Windows, güncellemede de yönetici izni ister.

Takviminizi bağladıktan sonra ve güncellemelerde macOS, "anahtar zinciri" için birkaç kez Mac şifrenizi isteyebilir. Şifrenizi yazıp **Her Zaman İzin Ver**'e (Always Allow) basın.

## Takviminizi bağlama

1. Takvimin sağ üstündeki dişli simgesine basıp **Ayarlar**'ı açın.
2. **Takvim ekle** > **Office 365 / Outlook**'u seçin.
3. Tarayıcıda açılan Microsoft giriş sayfasında kurum hesabınızla oturum açın.
4. Görmek istediğiniz takvimleri seçin.

Şifreniz uygulamaya yazılmaz; girişi Microsoft'un kendi sayfasında yaparsınız. Office 365 bağlantısı şimdilik yalnızca NPİstanbul kurum hesaplarıyla (`@npistanbul.com`, `@uskudar.edu.tr`) çalışır. Başka takvimler ICS adresiyle salt okunur olarak eklenebilir.

## Güncelleme

Uygulama yeni sürümleri kendisi denetler. Yeni sürüm çıktığında takvimde **"Yeni sürüm hazır · Güncelle"** düğmesi görünür; bastığınızda yeni sürüm indirilir, kurulur ve uygulama yeniden açılır. Bilgisayarınıza uygulamayı bilgi işlem kurduysa bu düğme çıkmayabilir; yeni sürümü de onlar kurar. Kurulu sürümü **Ayarlar** sayfasının en altında görebilirsiniz.

Her sürümde nelerin değiştiği [sürümler sayfasında](https://github.com/npistanbul/takvim-release/releases) yazar.

## İletişim

NPİstanbul Hastanesi Bilgi Teknolojileri Departmanı<br>
Sorun bildirmek ve öneride bulunmak için: [btdestek@npistanbul.com](mailto:btdestek@npistanbul.com)
