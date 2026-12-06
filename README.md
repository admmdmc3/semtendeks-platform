# SemtEndeks — Türkiye Bölgesel Kira Endeksi & Adil Kira Değerleme Platformu

**Canlı Platform:** [https://www.semtendeks.com.tr](https://www.semtendeks.com.tr)

**SemtEndeks**, Türkiye'nin 30 büyükşehrinde konut kiralama sürecini tahmine değil istatistiksel verilere dayandırmak amacıyla geliştirilmiş bağımsız bir bölgesel kira analizi, mahalle radarı ve makine öğrenmesi tabanlı değerleme platformudur.

> **Not:** Canlı uygulamanın üretim kaynak kodu ve veri işleme hatları güvenlik ve ticari ürün bütünlüğü nedeniyle özel (private) depoda tutulmaktadır. Bu depo; platformun teknik mimarisini, istatistiksel metodolojisini ve ürün dokümantasyonunu paylaşmak amacıyla oluşturulmuştur.

---

## Öne Çıkan Özellikler

- **30 Büyükşehir & İlçe/Mahalle Endeksleri:** Medyan kira, m² birim fiyatı, piyasa yoğunluk bandı ve oda tipi bazlı kırılımlar.
- **Adil Kira Hesaplayıcı (CatBoost + CQR):** Konum, m², bina yaşı, kat ve mekansal özellikleri kullanarak nokta tahmininin ötesinde **%70 kapsama kalibrasyonlu (Conformalized Quantile Regression)** şeffaf kira aralığı üretimi.
- **Mahalle Radarı:** Şehir, ilçe, oda tipi ve bütçe filtreleriyle ilçe ortalamasına göre ekonomik avantaj sunan mahallelerin harita + liste görünümünde analizi.
- **Bölge Karşılaştırma & TÜFE Kira Artış Aracı:** İlçe/mahalle kıyaslamaları, resmi TÜFE bazlı artış hesaplaması ve indirilebilir **PDF Bölge Raporu**.
- **Veri Kalitesi ve Güvenilirlik Barajı:** Aykırı değer temizliği, standart konut oda tipi doğrulaması ve yetersiz örneklemli bölgeler için `5+ kayıt` güvenilirlik uyarısı.

---

## Veri ve İstatistiksel Metodoloji

Platformda hiçbir tekil ilan veya kişisel veri yayınlanmaz; yalnızca kamuya açık piyasa verilerinin istatistiksel toplulaştırılması ile açık kurumsal veri katmanları birleştirilir:

- **Mekansal Yaşam Kalitesi:** OpenStreetMap (OSM) üzerinden raylı sistem, eğitim, sağlık, park ve sosyal donatı yoğunlukları.
- **Sismik Risk Göstergeleri:** AFAD açık verileriyle ilçe bazlı yer ivmesi ve risk profili entegrasyonu.
- **Makroekonomik & Sosyo-Ekonomik Katman:** TCMB ve TÜİK resmi göstergeleri (TÜFE, SEGE skoru vb.).
- **Modelleme:** Gradyan artırmalı karar ağaçları (**CatBoost / LightGBM**) + **CQR** tabanlı kalibre alt/üst tahmin bantları.

---

## Sistem Mimarisi ve Teknoloji Yığını

- **Frontend & SEO:** Next.js (App Router), TypeScript, Tailwind CSS, Dinamik Sitemap & Meta Mimarisi (Vercel)
- **Backend API:** Python, FastAPI, Pydantic veri doğrulama katmanı (Render)
- **Veritabanı:** Supabase (PostgreSQL)
- **Makine Öğrenmesi & Veri İşleme:** Python, Pandas, CatBoost, LightGBM, Scikit-learn
- **İzleme & Süreklilik:** Vercel Analytics, Google Search Console, UptimeRobot

---

## Ekran Görüntüleri

<img width="1901" height="906" alt="image" src="https://github.com/user-attachments/assets/1fa56917-757d-4857-ba73-6c2aeb051b96" />

<img width="1896" height="906" alt="image" src="https://github.com/user-attachments/assets/1383d7a4-a1e1-44b9-bda6-ccf83aba70a6" />

<img width="1896" height="907" alt="image" src="https://github.com/user-attachments/assets/74ac002b-5a73-4276-9306-afe222015974" />


---

## Yasal Uyarı

SemtEndeks üzerinde sunulan tüm kira aralıkları, endeksler ve tahminler yalnızca genel bilgilendirme ve istatistiksel kıyaslama amaçlıdır; SPK lisanslı gayrimenkul değerleme raporu veya yatırım tavsiyesi niteliği taşımaz.
