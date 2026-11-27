# Konuk Ekip

Otel personeli için görev, oda, misafir, rezervasyon ve mesaj uygulaması (Android APK).

## Nasıl çalışır
- Uygulama: `www/` klasörü (tek sayfa web uygulaması), Capacitor ile Android'e paketlenir.
- Veriler: Google Firebase (Firestore veritabanı + kullanıcı adı/şifre girişi).
- APK: Bu depoya her gönderimde GitHub Actions APK'yı derler ve **Releases** bölümüne koyar.

## Kurulum (bir kez)
1. **Firebase projesi:** https://console.firebase.google.com → Proje ekle → "konuk-ekip" (Analytics kapalı olabilir).
2. **Veritabanı:** Derleme → Firestore Database → Veritabanı oluştur → konum `eur3 (europe)` → üretim modu.
   Kurallar sekmesine `firestore.rules` dosyasının içeriğini yapıştır → Yayınla.
3. **Giriş:** Derleme → Authentication → Başlayın → Oturum açma yöntemi → E-posta/Şifre → Etkinleştir.
4. **Bağlantı bilgileri:** Proje ayarları → Uygulamalarınız → Web (`</>`) → "Konuk Ekip" adıyla kaydet →
   gösterilen `firebaseConfig` değerlerini `www/firebase-config.js` içine yaz.
5. Değişikliği bu depoya gönder → Actions sekmesinde "APK oluştur" çalışır (5–10 dk) → Releases'ten APK'yı indir.

## İlk açılış
1. APK'yı yöneticinin telefonuna kur (Ayarlar'da "bilinmeyen kaynaklardan yüklemeye izin ver" istenebilir).
2. Giriş ekranında **"İlk kurulum: yönetici şifresini belirle"** → kullanıcı adı `yonetici`.
3. Personel → **PDF'den personel listesi yükle** → kontrol et → ekle.
4. Her personel için **Hesap aç** → çıkan kullanıcı adı/şifreyi personele ver.
5. Odalar → oda listesini yükle ya da **Otomatik oluştur** (örn. 1101'den başla).
6. APK dosyasını personele WhatsApp/Drive ile gönder.

## Bilmen gerekenler
- `android/app/konuk-release.keystore` ve `keystore.properties` uygulamanın imza anahtarıdır.
  **Depoyu gizli (private) tut ve bu dosyaları silme**; silinirse yeni sürümler eski uygulamanın üzerine kurulamaz.
- Şifresini unutan personel: Personel ekranında erişimini kapatıp yeni kullanıcı adıyla tekrar hesap aç
  (ya da Firebase → Authentication'dan şifre sıfırla).
- Firebase ücretsiz planı küçük/orta bir otel için genelde yeter. Personel sayısı çok artarsa
  Blaze (kullandıkça öde) plana geçip bütçe uyarısı kur; maliyet genelde aylık birkaç dolardır.
- Yapay zekâ özellikleri (PDF'i akıllı okuma, mesaja otomatik yanıt önerisi) bu sürümde kapalı;
  PDF'ler anahtar kelimeyle departmanlara yerleştirilir. Açmak için ayrı bir sunucu ve Anthropic API anahtarı gerekir.
