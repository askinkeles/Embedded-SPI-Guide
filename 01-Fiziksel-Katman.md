<div align="center">

| [![](https://img.shields.io/badge/🏠_Ana_Sayfa-333?style=for-the-badge)](./README.tr.md) | [![](https://img.shields.io/badge/Language-English-blue?style=for-the-badge&logo=usa&logoColor=white)](./README.md) |
| :---: | :---: |

</div>

---

# 🔌 Bölüm 1: SPI Fiziksel Katmanı (Donanım)

Seri Çevresel Arayüz (**SPI**), yüksek hızlı, tam çift yönlü (full-duplex) ve senkron bir haberleşme protokolüdür. I2C bir "toplantı odası sohbeti" ise, SPI bir **"itfaiye hortumudur"**.

SPI'ın I2C gibi diğer popüler protokollere göre hız avantajının (on milyonlarca Hertz) temelinde, **Push-Pull (İtme-Çekme)** çıkış yapısı yatar.

---

## 1.1 Temel Yapı: 4 Telin Gizemi ve COPI/CIPO

Standart bir SPI haberleşmesi, Master ve Slave arasında kurulan dört temel sinyal hattı üzerinden gerçekleşir:

1.  **SCK (Serial Clock):** Hızın patronudur. Master tarafından üretilir ve tüm veri transferini senkronize eder.
2.  **CS / SS (Chip Select):** Master'ın "Şu an seninle konuşuyorum" dediği, genellikle *Active-Low* (Düşükte Aktif) olan seçim hattıdır.
3.  **MOSI (Master Out Slave In):** Master'dan Slave'e giden veri yolu.
4.  **MISO (Master In Slave Out):** Slave'den Master'a gelen veri yolu.

### ⚠️ İsimlendirme Karmaşası (COPI/CIPO)
Endüstriyel dokümantasyonlarda hala MOSI/MISO yaygın olsa da, "Master/Slave" terminolojisinin etik kaygılarla terk edilmesi sonucu modern ESP-IDF ve yeni kütüphanelerde şu terimler standartlaşmaktadır:

| Eski İsim | Yeni İsim | Açıklama |
| :--- | :--- | :--- |
| **MOSI** | **COPI / PICO** | **C**ontroller **O**ut **P**eripheral **I**n (Kontrolcüden Çevre Birimine) |
| **MISO** | **CIPO / POCI** | **C**ontroller **I**n **P**eripheral **O**ut (Çevre Biriminden Kontrolcüye) |
| **SS** | **CS** | **C**hip **S**elect (Cihaz Seçimi) |

---

## 1.2 "Push-Pull" Mantığı: Yüksek Hızın Sırrı 🚀

I2C'nin "Open-Drain" (sadece aşağı çeken) yapısının aksine, SPI **Push-Pull** çıkış yapısını kullanır.

* **Aktif Sürüş:** Çıkış pini hem lojik '1' (VCC) hem de lojik '0' (GND) seviyelerini aktif olarak sürer (iter ve çeker).
* **Rise/Fall Time:** Bu yapı, sinyal yükselme ve düşme sürelerinin çok hızlı olmasını sağlar.
* **Dirençsiz:** Harici pull-up dirençlerine ihtiyaç duymaz. Bu sayede **80 MHz** gibi çılgın hızlara çıkabilir ve gürültü bağışıklığı (Noise Immunity) çok daha yüksektir.

![SPI Bağlantı Diyagramı](./images/spi_connection_diagram_tr.svg)

---

## 1.3 Hız, Empedans ve Yansıma (Signal Integrity) ⚠️

SPI teorik olarak çok yüksek hızlara çıkabilir ancak **10 MHz** sınırını aştığınızda, PCB yolları artık basit birer kablo değil, birer **İletim Hattı (Transmission Line)** gibi davranmaya başlar.

**Sorun: Yansıma (Reflection)**
Sinyal hattın sonuna (Slave'e) ulaştığında, empedans uyumsuzluğu varsa geri yansır. Bu yansıma, giden sinyalle çarpışırsa **"Overshoot/Ringing"** (Voltaj çınlaması) oluşur ve veri bozulur.

**Çözüm: Seri Direnç (Series Termination)**
Yansımaları sönümlemenin en yaygın yolu, Master'ın çıkış pinlerine (SCK ve MOSI) seri direnç eklemektir.
* **Konum:** Master'ın hemen dibine (kaynağa yakın).
* **Değer:** Genellikle **20Ω - 50Ω** (Hattın karakteristik empedansına göre, genelde 33Ω seçilir).
* **İşlevi:** Keskin sinyal kenarlarını yumuşatarak yansımayı emer.

---

## 1.4 Tek Master, Çok Slave Yönetimi

Birden fazla sensörü (Slave) aynı SPI hattına nasıl bağlarız? Bunun için iki yöntem vardır.

### A. Standart SPI (Bağımsız CS) - En Yaygın
Her Slave cihaz, SCK, MOSI ve MISO hatlarını paylaşır (Paralel Bağlantı). Ancak her birinin **Chip Select (CS)** pini Master'ın ayrı bir GPIO'suna gider.

* **Çalışma:** Master, kiminle konuşmak istiyorsa onun CS pinini **LOW (0)** yapar. Diğerleri **HIGH (1)** kalır ve hattı dinlemez (High-Impedance / Hi-Z moduna geçerler).
* **Avantaj:** Hızlıdır, protokol basittir. Slave sayısı sadece Master'ın pin sayısıyla sınırlıdır.

**Aşağıdaki şema, 1 Master ve 3 Slave'in standart bağlantısını gösterir:**

![SPI Standart Bağlantı Şeması](./images/spi_standard_topology_tr.svg)

### B. Daisy Chain (Papatya Zinciri)
Vagon gibi birbirine ekleme yöntemidir (Master -> Slave1 -> Slave2 -> Master). Tek bir CS pini ile sınırsız cihaz sürülebilir ama yazılımı zordur (Shift Register mantığı). *(Detaylar Bölüm 2'de).*

---

## ✅ Özet: SPI Donanım Kontrol Listesi

Bir PCB çizerken veya breadboard kurarken şunları kontrol edin:

1.  [ ] **Direnç Yok:** I2C alışkanlığıyla hatlara Pull-up takmadınız, değil mi? (Push-Pull yapısı direnç istemez).
2.  [ ] **Seri Direnç:** Hatlar uzunsa veya hız yüksekse (10MHz+), Master çıkışlarına **33Ω** seri direnç koydunuz mu?
3.  [ ] **CS Pini:** Her Slave'in CS pini Master'ın ayrı bir GPIO'suna gidiyor mu?
4.  [ ] **GND:** Master ve Slave toprakları (GND) sıkıca birleştirildi mi? Yüksek hızda en önemli hat GND'dir.

---

## 📚 Referanslar ve Okuma Listesi

1.  **Motorola SPI Block Guide V4.06:** Protokolün orijinal yaratıcısından temel döküman.
2.  **Texas Instruments - Signal Integrity:** Yüksek hızda iletim hatları ve sonlandırma (termination) teknikleri.
3.  **Analog Devices - AN-991:** SPI donanım arayüzü detayları.

---

<br>

<div align="center">

|  | [![](https://img.shields.io/badge/🏠_Ana_Sayfa-333?style=for-the-badge)](./README.tr.md) | [![](https://img.shields.io/badge/İleri_→-238636?style=for-the-badge)](./02-Protokol.md) |
| :---: | :---: | :---: |
| | **Menüye Dön** | **Bölüm 2: Protokol Detayları** |

</div>