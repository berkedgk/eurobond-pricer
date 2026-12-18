# Hesaplama formülleri

Formüller `engine/eurobond-hesap.js` dosyasının başında ve `src/index.html` dosyasının başındaki açıklama bloğunda da yer alır.

- Gün sayımı: 30E/360, ACT, ACT/ACT, ACT/360, ACT/365
- Kupon, birikmiş faiz, kirli fiyat ve tutar
- Getiri (YTM): kirli fiyat = Σ (kupon + anapara) / (1 + y/f)^X, ikiye bölme yöntemiyle çözülür
- Call ve perpetual (vadesiz) kıymet seçenekleri
- Müşteri tutarından nominal (1.000'in katı)

Son kupon dönemi (tek ödeme kaldı, süre en fazla bir kupon dönemi): getiri bileşik değil, basit faizle hesaplanır: y = (son ödeme / kirli fiyat - 1) x f / X0 (30/360'ta x 360 / gün). Yıllık eşdeğer: (1 + y x X0 / f)^(f / X0) - 1.

Doğrulama durumu: XS1772390628 (call'a göre, son kupon dönemi, takas 22.12.2026, fiyat 99,219) için birikmiş faiz, kirli fiyat, getiri (%15,781957) ve yıllık eşdeğer (%16,864686) Bloomberg YAS ile birebir tuttu. Açık nokta: aynı kıymette "Maturity" seçimi için YAS %12,2026, bu motor %12,2485 verdi (4,6 baz puan), nedeni bulunamadı. Diğer kıymetler karşılaştırılmadı. Resmî kullanımdan önce kurumun yöntemiyle karşılaştırın.
