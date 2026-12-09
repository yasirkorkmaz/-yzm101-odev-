# YZM101 - Ödev: Algoritma ve Dokümantasyon

* **Öğrenci Adı Soyadı:** Eyüp Yasir KORKMAZ
* **Öğrenci Numarası:** 260411245
* **Seçilen Senaryo:** Senaryo B

## 1. Problem Tanımı ve Süreç
Bu algoritma, öğrencinin vize ve final notlarını girdi olarak alır ve ağırlıklı ortalamayı hesaplar. Ortalama 40'ın altındaysa "Kaldı" çıktısını, 40 ve üzerindeyse ortalamaya karşılık gelen harf notu aralığını üretir.

## 2. Sözde Kod (Pseudocode)

```text
BAŞLA
  GİRDİ: vize, final
  ortalama = vize * 0.4 + final * 0.6
  EĞER (ortalama < 40) İSE:
    ÇIKTI: "Kaldı"
  DEĞİLSE:
    EĞER (ortalama >= 85) İSE: harf = "AA"
    DEĞİLSE EĞER (ortalama >= 70) İSE: harf = "BA-BB"
    DEĞİLSE EĞER (ortalama >= 55) İSE: harf = "CB-CC"
    DEĞİLSE: harf = "DC-DD"
    ÇIKTI: ortalama, harf
BİTİR
```

## 3. Akış Şeması (Flowchart)

![Akış Şeması](akis.png)

## 4. Kullanılan Araçlar ve Karşılaşılan Zorluklar

* **Akış Şeması Aracı:** draw.io
* **Kısa Değerlendirme:** (Buraya kendi deneyimini 1-2 cümleyle yaz.)

## 5. Depo Bağlantısı

https://github.com/yasirkorkmaz/yzm101-odev
