# İade Analizi (Power BI)

**İş sorusu:** Hangi bölge ve ürün daha çok geri dönüyor, ve neden?

![Power BI paneli](gorsel/panel.png)

## Sonuç (Ocak–Ekim 2026, geçen yılın aynı dönemine göre)

- **İade oranı %0,88'den %1,41'e çıktı**, iade tutarı neredeyse ikiye katlandı (+%94, 957 bin TL).
- **Kalite sorunu:** Artışın kaynağı Döküm Parçalar (iade oranı %0,7 → %3,0). Aylık grafikte döküm iadeleri **Mayıs 2026'dan itibaren** sıçrıyor, neden "Ölçü Dışı": 2026 iade tutarının %54'ü bu tek nedenden. Mayıs'ta dökümde bir şey değişmiş (kalıp, tedarikçi, ayar); bakılacak yer kalite ve üretim.
- **Lojistik sorunu:** Güneydoğu (%4,2) ve Doğu Anadolu (%2,8) her yıl en yüksek iade oranında; ısı tablosunda sorun Profil (%8,1) ve Sac Parçalar'da toplanıyor, neden "Nakliye Hasarı". Ürün kalitesi değil; uzak mesafe, ambalaj ve taşıma.
- İki sorun, iki ayrı departman: biri kaliteye, biri sevkiyata gider.

## Neden adetle değil tutarla?

Ürünlerin birimleri farklı (100'lü cıvata paketi ile 6 metrelik profil aynı "1 adet" değil). Adetleri toplamak yanıltır; iade oranı **iade tutarı / ciro** olarak ölçüldü.

## Nasıl yapıldı

**Veri.** İade fişi dökümü (`Veri/Iadeler.csv`, 582 satır) ve [Satış Performans Paneli](https://github.com/aliberkkirak/kirak-satis-paneli)'nin temizlenmiş satış modeli.

**Power Query.** İade dökümü de kirliydi:
- Mayıs 2026'dan sonra yeni ERP modülü iade adedini **eksi** yazıyor → mutlak değer.
- Neden yazımları dağınık ("nakliye hasarı", "NAKLİYE HASARI", "Olcu disi") → kırp, Türkçe büyük harf düzeni, değerleri birleştir.
- İade fişinde fiyat yok → satış tablosuyla **iki anahtar** (SiparisNo + UrunKodu) üzerinden birleştirildi, iade tutarı = adet × fiyat × (1 − iskonto).

**Model.** `Iadeler` tablosu Takvim (iade tarihi), Urunler ve Musteriler'e bire-çok ilişkiyle bağlı; ciro aynı modeldeki `Satislar`'dan.

**DAX.**

```DAX
İade Tutarı   = SUM ( Iadeler[IadeTutari] )
İade Oranı    = DIVIDE ( [İade Tutarı], [Ciro] )
İade Oranı GY = CALCULATE ( [İade Oranı], SAMEPERIODLASTYEAR ( Takvim[Date] ) )
Baskın Neden  = MAXX ( TOPN ( 1, ADDCOLUMNS ( VALUES ( Iadeler[Neden] ), "@t", [İade Tutarı] ), [@t], DESC ), Iadeler[Neden] )
```

Sağdaki yorum kartları (en sorunlu kategori, bölge, baskın neden) seçilen yıla göre kendi hesaplanıyor.

**Kim ne yaptı.** İş sorusunu, ölçüyü (tutar bazlı oran) ve bulguların iş yorumunu ben belirledim. Panel (Power Query adımları, ölçüler, görsel düzen) yapay zekâ desteğiyle kuruldu.

## Açmak için

1. Power BI Desktop (PBIP biçimi açık olmalı: Seçenekler → Önizleme özellikleri).
2. `Veri` klasörünü `C:\KirakCV\Veri` konumuna kopyalayın ya da Power Query'de veri kaynağı yolunu değiştirin.
3. `Kırak İade Analizi.pbip` dosyasını açıp Yenile.

> Kırak Metal kurgusal bir imalat şirketidir; veri eğitim amacıyla üretilmiştir.
