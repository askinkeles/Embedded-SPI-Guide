<div align="center">

| [![](https://img.shields.io/badge/🏠_Ana_Sayfa-333?style=for-the-badge)](./README.tr.md) | [![](https://img.shields.io/badge/Language-English-blue?style=for-the-badge&logo=usa&logoColor=white)](./README.md) |
| :---: | :---: |

</div>

---

# ⚠️ Bölüm 4: SPI Sorun Giderme (Troubleshooting)

SPI masada harika çalışır, ancak işler gerçek dünyaya (kabloların uzadığı, motorların döndüğü ortama) girdiğinde kabusa dönüşebilir. Bu bölüm, görünmez hataları bir dedektif gibi nasıl bulacağınızı anlatır.

---

## 4.1 Yazılım Tuzakları

### 1. Bit Kayması (Bit Shifting) Sorunu
* **Belirti:** Beklediğiniz veri `0x55` (01010101) ama gelen veri `0xAA` (10101010) veya `0x2A` (00101010). Veri sanki 1 bit sağa veya sola kaymış gibi.
* **Sebep:** Yanlış **CPHA** (Clock Phase) ayarı. Master veriyi saatin düşen kenarında okurken, Slave yükselen kenarında basıyor olabilir.
* **Çözüm:** Modu değiştirin (Örn: Mod 0 yerine Mod 3 deneyin). Datasheet'teki "Timing Diagram"a tekrar bakın.

### 2. Çöp Veri (Garbage Data)
* **Belirti:** Rastgele, anlamsız sayılar geliyor.
* **Sebep:** Master ve Slave'in **GND** hatları birleşmemiş olabilir veya **CS** pini doğru yönetilmiyordur.
* **Çözüm:** Multimetre ile GND sürekliliğini ölçün. Logic Analyzer ile CS pininin veri akışı boyunca LOW kaldığından emin olun.

---

## 4.2 Donanım Tuzakları

### 1. Crosstalk (Sinyal Karışması) 🔊
SPI yüksek hızlıdır (MHz). Eğer SCK (Saat) kablosu ile MISO (Veri) kablosu birbirine sarılıysa veya çok yakınsa, saat sinyali veri hattına sıçrar.
* **Sonuç:** MISO hattında olmayan "hayalet" bitler oluşur.
* **Çözüm:** Kabloları ayırın. Mümkünse aralarına bir GND kablosu koyun (Sinyal-GND-Sinyal). Şerit kablo (Ribbon cable) kullanıyorsanız sıralamayı `GND-SCK-GND-MOSI-GND-MISO` yapın.

### 2. Yansıma ve "Ringing" 🔔
* **Belirti:** Osiloskopta kare dalga görmeniz gerekirken, kenarlarda sivri dikenler (overshoot) görüyorsunuz.
* **Sebep:** Empedans uyumsuzluğu ve seri direnç eksikliği.
* **Çözüm:** Master çıkışlarına (SCK, MOSI) **33Ω seri direnç** ekleyin. Kabloyu kısaltın.

---

## 4.3 İleri Seviye Analiz: Logic Analyzer Kullanımı 🕵️‍♂️

I2C'de olduğu gibi, SPI'da da kör uçuş yapılmaz. 10$'lık bir Logic Analyzer ve **PulseView** yazılımı hayat kurtarır.

### Neye Bakmalıyım?
1.  **CS Sinyali:** Veri transferi başlamadan *önce* düşüyor mu? Transfer bitene kadar LOW kalıyor mu? (Erken kalkarsa veri yarım kalır).
2.  **Saat Düzeni:** Saat sinyali düzgün mü, yoksa parazitli mi?
3.  **Çakışma:** MISO ve MOSI aynı anda mı değişiyor? (CPOL/CPHA uyumsuzluğunu buradan görebilirsiniz).

---

## ✅ Sorun Giderme Karar Ağacı (Flowchart)

```mermaid
graph TD
    A["Sistem Çalışmıyor"] --> B{"Kablolama Doğru mu?"}
    
    B -- Hayır --> B1["Pinleri Kontrol Et\n(MOSI->MOSI / MISO->MISO)"]
    B -- Evet --> C{"GND Birleşik mi?"}
    
    C -- Hayır --> C1["GND Hatlarını Birleştir!"]
    C -- Evet --> D{"Gelen Veri Tutarlı mı?"}
    
    D -- Hayır (Rastgele) --> E{"Kablo Uzun mu?"}
    E -- Evet --> E1["Hızı Düşür veya\nSeri Direnç Ekle"]
    E -- Hayır --> F["Logic Analyzer Bağla"]
    
    D -- Evet (Ama Yanlış) --> G{"Veri Kayık mı? (Bit Shift)"}
    G -- Evet --> H["SPI Modunu Değiştir\n(CPOL/CPHA)"]
    G -- Hayır --> I["Endian (MSB/LSB) Ayarını Kontrol Et"]
    
    style A fill:#ffcdd2,stroke:#b71c1c
    style H fill:#fff9c4,stroke:#fbc02d
    style F fill:#bbdefb,stroke:#0d47a1
```

---

## 🛠 Kullanılan Araçlar

Bu rehberdeki analizler ve çözümler şu ekipmanlarla test edilmiştir:

* **Donanım:**
    * **Logic Analyzer:** Saleae Logic 8 (veya LHT00SU1 Klonu).
    * **Osiloskop:** Rigol DS1054Z (Sinyal bütünlüğü ve Ringing analizi için).
    * **MCU:** ESP32-WROOM-32 DevKit V1.
* **Yazılım:**
    * **PulseView (Sigrok):** Açık kaynak protokol analizi.
    * **VS Code + PlatformIO:** Geliştirme ortamı.

---

## 🏁 Sonuç

Tebrikler! 🎓 **Gömülü SPI Haberleşme Rehberi**ni tamamladınız.
Artık sadece kütüphane çağıran biri değil, hattın fiziğine hakim, osiloskop ile sinyal kovalayan ve "Neden çalışmıyor?" sorusuna metodik yaklaşan bir mühendissiniz.

*Bu rehberin gelişmesi için PR (Pull Request) göndermekten çekinmeyin!*

---

<br>

<div align="center">

| [![](https://img.shields.io/badge/←_Geri-gray?style=for-the-badge)](./03-Entegrasyon.md) | [![](https://img.shields.io/badge/🏠_Ana_Sayfa-333?style=for-the-badge)](./README.tr.md) |
| :---: | :---: |
| **Bölüm 3: Entegrasyon** | **Menüye Dön** |

</div>