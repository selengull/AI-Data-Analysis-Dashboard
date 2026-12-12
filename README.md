# AI Destekli Karşılaştırmalı Veri Analiz Paneli

CSV veya Excel dosyası yükleyip Türkçe soru sorarak tablo özetleri ve grafikler alabileceğiniz bir Dash uygulaması. Sayılar pandas ile hesaplanır, yorum metni bilgisayarınızda çalışan bir dil modelinden gelir.

## Özellikler

- Tek dosya analizi veya iki dosyanın karşılaştırılması
- Toplam, ortalama, adet ve zaman serisi soruları
- Çubuk, çizgi ve pasta grafikleri
- Küçük yazım hatalarını tolere eden sütun eşleştirme
- Açık ve koyu tema

## Kurulum

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Linux veya macOS'ta etkinleştirme komutu: `source .venv/bin/activate`

## Yapay zeka yorumu için

1. [LM Studio](https://lmstudio.ai) kurun.
2. `google/gemma-3n-e4b` modelini indirip yükleyin.
3. Yerel sunucuyu `1234` portunda başlatın.

LM Studio kapalıysa grafikler yine çalışır, yorum yerine uyarı mesajı görünür. Farklı bir model veya adres için `callbacks.py` içindeki `MODEL_NAME` ve `LM_STUDIO_URL` değerlerini değiştirin.

## Çalıştırma

```bash
python app.py
```

Tarayıcıda http://127.0.0.1:8070 adresini açın.
