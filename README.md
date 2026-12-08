<img width="2576" height="764" alt="wordmark" src="https://github.com/user-attachments/assets/5783c91f-4bfb-4be7-8e28-b7524a9fa314" />
# Flow by TheTwelfth

Abone olduğun kanalların izlemediğin videolarını tek ekranda toplayan, tek tıkla "Sonra İzle"ye kaydeden
ve Gemini ile özetleyen kişisel bir Windows uygulaması. **Şu an kapalı beta.**

## İndir

[**Releases**](../../releases/latest) sayfasından en yeni `YouTubeFlow.exe`'yi indir. Kurulum yok; çift tıklaman yeterli.
İlk açılışta masaüstüne ve Başlat menüsüne kısayol eklenir.

### "Windows bilgisayarınızı korudu" uyarısı
Uygulama imzalı olmadığı için Windows SmartScreen bu uyarıyı gösterebilir:
**Ek bilgi → Yine de çalıştır**.

## İlk kurulum (bir kerelik, ~5 dk)

Uygulama açılınca bir sihirbaz seni adım adım götürür:

1. **Google projesi:** Google Cloud'da ücretsiz bir proje açıp YouTube Data API'yi etkinleştirirsin ve
   bir "Masaüstü uygulaması" istemci dosyası (JSON) indirip uygulamaya sürüklersin.
2. **Gemini anahtarı:** Google AI Studio'dan ücretsiz bir API anahtarı alıp yapıştırırsın.
3. **YouTube girişi:** Google hesabınla giriş yapıp izin verirsin.

Hiçbir yerde kart bilgisi gerekmez. Bütün veriler senin bilgisayarında kalır
(`Belgeler\YouTube Flow`, Belgeler OneDrive'a bağlıysa `C:\Users\<adın>\YouTube Flow`).

## Sorun mu var?
Uygulamadaki **Hata bildir** düğmesi teşhis bilgisini (anahtarlar gizlenmiş hâlde) kopyalar; mesajınla birlikte gönder.

## Kaldırma
Ayarlar → **Kaldır**. İstersen verilerini de siler. YouTube'daki oynatma listen silinmez;
verdiğin erişimi myaccount.google.com/permissions adresinden kaldırabilirsin.
