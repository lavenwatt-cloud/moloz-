# MOLOZ — Kurulum ve Yayınlama Rehberi

## Dosya yapısı
```
site/
├── index.html          → ana sayfa
├── style.css           → ortak tasarım (renkler, fontlar, tehlike şeridi)
├── games/
│   └── kule-yikim.html → ilk oyun (tek dosya, bağımsız çalışır)
└── README.md
```

## GitHub Pages'e yükleme (5 dakika, tamamen ücretsiz)

1. GitHub'da yeni bir repo oluştur. İsmi önemli değil ama sonradan
   `kullaniciadi.github.io` gibi bir adres istiyorsan repo adını
   tam olarak `kullaniciadi.github.io` yap (kendi kullanıcı adınla).
   İstersen sadece `moloz` gibi normal bir isim de verebilirsin,
   adres o zaman `kullaniciadi.github.io/moloz` olur.

2. Bu `site` klasörünün İÇİNDEKİ dosyaları (index.html, style.css,
   games/ klasörü) reponun **kök dizinine** yükle. En kolay yol:
   - GitHub'da repo sayfasında "Add file" → "Upload files"
   - Bu üç öğeyi (index.html, style.css, games klasörü) sürükle-bırak yap
   - "Commit changes" de

3. Repo ayarlarına git: **Settings → Pages**
   - "Source" kısmından `Deploy from a branch` seç
   - Branch: `main`, klasör: `/ (root)` seç → Save

4. 1-2 dakika bekle, sayfanın en üstünde site adresin belirecek
   (örn. `https://kullaniciadi.github.io/moloz/`).

## Yeni oyun eklemek istediğinde
- `games/` içine yeni bir `.html` dosyası daha ekliyoruz
- `index.html` içindeki "YAPIM AŞAMASINDA" kartlarından birini
  gerçek oyuna çeviriyoruz (kule-yikim.html kartına bak, aynı yapı)

## Yerelde test etmek için
Dosyaları klasörden çift tıklayarak tarayıcıda açman yeterli — sunucuya
gerek yok, hepsi saf HTML/CSS/JS.
