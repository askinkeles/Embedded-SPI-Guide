<div align="center">

| [![](https://img.shields.io/badge/🏠_Ana_Sayfa-333?style=for-the-badge)](./README.tr.md) | [![](https://img.shields.io/badge/Language-English-blue?style=for-the-badge&logo=usa&logoColor=white)](./README.md) |
| :---: | :---: |

</div>

---

# 💻 Bölüm 3: ESP32 SPI Entegrasyonu (Kod ve Performans)

Donanım hazır, protokolü biliyoruz. Şimdi ESP32'nin silikon kaslarını çalıştırma zamanı.

ESP32'de SPI kullanmak, `Arduino Uno` kullanmaya benzemez. **IO Matrix** (Pin Değiştirme), **DMA** (Doğrudan Bellek Erişimi) ve **Çift Çekirdek** (Dual Core) faktörleri devreye girer.

---

## 3.1 VSPI ve HSPI Nedir? (Donanım Blokları)

ESP32'nin içinde **4 adet** donanımsal SPI birimi vardır:

1.  **SPI0:** Dahili Flash hafıza için kullanılır. (Dokunmayın!)
2.  **SPI1:** Dahili Flash hafıza için kullanılır. (Dokunmayın!)
3.  **SPI2 (HSPI):** Kullanıcıya açıktır.
4.  **SPI3 (VSPI):** Kullanıcıya açıktır.

> **Kafa Karışıklığı:** Arduino dünyasında genelde varsayılan SPI nesnesi **VSPI** (SPI3) bloğunu kullanır. İkinci bir SPI hattı açmak isterseniz **HSPI** (SPI2) kullanırsınız. İsimlerin başındaki "V" veya "H" harflerinin hıza bir etkisi yoktur, sadece isimlendirmedir.

### Varsayılan Pin Haritası (ESP32 WROOM)

| Pin İsmi | VSPI (Varsayılan) | HSPI (İkinci Port) |
| :--- | :--- | :--- |
| **SCK** | GPIO 18 | GPIO 14 |
| **MISO** | GPIO 19 | GPIO 12 |
| **MOSI** | GPIO 23 | GPIO 13 |
| **CS** | GPIO 5 | GPIO 15 |

---

## 3.2 Pin Matrix: İstediğin Pini Seç! 🗺️

ESP32'nin en büyük gücü **GPIO Matrix** yapısıdır. Yukarıdaki tablo sadece "varsayılan"dır. SPI sinyallerini (SCK, MOSI, MISO) neredeyse **herhangi bir GPIO pinine** yönlendirebilirsiniz.

```cpp
#include <SPI.h>

// Kendi pinlerimizi tanımlayalım
#define MY_SCK  25
#define MY_MISO 26
#define MY_MOSI 27
#define MY_CS   32

SPIClass mySPI(VSPI); // VSPI donanım bloğunu kullan

void setup() {
  // begin(SCK, MISO, MOSI, CS);
  mySPI.begin(MY_SCK, MY_MISO, MY_MOSI, MY_CS); 
  pinMode(MY_CS, OUTPUT);
}
```

> **⚠️ Saha Notu:** Giriş sadece çıkış (Input only) olan pinleri (GPIO 34, 35, 36, 39) MISO haricinde kullanmayın!

---

## 3.3 SPI Transaction: Ayarları Korumak 🛡️

Aynı hat üzerinde biri **1 MHz Mod 0**, diğeri **10 MHz Mod 3** ile çalışan iki sensör varsa ne olur?

Eski usulde her seferinde ayarları global olarak değiştirirdiniz. Bu tehlikelidir. ESP32'de **Transaction** (İşlem) yapısı kullanılır. Bu, "Veri göndermeden hemen önce ayarları yükle, işin bitince korumayı kaldır" demektir.

### `SPI.beginTransaction()` Neden Şart?
Bu fonksiyon 3 iş yapar:
1.  SPI hattının hızını, Bit sırasını (MSB/LSB) ve Modunu (CPOL/CPHA) ayarlar.
2.  Diğer görevlerin (RTOS taskları) araya girip ayarları bozmasını engeller.
3.  Kritik bir "Atomik" işlem alanı yaratır.

```mermaid
graph TD
    A[Başla] --> B{Hattı Kilitle <br> beginTransaction}
    B --> C[CS Pinini LOW Yap]
    C --> D[Veri Transferi <br> transfer/transfer16]
    D --> E[CS Pinini HIGH Yap]
    E --> F{Hattı Serbest Bırak<br>endTransaction}
    F --> G[Bitir]

    style B fill:#fff9c4,stroke:#fbc02d
    style F fill:#fff9c4,stroke:#fbc02d
    style D fill:#e3f2fd,stroke:#1565c0
```

---

## 3.4 Performans: DMA (Direct Memory Access) 🚀

TFT ekran sürerken veya SD karta büyük veri yazarken işlemci (CPU) her bayt için beklemek zorunda mıdır? **Hayır.**

**DMA**, CPU'yu baypas ederek RAM'deki veriyi alır ve doğrudan SPI bloğuna pompalar.
* **CPU:** "DMA, şu resim dizisini ekrana bas, ben o sırada sensör okuyacağım."
* **Sonuç:** CPU yükü azalır, SPI hızı maksimuma çıkar.

> **Kütüphane Önerisi:** Standart `SPI.h` kütüphanesi DMA'yı kısmi destekler. Yüksek performanslı ekranlar için **TFT_eSPI** veya **LovyanGFX** gibi DMA optimize kütüphaneler kullanın.

---

## 3.5 Best Practice Kod Örneği (Profesyonel)

Aşağıdaki kod, güvenli ve standartlara uygun bir SPI okuma/yazma fonksiyonudur.

```cpp
#include <SPI.h>

const int PIN_CS = 5;

// Ayarları bir nesne olarak tanımla (1 MHz, MSB First, MODE 0)
SPISettings sensorSettings(1000000, MSBFIRST, SPI_MODE0);

void setup() {
  Serial.begin(115200);
  
  // SPI Başlat (Varsayılan Pinler)
  SPI.begin();
  
  // CS pini manuel yönetilir
  pinMode(PIN_CS, OUTPUT);
  digitalWrite(PIN_CS, HIGH); // Başlangıçta pasif
}

void loop() {
  readSensor();
  delay(100);
}

void readSensor() {
  // 1. ADIM: Ayarları uygula ve hattı korumaya al
  SPI.beginTransaction(sensorSettings);
  
  // 2. ADIM: Slave'i seç
  digitalWrite(PIN_CS, LOW);
  
  // 3. ADIM: Veri Takası (Hem gönder hem al)
  // Sensöre "0x01" komutu gönder, gelen cevabı al
  byte response = SPI.transfer(0x01); 
  
  // 4. ADIM: Slave seçimini kaldır
  digitalWrite(PIN_CS, HIGH);
  
  // 5. ADIM: Hattı serbest bırak (Diğer cihazlar için)
  SPI.endTransaction();
  
  Serial.print("Gelen Veri: ");
  Serial.println(response, HEX);
}
```

---

## ✅ Özet

1.  **Pin Özgürlüğü:** `SPI.begin(sck, miso, mosi, cs)` ile istediğiniz pini kullanabilirsiniz.
2.  **Transaction Şart:** `beginTransaction` ve `endTransaction` kullanmadan SPI sürmeyin. Özellikle çoklu slave varsa sistem çöker.
3.  **Hız Sınırı:** Kablo uzunsa hızı düşürün (`SPISettings` içinden). 10cm kablo için 10MHz iyidir, 50cm kablo için 1MHz'e düşmelisiniz.

---

<br>

<div align="center">

| [![](https://img.shields.io/badge/←_Geri-gray?style=for-the-badge)](./02-Protokol.md) | [![](https://img.shields.io/badge/🏠_Ana_Sayfa-333?style=for-the-badge)](./README.tr.md) | [![](https://img.shields.io/badge/İleri_→-238636?style=for-the-badge)](./04-Sorun-Giderme.md) |
| :---: | :---: | :---: |
| **Bölüm 2: Protokol** | **Menüye Dön** | **Bölüm 4: Sorun Giderme** |

</div>