# Rulet Analiz Android

Android WebView uygulama kabuğu ve cihazda localStorage kullanan çevrimdışı analiz arayüzü.

## APK üretimi (GitHub Actions)
1. Bu klasörün içeriğini GitHub deposunun kök dizinine yükleyin.
2. `Actions` sekmesine girip `Android APK Build` iş akışını açın.
3. `Run workflow` seçin. `push` ile de otomatik çalışır.
4. Tamamlanınca iş çalışmasının altındaki `Artifacts` bölümünden `Rulet-Analiz-APK` dosyasını indirin.
5. ZIP'i Android telefonda açın; içindeki `app-debug.apk` dosyasına dokunup kurun. Android bilinmeyen uygulama izni sorabilir.

## Teknik not
- Minimum Android 6.0 (API 23), hedef API 35, Java 17.
- Sayı kayıtları WebView localStorage alanında cihazda tutulur.
- Rulet sitesi bağlantısı için internet gerekir; kayıt/analiz ekranı yerel dosyadan çalışır.
- Bu uygulama geçmiş eşleşmeleri listeler; rulet sonucunu tahmin etmez.
