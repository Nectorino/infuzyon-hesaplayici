# Harf Çemberi

Pasaparola tarzı Türkçe harf-kelime oyunu. Bulut oturumunda ("Bu pc nasıl sence") yapıldı, buraya aktarıldı.

Yayındaki sürüm: https://claude.ai/artifact/N3fYa9ZSYtSy8fSAJBDxaC

## Dosyalar

| Yol | İçerik |
|---|---|
| `index.html` | Oyunun tamamı: kategori seçimi, harf çemberi, soru kartı, sonuç ekranı |
| `data/questions.json` | 3.640 soru (13 kategori × 28 harf × 10 soru); oyun bunu `fetch` ile yükler |
| `data/<kategori>.txt` | Aynı sorular, düzenlemesi kolay metin hâlinde |
| `img/<kategori>.svg` | 14 kategori kartı illüstrasyonu (karisik dahil) |
| `concepts/` | Yeni harf çemberi için 3 tasarım konsepti (HTML demo + ekran görüntüsü) |

Soru satırı biçimi: `HARF|tip|soru|cevap1/cevap2/...` (tip `b` = o harfle başlar, `i` = o harfi içerir). Harf sırası: A B C Ç D E F G H I İ J K L M N O Ö P R S Ş T U Ü V Y Z (Ğ yok). `questions.json`, `.txt` dosyalarından üretilir: her anahtar bir kategori, değeri o kategorinin `.txt` içeriği.

Kategori anahtarları: genel, tr, tek, sin, spor, cog, yemek, muzik, bilim, jp, tarih, saglik, unlu.

## Yerelde çalıştırma

`fetch` yüzünden dosyayı çift tıklayarak açmak yerine bir sunucuyla aç:

```
cd harf-cemberi
python -m http.server 8000
```

Sonra tarayıcıda http://localhost:8000

## Nerede kaldık

Kullanıcı harf çemberinin daha farklı ve yaratıcı olmasını istedi. `concepts/` içindeki üç seçenek hazırlandı, seçim bekleniyor:

1. `plak.html`: Dönen kadran. İbre üstte sabit, harf diski her harfte dönüp sıradakini tepeye getirir.
2. `dolap.html`: Dönme dolap. Her harf bir kabinde, sıradaki kabin ışıklanır.
3. `cini.html`: İznik çinisi rozet. Harfler çini karolarında, süre dış bordürde dolar.

Seçilen konsept, `index.html` içindeki `decorate`/`buildRing` fonksiyonları ve `.ring`/`.tok` CSS'i yerine uygulanacak. Oyunun durum renkleri: doğru #18c473, yanlış #ff3d5e, pas #ffc83a, sıradaki #ff5a4e.
