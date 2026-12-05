# ⚡ AOZ1280CI ile Adım Adım Asenkron Buck Converter Hesaplama ve Komponent Seçimi

![Topic: Power Electronics](https://img.shields.io/badge/Topic-Power_Electronics-blue.svg)
![Topology: Buck Converter](https://img.shields.io/badge/Topology-Asynchronous_Buck-green.svg)
![Design Tool: EZBuck](https://img.shields.io/badge/Verification-EZBuck_Calculator-orange.svg)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

**Hazırlayan:** Mustafa Emin ADAK  

Bu çalışma; **12 V** giriş geriliminden **5 V / 1.2 A** (ve çoklu ray mimarisinde **3.3 V, 2.5 V, 1.8 V** seviyelerine) güç dönüşümü sağlayan **AOZ1280CI** (1.5 MHz, 26 V, 1.2 A) asenkron step-down (buck) regülatör devresinin analitik güç elektroniği hesaplamalarını, pasif/aktif bileşen seçim kriterlerini, kayıp-verim analizini ve üretici **EZBuck** tasarım aracı doğrulamalarını içermektedir.


## 📌 Tasarım Senaryosu ve Sistem Parametreleri

Referans tasarım ve kayıp analizleri aşağıdaki nominal ve en kötü durum (*worst-case*) çalışma koşulları baz alınarak gerçekleştirilmiştir:

- **Kontrolcü Entegre:** Alpha & Omega Semiconductor **AOZ1280CI** (SOT-23-6L, **f<sub>SW</sub> = 1.5 MHz**)
- **Giriş Gerilimi (V<sub>in</sub>):** **12 V** (Çalışma Aralığı: **3.0 V - 26 V**)
- **Çıkış Gerilimi (V<sub>out</sub>):** **5.0 V** (Alternatif Raylar: 3.3 V, 2.5 V, 1.8 V)
- **Maksimum Çıkış Akımı (I<sub>out(max)</sub>):** **1.2 A** (**P<sub>out</sub> = 6 W**)
- **Hedef Çıkış Dalgalanması (ΔV<sub>out</sub>):** **%1** (**50 mV**)
- **Ortam Sıcaklığı (T<sub>A</sub>):** **25°C**


## 📐 Matematiksel Tasarım ve Bileşen Seçim Hesapları

1. **Görev Döngüsü (D):**

   $$D = \frac{V_{out}}{V_{in}} = \frac{5\text{ V}}{12\text{ V}} \approx 0.4167 \quad \%41.7$$

   *(Pratik devrede diyot ve MOSFET iletim kayıpları nedeniyle görev döngüsü yaklaşık %43.5 seviyesine çıkar.)*

2. **İndüktör Değerinin ve Doyma Akımının (I<sub>sat</sub>) Belirlenmesi:**

   $$\Delta I_L = 0.35 \times I_{out} = 0.35 \times 1.2\text{ A} = 0.42\text{ A}$$

   $$L = \frac{V_{out}}{f_{SW} \times \Delta I_L} \times \left(1 - \frac{V_{out}}{V_{in}}\right) = \frac{5\text{ V}}{1.5\text{ MHz} \times 0.42\text{ A}} \times \left(1 - \frac{5\text{ V}}{12\text{ V}}\right) = 4.63\ \mu\text{H} \longrightarrow \mathbf{4.7\ \mu\text{H}}$$

   $$I_{L(peak)} = I_{out} + \frac{\Delta I_L}{2} = 1.2\text{ A} + 0.21\text{ A} = 1.41\text{ A} \implies I_{sat(min)} \approx 1.90\text{ A}$$

3. **Giriş ve Çıkış Kapasitörleri (C<sub>in</sub>, C<sub>out</sub>):**
   - **Teorik Alt Sınırlar:** **C<sub>out(min)</sub> = 0.7 µF** (ΔV<sub>out</sub> = 50 mV için), **C<sub>in(min)</sub> = 1.94 µF** (ΔV<sub>in</sub> = 100 mV, I<sub>Cin(RMS)</sub> ≈ 0.59 A).
   - **Pratik Seçim:** Seramik kapasitörlerdeki (MLCC) **%40–%60 DC Bias kapasitans kaybını** telafi etmek, yük geçiş (*load transient*) kararlılığını sağlamak ve kontrol döngüsü geçiş frekansını güvenli bantta tutmak için giriş ve çıkışta **2 × 10 µF (35 V, X7R, 1206) + 100 nF (25 V, X7R, 0402)** konfigürasyonu seçilmiştir.

4. **Geri Besleme (Feedback) Dirençleri (V<sub>FB</sub> = 0.8 V):**

   $$V_{out} = 0.8\text{ V} \times \left(1 + \frac{R_1}{R_2}\right)$$

| Hedef Çıkış (V<sub>out</sub>) | Üst Direnç (R<sub>1</sub>) | Alt Direnç (R<sub>2</sub>) | Hesaplanan Çıkış |
| :---: | :---: | :---: | :---: |
| **5.0 V** | 49.9 kΩ | 9.53 kΩ | **4.989 V** |
| **3.3 V** | 49.9 kΩ | 15.8 kΩ | **3.326 V** |
| **2.5 V** | 49.9 kΩ | 23.4 kΩ | **2.506 V** |
| **1.8 V** | 80.6 kΩ | 64.2 kΩ | **1.804 V** |


## 📊 Teorik Hesaplama ve EZBuck Simülasyon Karşılaştırması

| Parametre | Teorik Hesaplama (Worst-Case) | EZBuck Aracı Sonucu | Seçilen Bileşen / Değer |
| :--- | :---: | :---: | :---: |
| **İndüktör (L)** | 4.63 µH (I<sub>sat</sub> ≥ 1.90 A) | 4.63 µH (I<sub>sat</sub> = 1.90 A) | **Bourns `SRN4018BTA-4R7M`** (4.7 µH, 2 A) |
| **Schottky Diyot** | V<sub>R</sub> ≥ 20 V, I<sub>D</sub> ≈ 0.7 A | V<sub>F</sub> = 0.6 V | **Vishay `MSS2P3-M3/89A`** (30 V, 2 A) |
| **Çıkış Kapasitansı (C<sub>out</sub>)** | 0.7 µF (Teorik) → 20 µF (Pratik) | 22 µF (ESR = 8 mΩ) | **2 × 10 µF `CGA5L1X7R1V106M160AE`** + 100 nF |
| **Çıkış Dalgalanması (ΔV<sub>out</sub>)** | < 50 mV (%1) | **5 mV** | Çok Düşük Ripple |
| **Geçiş Frekansı / Faz Marjı** | — | **53.4 kHz** / **74.05°** | Dahili Kompanzasyon ile Kararlı |
| **Entegre Güç Kaybı (P<sub>IC</sub>)** | 0.25 W | 0.148 W | **AOZ1280CI** |
| **Jonksiyon Sıcaklığı (T<sub>J</sub>)** | **80.0°C** (Θ<sub>JA</sub> = 220°C/W) | **57.65°C** | **Güvenli** (T<sub>J(max)</sub> = 150°C) |
| **Sistem Verimi (η)** | **%88.37** (P<sub>loss</sub> = 0.79 W) | **~%88.5** | Yüksek Verimli Dönüşüm |


## 📑 Hesaplama ve Doğrulama Belgesi (Sayfa Sayfa İnceleme)

Çalışmanın orijinal hesaplama adımları, termal kayıp denklemleri ve üretici doğrulama grafikleri aşağıda sunulmuştur:

### 📄 Sayfa 1: Sistem Parametreleri ve Güç Katı Hesaplamaları
*Görev döngüsü (**D**), indüktör endüktansı (**L**), doyma akımı (**I<sub>sat</sub>**), giriş/çıkış kapasitör boyutlandırması ve farklı çıkış gerilimleri için geri besleme direnç tablosu.*

![Hesaplama Sayfa 1](assets/calc_page-1.png)


### 📄 Sayfa 2: Bileşen Seçimi, Güç Kayıpları ve Termal Analiz
*MSS2P3-M3/89A Schottky diyot iletim kaybı (**0.42 W**), AOZ1280CI iç kayıpları, SRN4018BTA-4R7M bakır/çekirdek kayıpları ve jonksiyon sıcaklığı (**T<sub>J</sub> = 80°C**) hesabı.*

![Hesaplama Sayfa 2](assets/calc_page-2.png)


### 📄 Sayfa 3: EZBuck Design Spreadsheet Doğrulaması ve Bode Analizi
*Seçilen gerçek bileşen değerlerinin EZBuck tasarım aracına girilmesiyle elde edilen verim eğrisi, kapalı çevrim kazanç/faz (Bode) grafiği (**74.05°** faz marjı) ve termal doğrulama çıktıları.*

![Hesaplama Sayfa 3](assets/calc_page-3.png)


## 📚 İncelenen Veri Sayfaları (Datasheets) ve Kaynaklar

Tasarım sürecinde referans alınan üretici dokümanlarına ve hesaplama dosyasına doğrudan aşağıdaki bağlantılardan erişebilirsiniz:

| Bileşen / Doküman | Üretici / Tür | Dosya Bağlantısı |
| :--- | :---: | :--- |
| **AOZ1280CI** (1.2 A, 26 V, 1.5 MHz Buck Regülatör) | Alpha & Omega | [aoz1280ci-datasheet.pdf](datasheets/aoz1280ci-datasheet.pdf) |
| **SRN4018BTA-4R7M** (4.7 µH Korumalı Güç İndüktörü) | Bourns | [srn4018bta-series-datasheet.pdf](datasheets/srn4018bta-series-datasheet.pdf) |
| **MSS2P3-M3/89A** (30 V, 2 A DO-219AD Schottky Diyot) | Vishay | [mss2p3-datasheet.pdf](datasheets/mss2p3-datasheet.pdf) |
| **CGA5L1X7R1V106M160AE** (10 µF, 35 V, X7R, 1206 MLCC) | TDK | [cga5l1x7r1v106m160ae-datasheet.pdf](datasheets/cga5l1x7r1v106m160ae-datasheet.pdf) |
| **Detaylı Hesaplama Raporu (PDF)** | Tasarım Dokümanı | [aoz1280ci-calculations.pdf](docs/aoz1280ci-calculations.pdf) |


## 🛠️ Ana Çıkarımlar ve PCB Yerleşim (Layout) Kuralları

1. **Diyot Isı Dağılımı:** Asenkron buck dönüştürücülerde en yüksek güç kaybı Schottky diyot üzerinde oluşur (**0.42 W**). `DO-219AD` kılıfın katot ve anot pedleri geniş bakır poligonlara bağlanarak ısı yayılımı sağlanmalıdır.
2. **DC Bias ve Kararlılık:** Teorik minimum çıkış kapasitansı **0.7 µF** çıkmasına rağmen, seramik kapasitörlerdeki DC bias düşüşünü ve **f<sub>c</sub>** geçiş frekansı kaymasını önlemek için en az **20 µF** (**2 × 10 µF**) nominal kapasitans kullanılmalıdır.
3. **EN Pini Koruması:** `EN` pini doğrudan yüksek giriş gerilimine (`12 V`) bağlanmamalı, dahili kenetleme diyodunu korumak için araya akım sınırlayıcı seri direnç (**10 kΩ - 100 kΩ**) yerleştirilmelidir.
4. **Sıcak Akım Döngüsü (Hot Loop):** Giriş kapasitörleri (**100 nF + 2 × 10 µF**), AOZ1280CI (`VIN`–`GND`) ve Schottky diyot birbirine en yakın mesafede ve kesintisiz bir GND referans düzlemi üzerinde konumlandırılmalıdır.


## 📄 Lisans

Bu proje [MIT Lisansı](LICENSE) altında lisanslanmıştır. Eğitim, araştırma ve donanım geliştirme çalışmalarında serbestçe kullanılabilir.
