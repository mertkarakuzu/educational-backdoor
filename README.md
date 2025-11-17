# 🔒 Ethical Remote Access Tool

## ⚠️ ÖNEMLİ UYARI
Bu araç **SADECE EĞİTİM** amaçlıdır. 
- Sadece kendi bilgisayarında kullan
- Başkalarının bilgisayarlarına izinsiz erişme
- Yasa dışı kullanımdan sorumlu değiliz

## 🎯 Ne Yapıyor?
- Sistem bilgisi gösterir
- Dosya transferi yapar  
- Ekran görüntüsü alır (izinle)
- Kamera erişimi (izinle)

## 🚀 Nasıl Kurulur?
```bash
# 1. Bilgisayarına indir
git clone https://github.com/mertkarakuzu/educational-backdoor.git

# 2. Klasöre gir
cd educational-backdoor

# 3. Gerekli programları yükle
pip install opencv-python sounddevice soundfile pyautogui


1-Önce server ı çalıştır :
python server_camera.py

2-sonra client ı çalıştır:
python client_camera.py


### **2. requirements.txt dosyası oluştur:**
Yeni dosya -> İsmi: `requirements.txt` -> İçine:
```txt
opencv-python
sounddevice
soundfile
pyautogui
