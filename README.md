# Velum

Sakin, gizlilik odaklı ve baştan aşağı kişiselleştirilebilir bir tarayıcı. *A calm, private browser you can shape to your liking.*

**[En yeni sürümü indir / Download the latest version](https://github.com/vam0laa/velum-releases/releases/latest)** (Windows 10/11, 64 bit)

> **Beta:** hata görebilirsin. *This is a beta; expect rough edges.*

## Kurulum
1. `Velum-...-setup.exe` dosyasını indirip çalıştır.
2. Kurulum dosyası henüz kod imzalı olmadığı için Windows SmartScreen uyarır: **Daha fazla bilgi → Yine de çalıştır**.
3. Yönetici izni gerekmez. Velum yeni sürümleri kendisi indirir, imzasını doğrular ve sen kapatınca kurar.

## Bilinen sınırlar
- Site bildirimleri Windows'ta henüz gösterilmiyor.
- Bazı videolar (H.264/AAC) oynamayabilir.

## Install (English)
Run the installer. Windows SmartScreen warns because it is not code signed yet: *More info → Run anyway*. No administrator rights needed. Velum fetches newer versions itself, checks their signature and installs them when you close it.

## Third party
- [Qt](https://www.qt.io) 6.10 and Qt WebEngine, used under the LGPL 3.0 as separate libraries you may replace; source: https://download.qt.io/official_releases/qt/
- [Chromium](https://www.chromium.org), inside Qt WebEngine, BSD style and other licences (see `chrome://credits` in Velum)
- [adblock-rust](https://github.com/brave/adblock-rust) by Brave, MPL 2.0
- [OpenSSL](https://www.openssl.org), Apache 2.0
- Lettering: Google Sans Flex, VT323 and others from [Google Fonts](https://github.com/google/fonts), SIL Open Font License

Velum itself: see `LICENSE`.
