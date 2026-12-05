# Eco-Route — Delivery Route Optimization (TSP)

**Operations research portfolio | Python · Google OR-Tools · Folium**

[English overview](#english-overview) · [Türkçe](#türkçe-dokümantasyon) · [MIT License](LICENSE)

## English overview

Eco-Route models a single-vehicle delivery scenario with a depot in Istanbul and nine destinations across Türkiye. The objective is to minimize the modeled travel distance while visiting each destination once and returning to the depot. This is an educational Traveling Salesman Problem (TSP) prototype, not a production dispatch or navigation system.

### Optimization workflow

```mermaid
flowchart LR
    A[10 locations] --> B[Haversine distances]
    B --> C[Estimated road-distance matrix]
    C --> D[OR-Tools routing solver]
    D --> E[Candidate route and distance]
    E --> F[Estimated fuel and cost]
    E --> G[Folium HTML map]
    F --> G
```

| Component | Current implementation |
|---|---|
| Problem | Closed, single-vehicle TSP tour |
| Distance model | Haversine distance × 1.35, converted to integer meters |
| Initial solution | PATH_CHEAPEST_ARC |
| Local search | GUIDED_LOCAL_SEARCH |
| Search time limit | 10 seconds |
| Fuel model | 12 L/100 km; illustrative price of TRY 43.50/L |
| Output | Terminal route and total distance; interactive `rota.html` map with estimated fuel and cost |

The solver searches for a good feasible route within the time limit; global optimality is not established.

### Quick start

From the repository root:

```bash
git clone https://github.com/alisuntur/TSP-OR-Tools.git
cd TSP-OR-Tools
python -m venv .venv
# Linux/macOS
source .venv/bin/activate
python -m pip install -r requirements.txt
python tsp_kurye.py
```

On Windows PowerShell, activate the environment using `.\.venv\Scripts\Activate.ps1` instead. Open the generated `rota.html` in a browser; external map tiles and assets may require internet access.

### Limitations and validation roadmap

- The distance multiplier is a modeling assumption, not measured road distance. Map segments are schematic, not turn-by-turn directions.
- Fuel price and consumption are illustrative fixed inputs, not live market values. The scenario does not demonstrate that all deliveries can be completed in one day.
- The solver result is not checked for absence of a feasible solution before access. Input validation and failure handling are planned improvements.
- Benchmarking against exact solutions for small instances, route validity tests, configurable costs and distance providers are proposed next steps.
- Vehicle capacities, multiple vehicles and time windows are extensions (VRP/VRPTW), not current features.

This README revision does not rerun the solver or verify benchmark results.

## Türkçe dokümantasyon

Bu proje, İstanbul’daki bir depodan çıkan bir kargo kuryesinin Türkiye’deki **9 farklı şehre** teslimat yapıp tekrar İstanbul’a döndüğü senaryoda, **en kısa (en düşük maliyetli) rotayı** bulmayı amaçlar.

Problem, bilgisayar biliminde **Gezgin Satıcı Problemi (Travelling Salesman Problem — TSP)** olarak bilinir ve **NP-Hard** sınıfındadır. Bu nedenle tüm olasılıkları tek tek denemek yerine, Google’ın geliştirdiği **OR-Tools** kütüphanesi ile akıllı sezgisel arama yöntemleri kullanılmıştır.

---

## 🎯 Proje Amacı

- İstanbul (depo) + 9 şehir için **en düşük modellenmiş mesafeli turu** aramak  
- Toplam mesafeye göre **yakıt tüketimi** ve **yakıt maliyeti** tahmini yapmak  
- Bulunan rotayı **Folium** ile interaktif harita üzerinde görselleştirmek  

---

## 🧩 Senaryo

Kurye İstanbul’dan (Tuzla) çıkıyor ve şu şehirleri **tam 1 kez** ziyaret ediyor:

- Ankara  
- İzmir  
- Bursa  
- Antalya  
- Konya  
- Denizli  
- Eskişehir  
- Kayseri  
- Afyonkarahisar  

Ardından tekrar İstanbul’a dönüyor.

---

## 🛠️ Kullanılan Teknolojiler

- **Python 3**
- **Google OR-Tools** (TSP çözümü)
- **Folium** (harita görselleştirme)

---

## ⚙️ Çözüm Yaklaşımı

### 1) Mesafe Matrisi Oluşturma
Şehirler arası mesafeler **Haversine** formülü ile kuş uçuşu hesaplanır.

Gerçek hayatta karayolu daha uzun olduğu için proje içinde:
- `karayolu_mesafesi ≈ kus_ucusu_mesafe × 1.35`

katsayısı kullanılmıştır.

OR-Tools maliyetleri tam sayı ile daha stabil çalıştırdığı için:
- km → metre çevrilip `int()` olarak solver’a verilir.

---

### 2) OR-Tools ile TSP Çözümü
OR-Tools, başlangıç için hızlı bir rota üretir ve ardından Local Search ile sürekli iyileştirir.

Kullanılan yöntemler:
- **First Solution Strategy:** `PATH_CHEAPEST_ARC`
- **Local Search Metaheuristic:** `GUIDED_LOCAL_SEARCH`
- **Time Limit:** 10 saniye

---

### 3) Yakıt ve Maliyet Hesabı
Toplam mesafe üzerinden basit bir yakıt modeli kullanılmıştır:

- Yakıt tüketimi: **12 L / 100 km**
- Yakıt fiyatı: **43.50 ₺ / L**

Bu sayede toplam rota için:
- Tahmini yakıt (L)
- Tahmini maliyet (₺)

hesaplanır.

---

### 4) Harita Çıktısı
Sonuç rota, Folium ile interaktif bir harita üzerinde:
- Şehir marker’ları
- Rota çizgisi (polyline)
- Rota sırası paneli
- Özet metrikler (km, yakıt, ₺)

şeklinde gösterilir.

---

## 📌 Örnek Çıktı

Çalıştırma sonucunda örnek bir aday rota şu şekilde olabilir:

```
İstanbul → Bursa → İzmir → Denizli → Antalya → Konya → Kayseri → Ankara → Afyonkarahisar → Eskişehir → İstanbul
```

Çıktılar:
- Toplam mesafe (km)
- Tahmini yakıt (L)
- Yakıt maliyeti (₺)
- Etap etap mesafe bilgisi
- Interaktif HTML harita

---

## 📂 Proje Dosyaları

- `tsp_kurye.py` → Ana Python dosyası (solver + hesaplar + harita üretimi)
- `rota.html` → Oluşturulan interaktif harita çıktısı
- `requirements.txt` → Gerekli kütüphaneler

---

## ▶️ Kurulum

### 1) Ortam Oluşturma (Önerilir)
```bash
python -m venv venv
```

Windows:
```bash
venv\Scripts\activate
```

Mac/Linux:
```bash
source venv/bin/activate
```

---

### 2) Bağımlılıkları Kurma
```bash
pip install -r requirements.txt
```

---

## 🚀 Çalıştırma

```bash
python tsp_kurye.py
```

Çalıştırınca:
- Terminale rota ve toplam mesafe yazdırılır; yakıt ve maliyet tahminleri HTML haritada gösterilir
- Aynı klasöre `rota.html` dosyası üretilir

---

## 🗺️ Haritayı Açma

Çalıştırma sonrası oluşan dosyayı tarayıcıda açabilirsiniz:

- `rota.html`

---

## 🔍 Notlar ve Geliştirme Fikirleri

- Sezgisel arama global optimumu garanti etmez; örnek rota bağımsız olarak yeniden doğrulanmamıştır.
- Harita çizgileri gerçek yol geometrisini temsil etmez; 1,35 katsayısı yaklaşık mesafe modelidir.
- Yakıt fiyatı örnek parametredir; teslimatların tek günde yapılabilirliği modellenmemiştir.
- Çözüm bulunamaması, girdi doğrulama ve küçük örneklerde kesin çözüm karşılaştırması için testler eklenmelidir.


Bu proje bir **MVP** niteliğindedir. Aşağıdaki geliştirmelerle daha “gerçek lojistik” seviyesine taşınabilir:

- **VRP (Vehicle Routing Problem):** Çoklu kurye
- **Kapasite kısıtı:** Araç kapasitesi / paket sayısı
- **Zaman penceresi:** Teslimat saat aralığı (VRPTW)
- **Gerçek yol mesafesi:** OSRM veya Google Directions API entegrasyonu
- **CO2 emisyonu tahmini:** Yakıt üzerinden karbon hesabı

---

## 👤 Proje Sahibi

Bu proje,Veri Madenciliği / Optimizasyon derslerinde öğrenilen kavramların gerçek bir lojistik problemine uygulanması amacıyla geliştirilmiştir.

---

## 📜 Lisans

Bu proje eğitim amaçlıdır. [MIT lisansı](LICENSE) ile açık kaynak olarak paylaşılmıştır.

## Input safety
The local CLI validates coordinate ranges, matrix size, integer distances and zero diagonal, and explicitly handles missing solutions. No login is needed because this is a local algorithm, not a multi-user web service. Do not serve generated maps containing confidential locations publicly. Validation and solver execution have not yet been independently tested.
