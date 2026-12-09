# buddX · Yüzünü kaydet (çalışan prototip)

Figma'daki "Profil – Yüzlerin" ve "Yüz kaydet" ekranlarının birebir kodlanmış hâli.
Gerçek ön kamerayla 3 sn kayıt alır, **arka planı her karede kaldırır** ve sonucu
döngüyle oynayan **hareketli profil fotoğrafı** olarak saklar.

## Çalıştırma

Kamera ve model dosyaları yüzünden sayfa bir web sunucusu üzerinden açılmalı
(dosyaya çift tıklayınca çalışmaz).

```bash
cd yuz-kaydet
python3 -m http.server 8080      # ya da: npx serve .
```

Tarayıcıda `http://localhost:8080` adresini aç. Telefonda denemek için sayfanın
**https** üzerinden yayınlanması gerekir (kamera izni sadece https / localhost'ta verilir):
klasörü olduğu gibi Netlify, Vercel, GitHub Pages gibi bir statik hostinge koymak yeterli.

## Klasör yapısı

```
index.html                       → tüm ekranlar, stil ve kod (tek dosya)
vendor/selfie_segmentation/      → Google MediaPipe Selfie Segmentation (model + wasm, yerel kopya)
```

İnternete bağımlılık yok; yalnızca Inter fontu Google Fonts'tan gelir (yoksa sistem fontu kullanılır).

## Akış

1. **Yüzlerin** – seçili yüz kare (profil detayı) ve yuvarlak (harita/aktivite) önizlenir,
   kayıtlı yüzler listelenir (en fazla 6). Dokun: seç · basılı tut: sil · +: yeni yüz.
2. **Nasıl poz verilir** – sadece ilk kayıtta gösterilir (Buddy animasyonu).
3. **Hizala** – yüz ovale girene kadar Buddy yönlendirir: "Biraz yaklaş", "Biraz uzaklaş",
   "Biraz sağa/sola kay", "Seni göremiyorum". 6 sn algılanmazsa "Kaydı elle başlat" çıkar.
4. **Geri sayım** – yüz 0,6 sn sabit kalınca 3-2-1. Yüz çıkarsa geri sayım iptal olur.
5. **Kayıt** – 3 sn, 12 fps (36 kare). Arka plan canlı olarak kaldırılır ve buddX zemini üstünde gösterilir.
6. **Hazır** – "Kullan" kaydeder ve profil fotoğrafı yapar, "Tekrar çek" yeniden kayda döner.
   "Videoyu indir (WebM)" sonucu buddX zeminiyle video olarak indirir.

## Nasıl çalışıyor

| Adım | Ne yapılıyor |
|---|---|
| Kamera | `getUserMedia({facingMode:'user'})`, ekranda aynalı gösterim |
| Arka plan kaldırma | MediaPipe Selfie Segmentation her karede kişi maskesi üretir |
| Yüz algılama | Maskenin oval içindeki doluluk oranı + baş bölgesinin yatay merkezi |
| Sticker | Maske → kişi kesilir, etrafına 6 px beyaz kenar çizilir (kare 360×388, 393:423 oranı) |
| Kayıt | Kareler şeffaf arka planlı tutulur, "Kullan"da WebP olarak IndexedDB'ye yazılır |
| Oynatma | Kareler ileri-geri (boomerang) 12 fps döngüyle, buddX gradient zemini üstünde |
| Yuvarlak görünüm | Aynı karenin ortasından kare kırpılıp daireye çizilir |

Ayarlar `index.html` içinde: `FPS = 12`, kayıt süresi `3000` ms, `MAXF = 6` (en fazla yüz),
yüz algılama eşiği `m.inside > .58`.

## Uygulamaya taşırken (iOS / Android)

- **iOS:** `AVCaptureSession` (ön kamera) + `VNGeneratePersonSegmentationRequest`
  (Vision, `qualityLevel = .balanced`). Kareler `AVAssetWriter` ile **HEVC + alfa** (`.mov`)
  olarak kaydedilip profil sayfasında `AVPlayerLooper` ile döngüyle oynatılabilir.
- **Android:** CameraX + **ML Kit Selfie Segmentation** (`STREAM_MODE`). Çıktı
  WebM (VP9 + alfa) ya da kare dizisi olarak saklanabilir.
- **Sunucu:** Yüklenen yüzün ilk karesi normal profil fotoğrafı (kare + yuvarlak kırpım)
  olarak da kaydedilmeli; harita, liste ve bildirimlerde bu sabit kare gösterilir,
  sadece profil detayında hareketli versiyon oynar.
