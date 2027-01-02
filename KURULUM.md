# Kart Defteri Binder: Firebase kurulumu

Bu rehber, Kart Defteri'ni Firebase üzerinde yayınlamak içindir. Bu sürümde giriş Google hesabıyla yapılır, kartlar Cloud Firestore'da saklanır ve site `https://kart-3d15a.web.app` adresinde açılır. Sayfayı açmak için Claude hesabı gerekmez.

claude.ai artifact sürümü bundan etkilenmez. Aynı `index.html` claude.ai'da açılınca claude.ai'nin veritabanını, Firebase sitesinde açılınca Firebase'i kullanır.

Ücretsiz Spark planı yeterlidir: kredi kartı gerekmez, Firestore'da 1 GB alan vardır.

## 1. Projeyi oluştur

1. https://console.firebase.google.com adresine git ve **Proje oluştur**'a bas.
2. Bir ad ver, örneğin `kart-defteri`. Google Analytics'i kapatabilirsin.

## 2. Google ile girişi aç

1. Sol menüde **Derleme › Authentication › Başlayın**'a bas.
2. **Oturum açma yöntemi** sekmesinde **Google**'ı seç ve **Etkinleştir**'i aç.
3. Destek e-postası olarak kendi adresini seç ve **Kaydet**'e bas.

## 3. Veritabanını oluştur

1. Sol menüde **Derleme › Firestore Database › Veritabanı oluştur**'a bas.
2. Konum olarak Avrupa'yı seç (`eur3` veya `europe-west`).
3. **Üretim modunda başlat**'ı seç. Güvenlik kuralları dördüncü bölümdeki yayınlama adımında depodaki `firestore.rules` dosyasından yüklenir. Bu kurallarla her kullanıcı yalnızca kendi kartlarını görebilir.

## 4. Web uygulamasını ekle

1. **Proje ayarları** (dişli simgesi) › **Genel** sayfasında aşağı in.
2. **Uygulamalarınız** bölümünde web simgesine (`</>`) bas.
3. Bir takma ad ver ve **Bu uygulama için Firebase Hosting'i de ayarla** kutusunu işaretle.
4. Ekranda bir `firebaseConfig = { apiKey: ..., authDomain: ..., projectId: ..., ... }` bloğu çıkar. Bu bloğu Claude'a gönder ya da `index.html` içindeki `const FIREBASE_CONFIG=null;` satırına kendin yapıştır:

   ```js
   const FIREBASE_CONFIG={apiKey:"...",authDomain:"kart-defteri.firebaseapp.com",projectId:"kart-defteri",storageBucket:"...",messagingSenderId:"...",appId:"..."};
   ```

   Bu bilgiler gizli değildir. Her Firebase web sitesinde herkese açık durur; verileri koruyan şey güvenlik kurallarıdır.

## 5. Yayınla

Bilgisayarında [Node.js](https://nodejs.org) kurulu olmalı. Sonra deponun klasöründe şu komutları sırayla çalıştır.

Firebase komut satırı aracını kur:

```bash
npm install -g firebase-tools
```

Google hesabınla giriş yap:

```bash
firebase login
```

Bu klasör `.firebaserc` dosyası sayesinde `kart-3d15a` projesine zaten bağlı.

Siteyi ve güvenlik kurallarını yükle:

```bash
firebase deploy
```

İş bitince komut sitenin adresini yazar: `https://kart-3d15a.web.app`.

## Sonra

- **iPhone'da uygulama gibi kullanmak:** Siteyi Safari'de aç, Paylaş düğmesine (kare ve yukarı ok) bas, **Ana Ekrana Ekle**'yi seç. Android'de Chrome menüsünden **Ana ekrana ekle**.

- **Güncelleme:** `index.html` değiştikçe `firebase deploy`'u yeniden çalıştırman yeterli.
- **Kendi alan adın:** Hosting'e kendi alan adını eklersen, onu **Authentication › Ayarlar › Yetkili alan adları** listesine de eklemelisin. Yoksa Google ile giriş çalışmaz. `web.app` ve `firebaseapp.com` adresleri bu listede zaten vardır.
- **Yapay zekâ:** Firebase sitesinde 📷 Kart Okut ve 🤖 Kart Asistanı Google Gemini ile çalışır. Her kullanıcı kendi Gemini API anahtarını ⚙️ Ayarlar'dan girer.
- **Taşıma:** claude.ai sürümündeki kartları Firebase'e taşımak için orada **Yedekle**'ye bas, sonra Firebase sitesinde **İçe Aktar** ile aynı dosyayı yükle.
