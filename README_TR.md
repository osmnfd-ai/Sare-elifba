# Sare'nin Elif-Ba Oyunu – Android projesi

Bu proje yüklediğiniz HTML oyununu Android uygulaması içinde tam ekran WebView ile açar.
İlerleme bilgileri cihazda WebView localStorage alanında saklanır.

## APK oluşturma
1. ZIP dosyasını çıkarın.
2. Android Studio'da `SareElifBa` klasörünü **Open** ile açın.
3. Gradle eşitlemesinin bitmesini bekleyin (Android SDK 35 ve JDK 17 gerekir).
4. **Build > Build Bundle(s) / APK(s) > Build APK(s)** seçin.
5. APK, `app/build/outputs/apk/debug/app-debug.apk` konumunda oluşur.

## Not
- Mikrofon izni uygulama tarafından istenir.
- "Söyle ve Geç" modu, Android System WebView sürümünün Web Speech API konuşma tanımayı desteklemesine bağlıdır. Bu API bazı cihazlarda WebView içinde bulunmayabilir. "Gör ve Söyle" ve "Dinle ve Bul" oyun modları WebView içinde çalışacak şekilde paketlenmiştir.
- Bu klasör Android Studio kaynak projesidir; bu çalışma ortamında Android SDK/Gradle bulunmadığı için imzalanmış veya kurulabilir APK dosyası derlenemedi.
