[KURULUM.md](https://github.com/user-attachments/files/36648725/KURULUM.md)
# Doğanlar Nakliyat – Bağımsız Program Kurulumu

Bu sürüm Claude'a bağlı değildir. Veriler ve fotoğraflar sizin **Google Firebase** hesabınızda durur (ücretsiz plan yeterli, kredi kartı gerekmez).
Şoförler **hiçbir hesap açmadan** linki açıp sefer gönderir. Yönetici e-posta ve şifre ile girer.

## 1. Firebase projesi açın (bir kez, ~10 dakika)
1. https://console.firebase.google.com adresine Google hesabınızla girin.
2. **Proje ekle** → ad: `doganlar-nakliyat` → Google Analytics'i kapatabilirsiniz → **Proje oluştur**.
3. Sol menü **Build → Authentication → Başlayın**:
   - **Sign-in method** sekmesinde **Anonymous** (Anonim) → Etkinleştir → Kaydet.
   - **Email/Password** → Etkinleştir → Kaydet.
   - **Users** sekmesinde **Kullanıcı ekle** → kendi e-postanız ve güçlü bir şifre. (Yönetici hesabı budur.)
4. Sol menü **Build → Firestore Database → Veritabanı oluştur** → konum: `eur3 (europe-west)` → **Üretim modunda başlat**.
5. Firestore'da **Kurallar (Rules)** sekmesini açın, içindekileri silip `firestore.rules` dosyasının tamamını yapıştırın.
   İçindeki `yonetici@ornek.com` yerine 3. adımdaki e-postanızı yazın → **Yayınla**.
6. Sol üstte ⚙️ **Proje ayarları** → aşağıda **Uygulamalarınız** → **</>** (Web) simgesi → takma ad `web` → **Uygulamayı kaydet**.
   Ekranda `firebaseConfig = { apiKey: ..., authDomain: ..., projectId: ..., ... }` görünecek. **Bunu kopyalayıp bana gönderin.**
   (Bu bilgiler gizli şifre değildir; programın hangi projeye bağlanacağını söyler. Güvenliği 5. adımdaki kurallar sağlar.)

## 2. Programı yayınlama
`index.html` tek bir dosyadır; herhangi bir web adresinde çalışır. En kolay iki yol:
- **GitHub Pages (ücretsiz):** GitHub hesabınız varsa depoyu ben hazırlayabilirim; siz sadece onaylarsınız. Adres `https://KULLANICI.github.io/doganlar/` gibi olur.
- **Firebase Hosting (ücretsiz):** Bilgisayarınıza Firebase CLI kurulması gerekir.

Yayınladıktan sonra Firebase → Authentication → **Settings → Authorized domains** listesine sitenin adresini (ör. `KULLANICI.github.io`) ekleyin.

## 3. Kullanım
- **Şoför:** Linki açar → sefer veya sadece yakıt girer → irsaliye/fiş fotoğrafını ekler → **Gönder**. Başka hiçbir şey göremez.
- **Yönetici:** Aynı linki açar → sağ üstte **Yönetici girişi** → e-posta + şifre. Yükler, Yakıt, Şoförler, Araçlar sekmeleri açılır.
- Telefonda tarayıcı menüsünden **Ana ekrana ekle** ile uygulama gibi kullanılır. Bilgisayarda Chrome/Edge'de **Uygulamayı yükle**.

## Güvenlik notları
- Şoförler veritabanını **okuyamaz**: başkalarının seferlerini, fiyatları, carileri göremez (Firebase kuralı ile sunucu tarafında engelli).
- Linki bilen herkes kayıt **gönderebilir**; sahte kayıtlar siz **Onayla** demedikçe hesaba girmez.
- Yönetici şifrenizi kimseyle paylaşmayın. Google hesabınızda iki adımlı doğrulamayı açın.
- Ücretsiz planın günlük sınırları (50.000 okuma, 20.000 yazma, 1 GB veri) küçük bir filo için fazlasıyla yeterlidir. Fotoğraflar küçültülerek saklanır.
- Her ay sonunda Excel yedeği alın.
