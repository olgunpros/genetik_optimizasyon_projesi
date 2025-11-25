# Genetik Algoritma ile Optimizasyon Projesi

Bu proje, **Yapay Zeka Sistemleri** dersi kapsamında, kısıtlı bir optimizasyon problemini çözmek amacıyla **Genetik Algoritma (GA)** kullanılarak geliştirilmiştir. Proje, belirli bir amaç fonksiyonunu, verilen kısıtlar altında maksimize eden en uygun $x_1$ ve $x_2$ değerlerini bulmayı hedefler.

## 👨‍💻 Öğrenci Bilgileri

* **Adı Soyadı:** Olgun BİNGÖL
* **Okul Numarası:** 2212729011
* **Ders:** Yapay Zeka Sistemleri

## 📝 Problem Tanımı

Projede aşağıdaki matematiksel model optimize edilmiştir:

* **Amaç Fonksiyonu:**
    $$Maximize: f(x_1, x_2) = 6x_1 + 4x_2 - 0.1x_1^2$$

* **Kısıtlar:**
    1.  $10 \le x_1 \le 45$
    2.  $0 \le x_2 \le 90$
    3.  $x_1 + 0.5x_2 \le 60$
    4.  $x_2 \ge 15$

## ⚙️ Kullanılan Yöntemler ve Algoritma Yapısı

Bu projede Python dili kullanılarak "sıfırdan" (scratch) bir genetik algoritma kodlanmıştır. Kullanılan temel mekanizmalar şunlardır:

* **Kodlama:** Reel sayı kodlaması (Real-value encoding).
* **Seçilim (Selection):** Turnuva seçimi (Tournament Selection).
* **Çaprazlama (Crossover):** Aritmetik çaprazlama (Arithmetic Crossover).
* **Mutasyon:** Rastgele değer değiştirme (Random Resetting).
* **Elitizm:** Her jenerasyondaki en iyi 2 birey korunarak bir sonraki nesle aktarılır.
* **Ceza Yöntemi:** Kısıtları sağlamayan bireylerin uygunluk (fitness) değeri -100 olarak atanarak elenmeleri sağlanır.

## 🚀 Kurulum ve Çalıştırma Yönergeleri

Projenin kendi bilgisayarınızda çalışması için aşağıdaki adımları izleyebilirsiniz.

### 1. Gereksinimler
Projenin çalışması için bilgisayarınızda **Python 3.x** ve aşağıdaki kütüphanelerin yüklü olması gerekir:
* `matplotlib` (Grafik çizimi için)
* `jupyter` (Notebook dosyasını açmak için)

### 2. Kurulum
Projeyi klonlayın:
```bash
git clone [https://github.com/olgunpros/genetik_optimizasyon_projesi.git](https://github.com/olgunpros/genetik_optimizasyon_projesi.git)
cd genetik_optimizasyon_projesi
