# Kamera ile Rakam Tanıma

YOLOv8 ile eğitilmiş, kameradan gelen görüntüde 0-9 arası rakamları gerçek zamanlı tanıyan Python uygulaması.

## Nasıl çalışır
- Model, Roboflow'dan alınan rakam veri seti ile YOLOv8n kullanılarak eğitildi (30 epoch).
- Doğrulama sonucu: mAP50 ≈ 0.998, precision ≈ 0.994, recall ≈ 0.992.
- OpenCV ile kamera görüntüsü alınıp model ile tahmin yapılıyor.

## Kurulum ve çalıştırma
pip install ultralytics opencv-python
python kamera.py

Çıkmak için q tuşuna basın.

## Notlar
Veri seti bu depoya eklenmemiştir (Roboflow'dan alınmıştır).
