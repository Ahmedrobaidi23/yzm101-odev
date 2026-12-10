# YZM101 - Ödev: Algoritma ve Dokümantasyon

* **Öğrenci Adı Soyadı:** Ahmed Alrubaidi
* **Öğrenci Numarası:** 240411350
* **Seçilen Senaryo:** Senaryo B (Öğrenci Not Değerlendirme)

## 1. Problem Tanımı ve Süreç

Bu sistem, bir öğrencinin vize ve final notlarını girdi olarak alır. Vize notunun %40'ı ile final notunun %60'ını toplayarak ağırlıklı ortalamayı hesaplar. Ortalama 40'ın altındaysa çıktı olarak "Kaldı" bilgisini verir; 40 ve üzerindeyse ortalamanın karşılık geldiği harf notu aralığını belirleyip ortalama ile harf notunu çıktı olarak gösterir.

## 2. Sözde Kod (Pseudocode)


BAŞLA
  GİRDİ: vize, final
  ortalama ← (vize × 0.40) + (final × 0.60)
  EĞER (ortalama < 40) İSE:
    ÇIKTI: "Kaldı"
  DEĞİLSE:
    harf notunu belirle: ≥90 AA, ≥80 BA, ≥70 BB, ≥60 CB, ≥50 CC, ≥40 DD
    ÇIKTI: ortalama ve harf notu
BİTİR
```

## 3. Akış Şeması (Flowchart)

![Akış Şeması](assets/flowchart.png)

## 4. Kullanılan Araçlar ve Karşılaşılan Zorluklar

* **Akış Şeması Aracı:** Python (matplotlib) ile standart akış şeması sembolleri kullanılarak çizildi (draw.io yerine).
* **Kısa Değerlendirme:** Bu ödevi tamamlarken en çok zorlandığım nokta, ağırlıklı ortalama hesabını ve harf notu aralıklarını sözde kod ile akış şemasında birbiriyle tutarlı şekilde göstermek oldu.
## 5. Depo Bağlantısı

https://github.com/ahmedrobaidi23/yzm101-odev
