# Neon ve Tuz — Google Play Yayınlama Rehberi

Bu paket, oyunu Android App Bundle (`.aab`) formatında derleyip Google Play Console'a yüklemen için hazırlanmıştır.

## 1. Android Projesini Oluşturma
Bilgisayarında Node.js (v18+) ve Android Studio kurulu olmalıdır:

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

## 2. AdMob Ödüllü Reklam Kimliğini Bağlama
`www/index.html` içindeki `showRewardedAd` fonksiyonu `window.Capacitor.Plugins.AdMob` arayüzünü kullanmaya hazırdır.
Android Studio'da `android/app/src/main/AndroidManifest.xml` dosyasına kendi AdMob App ID değerini eklemeyi unutma.

## 3. İmzalı `.aab` Oluşturma
Android Studio içinde:
`Build > Generate Signed Bundle / APK > Android App Bundle` adımını izle.
Oluşturduğun `.jks` imza anahtarını (Keystore) ve şifresini mutlaka güvenli bir yerde yedekle.

## 4. Google Play Console Kontrol Listesi
- **Gizlilik Politikası:** Paketteki `privacy-policy.html` dosyasını ücretsiz olarak GitHub Pages üzerine yükleyip URL'sini Play Console'a gir.
- **Veri Güvenliği Formu:** AdMob kullanıyorsan reklam kimliği (Device or other IDs) toplandığını işaretle.
- **Mağaza Görselleri:** 512x512 px uygulama ikonu, 1024x500 px özellik grafiği ve en az 2 ekran görüntüsü yükle.
- **Kapalı Test (Yeni Kişisel Hesaplar):** En az 12 test kullanıcısının 14 gün boyunca kesintisiz katılımını tamamladıktan sonra Üretim (Production) erişimine başvur.
