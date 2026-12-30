# CanlıÇeviri — Android Ses & Yazı Çeviri Uygulaması

Instagram Reels, YouTube veya başka herhangi bir uygulamada izlediğiniz yabancı dildeki (İngilizce, Almanca, Fransızca, İspanyolca, Rusça, Arapça, Japonca, Korece, İtalyanca, Portekizce) **sesleri anlık Türkçe altyazıya** çeviren ve ekrandaki veya yapıştırdığınız **İngilizce yazıları Türkçeye** çeviren Android (Kotlin) uygulamasıdır.

Çeviriler **Google ML Kit** ile doğrudan cihaz üzerinde (ücretsiz, API anahtarı gerektirmeden ve model indirildikten sonra internetsiz) yapılır.

---

## APK Nasıl Oluşturulur?

### Yöntem 1: Android Studio (Bilgisayar ile)
1. Bu ZIP dosyasını bir klasöre çıkartın.
2. **Android Studio**'yu açın ve **Open** diyerek `CanliCeviri` klasörünü seçin.
3. Gradle senkronizasyonunun tamamlanmasını bekleyin.
4. Üst menüden **Build → Build Bundle(s) / APK(s) → Build APK(s)** yolunu izleyin.
5. Oluşan `app-debug.apk` dosyasını telefonunuza aktarıp yükleyin.

### Yöntem 2: GitHub Actions (Bilgisayara Android Studio kurmadan)
1. [github.com](https://github.com) üzerinde yeni (private veya public) bir depo oluşturun.
2. Bu klasörün tüm içeriğini (gizli `.github` klasörü dahil) depoya yükleyin.
3. GitHub'da **Actions** sekmesine girin → **Build Android APK** → **Run workflow** deyin.
4. Yaklaşık 3–5 dakika sonra oluşan **CanliCeviri-APK** dosyasını indirip Android telefonunuza kurun.

---

## Özellikler & Kullanım

1. **Üstte Gösterilen Canlı Altyazı (Instagram / Reels / Video)**
   - Kaynak dili seçin (varsayılan: İngilizce).
   - **Diğer uygulamaların üzerinde göster**, **Mikrofon** ve **Ekran Yakalama** izinlerini verin.
   - **Canlı Altyazıyı Başlat** butonuna basın.
   - Ekranda sürüklenebilir şeffaf bir altyazı penceresi açılır. Instagram'a veya istediğiniz uygulamaya geçin; duyulan konuşmalar anlık olarak Türkçeye çevrilip üstte gösterilir.
2. **Tek Dokunuşla Ekran Yazısı Çevirisi (OCR)**
   - Altyazı penceresindeki **Yazı Oku (OCR)** ikonuna dokunduğunuzda ekrandaki İngilizce yazılar (gönderi açıklamaları, yorumlar, altyazılar) otomatik okunup Türkçeye çevrilir.
3. **Metin Çevirisi & Paylaşım Menüsü**
   - Uygulama içindeki metin kutusuna İngilizce yazı yapıştırıp çevirebilirsiniz.
   - Başka bir uygulamada metni seçip **Paylaş → CanlıÇeviri** diyerek doğrudan çevirebilirsiniz.

---

## Notlar
- İlk çeviri sırasında ilgili dilin ML Kit çeviri modeli (yaklaşık 30 MB) otomatik olarak telefona indirilir; sonrasında çevrimdışı çalışır.
- Android'in ses politikaları gereği canlı altyazı modu `SpeechRecognizer` (hoparlör/mikrofon dinleme) üzerinden tüm uygulamalarda (Instagram, Reels, YouTube dahil) sorunsuz çalışır.
- Ekran yazısı okuma (OCR) özelliği için Android 5.0+ (API 21+) ve **Ekran Yakalama** izni gerekir.
