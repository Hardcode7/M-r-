# Mırı Day — Google Play'e yükleme adımları

Bu klasör, Mırı Day web uygulamasını Android paketine çevirmek için hazır Capacitor projesidir.
`www/index.html` uygulamanın kendisidir (internete bağımlı yazı tipi çağrısı yoktur).

## 1. Gerekenler (bilgisayarında)
- Node.js 18+ ve Android Studio (içinde Android SDK ve JDK 17 gelir)
- Google Play Console geliştirici hesabı

## 2. Kurulum
```bash
npm install
npx cap add android
npm run icons        # assets/ klasöründen Android simgelerini üretir
npx cap sync android
```

## 3. Bildirim izinleri
`POST_NOTIFICATIONS` ve `SCHEDULE_EXACT_ALARM` izinleri Android manifestine eklenmiştir.
Uygulama, bildirimleri kullanırken Android'in bildirim iznini istemelidir.

## 4. Telefona kurulabilir test APK'sı
```bash
cd android
./gradlew assembleDebug
```
APK: `android/app/build/outputs/apk/debug/app-debug.apk`.
Bu debug imzalı APK test içindir; Google Play'e yüklemeyin ve kalıcı halka açık dağıtımda kullanmayın.
Telefona kopyalayıp açın; Android ayarlarında bu kaynaktan uygulama yüklemeye izin vermeniz gerekebilir.

## 5. Sürüm ve test
```bash
npm run open         # Android Studio'yu açar
```
Android Studio'da bir emülatör ya da bağlı telefonda uygulamayı çalıştır ve kontrol et:
görev işaretleme, program oluşturma, hatırlatma bildirimi (uygulama kapalıyken de), geri tuşu.

## 6. İmzalı sürüm (APK veya AAB) üret
Android Studio: Build > Generate Signed App Bundle / APK. Doğrudan dağıtım için APK,
Google Play için Android App Bundle (AAB) seç.
- Yeni bir keystore oluştur ve **bu dosyayı ve şifreyi güvenli yerde yedekle**. Kaybedersen uygulamayı güncelleyemezsin.
- Play Console'da "Play Uygulama İmzalama"yı açık bırak (önerilir).

## 7. Play Console
1. Yeni uygulama oluştur (dil: Türkçe).
2. `store/MAGAZA_METINLERI.md` içindeki metinleri gir.
3. Görselleri yükle: `store/uygulama-simgesi-512.png` (512x512), `store/one-cikan-gorsel-1024x500.png`, kendi aldığın ekran görüntüleri.
4. `privacy-policy.html` dosyasını [TARİH] ve [İLETİŞİM E-POSTASI] alanlarını doldurup bir internet adresinde yayınla (GitHub Pages vb.), adresi Play Console'a gir.
5. Veri güvenliği, içerik derecelendirmesi ve hedef kitle formlarını doldur.
6. AAB'yi önce "Dahili test" ya da "Kapalı test"e yükle. Yeni kişisel hesaplarda yayına çıkmadan önce belirli sayıda test kullanıcısıyla belirli süre kapalı test şartı olabilir; güncel koşulu Play Console'da gör.
7. İncelemeye gönder.

## Bilmen gerekenler
- Paket adı: `com.miristudio.miriday` (yayından sonra değişmez; istersen `capacitor.config.json` içinde yayınlamadan önce değiştir).
- Android bildirimleri ve geri tuşu kodu `www/index.html` içinde hazırdır; gerçek cihazda test edilmesi gerekir.
- Kuran ayetlerinin Arapça metnini mushaftan, Türkçe anlamlarını güvendiğin bir mealden doğrula; bunlar kısa özetlerdir.
- Veriler cihazda saklanır; uygulamayı kaldırırsan silinir. Ayarlardan yedek alınabilir.
