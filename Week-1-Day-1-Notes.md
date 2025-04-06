5 April 2025 
Week 1 - Day 1
# Veri Ön İşleme Kavramları (Data Preprocessing)

## NumPy ve Pandas Temelleri

### Axis Kavramı
- `axis=0`: İşlemler **dikey** (satırlar ücerinde) yapılır.
- `axis=1`: İşlemler **yatay** (sütunlar ücerinde) yapılır.

### Veri Yapıları
- **Series**: Pandas'ta tek boyutlu veri yapısıdır. Python'daki listelere benzer ama indeksleme yetenekleri daha güçlüdür.
- **DataFrame**: Pandas'ta iki boyutlu (tablolar gibi) veri yapısıdır. Satır ve sütunlardan oluşur.

---

## Scikit-learn ile Ölçekleme (Scaling) ve Normalizasyon (Normalization)

### `StandardScaler`
Veri setini standartlaştırır:
- Ortalaması 0, standart sapması 1 olacak şekilde dönüşüm yapar.
- Formül:  
  \[
  z = \frac{(x - \mu)}{\sigma}
  \]

### `MinMaxScaler`
Veri değerlerini belirli bir aralığa (genelde 0 ile 1) dönüştürür.
- Formül:  
  \[
  x_{norm} = \frac{(x - x_{min})}{(x_{max} - x_{min})}
  \]

### `Normalizer`
Her örneği (satırı) birim vektöre dönüştürür. Satır bazında çalışır.

#### L1 Normu
- Mutlak değerlerin toplamı 1 olacak şekilde ölçekler.
- Formül:  
  \[
  \|x\|_1 = \sum |x_i|
  \]

#### L2 Normu
- Karelerinin toplamının karekökü 1 olacak şekilde ölçekler.
- Formül:  
  \[
  \|x\|_2 = \sqrt{\sum x_i^2}
  \]

---

## Kategorik Verilerin Kodlanması (Encoding)

### One-Hot Encoding
- Her kategori için ayrı bir sütun oluşturur.
- Kategori varsa 1, yoksa 0 yazar.
- Örnek:
  ```
  Renk: Kırmızı, Mavi, Yeşil
  ->
  Kırmızı: [1, 0, 0]
  Mavi:    [0, 1, 0]
  Yeşil:   [0, 0, 1]
  ```

### Label Encoding
- Her kategoriye bir sayı atanır.
- Sıralı olmayan kategorilerde yanlılık yaratabilir.
- Örnek:
  ```
  Kırmızı -> 0
  Mavi -> 1
  Yeşil -> 2
  ```

### Ordinal Encoding
- Kategoriler sıralıysa kullanılır (düşük < orta < yüksek gibi).
- Sayılar sıralamaya göre atanır.
- Örnek:
  ```
  Düşük -> 0
  Orta -> 1
  Yüksek -> 2
  ```

---

📌 **Not:** Kategorik verilerle çalışırken doğru kodlama yöntemini seçmek modelin doğruluğu açısından çok önemlidir.