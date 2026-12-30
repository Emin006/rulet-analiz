RULET ANALİZ - ANDROID APK PROJESİ

Bu proje, mevcut Rulet Analiz HTML uygulamasını Android WebView içinde çalıştırır.
Kayıtlar WebView DOM Storage (localStorage) içinde cihazda tutulur.
İnternet izni eklenmemiştir; uygulama çevrimdışı açılır. HTML içindeki harici rulet sitesi bağlantısı, kullanıcı dokunursa tarayıcıya yönlendirilir.

APK oluşturma (yalnızca Android telefonla):
1. GitHub hesabı açın/giriş yapın: https://github.com
2. Yeni, Public veya Private bir repository oluşturun (ör. rulet-analiz).
3. Bu ZIP'i telefonda çıkarın. İçindeki tüm dosya ve klasörleri repository'nin ana dizinine yükleyin. .github klasörünün de yüklendiğinden emin olun.
4. GitHub repository > Actions sekmesine girin.
5. "Build Android APK" iş akışını seçip "Run workflow" düğmesine dokunun.
6. İşlem tamamlanınca ilgili çalışmanın altındaki Artifacts bölümünden "rulet-analiz-apk" dosyasını indirin.
7. ZIP içinden app-debug.apk dosyasını çıkarıp Android'e kurun. Android sorarsa yalnızca güvendiğiniz kaynaktan indirdiğiniz APK için bu kuruluma izin verin.

Not: Bu bir debug APK'dır; telefonda test/kişisel kullanım içindir. Play Store yayını için imzalı release APK/AAB ve ayrı imzalama ayarları gerekir.
