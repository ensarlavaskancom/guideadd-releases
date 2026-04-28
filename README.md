# GuideAdd Masaüstü Uygulaması

`app.guideadd.com` adresini Electron ile masaüstü uygulamasına dönüştürür.

---

## Kurulum

```bash
# 1. Bağımlılıkları yükle
npm install

# 2. Geliştirme modunda çalıştır
npm start
```

---

## .exe / .dmg Oluşturma

### Windows
```bash
npm run build:win
# → dist/GuideAdd Setup 1.0.0.exe
```

### macOS
```bash
npm run build:mac
# → dist/GuideAdd-1.0.0.dmg
```

### Linux
```bash
npm run build:linux
# → dist/GuideAdd-1.0.0.AppImage
```

---

## Otomatik Güncelleme Kurulumu

Güncelleme sistemi **GitHub Releases** üzerinden çalışır.

### 1. GitHub Repo Oluştur
- GitHub'da `guideadd-desktop-releases` adında **private** bir repo açın
- `package.json` içindeki `GITHUB_KULLANICI_ADINIZ` kısmını güncelleyin

### 2. GitHub Token
```bash
# .env dosyası oluşturun
GH_TOKEN=your_github_personal_access_token
```

### 3. Yeni Sürüm Yayınlama
```bash
# package.json'daki "version" alanını artırın (ör. 1.0.0 → 1.1.0)
npm run build:win

# dist/ içindeki şu dosyaları GitHub Release'e yükleyin:
# - GuideAdd Setup 1.1.0.exe
# - GuideAdd Setup 1.1.0.exe.blockmap
# - latest.yml
```

Kullanıcılar uygulamayı bir sonraki açışlarında otomatik güncelleme bildirimi alır.

---

## Proje Yapısı

```
guideadd-desktop/
├── main.js              ← Electron ana process
├── package.json         ← Build ayarları
├── src/
│   ├── preload.js       ← Güvenli IPC köprüsü
│   ├── splash.html      ← Açılış ekranı
│   └── update-injector.js ← Güncelleme banner'ı (web sayfasına inject edilir)
└── assets/
    ├── icon.ico         ← Windows ikonu (256x256)
    ├── icon.icns        ← macOS ikonu
    └── icon.png         ← Linux ikonu (512x512)
```

---

## İkon Dosyaları

`assets/` klasörüne şu dosyaları ekleyin:

| Dosya       | Boyut    | Platform |
|-------------|----------|----------|
| icon.ico    | 256x256  | Windows  |
| icon.icns   | 512x512  | macOS    |
| icon.png    | 512x512  | Linux    |

**Ücretsiz ikon dönüştürücü:** https://cloudconvert.com/png-to-ico

---

## Güncelleme Akışı

```
Uygulama açılır
    ↓
Splash screen gösterilir (~2 sn)
    ↓
app.guideadd.com yüklenir
    ↓
Arka planda güncelleme kontrolü (GitHub API)
    ↓
Yeni sürüm varsa → yeşil banner çıkar (üst bar)
    ↓
Kullanıcı "İndir" tıklar → progress bar gösterilir
    ↓
İndirme biter → "Yeniden Başlat" butonu
    ↓
Uygulama yeniden başlar, yeni sürüm kurulur
```
