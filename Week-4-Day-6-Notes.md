26 April 2025

# Artificial Neutral Networks ( Yapay Sinir Ağları )
* yapa sinir ağları ver türevleri günümüzde en yaygın kullanulan makine öğrenmesi modelleridir
* temlelleri 1940 yıkllara dayanmasına rağen 2010 lu yıllardan itibaren parlamıştır
* derin apların temellerini oluşturaktadır
* öğrenme ve eğitim kavramı tam olarak bu modellerde karşılığıın bulmuştur.
* yapay sinir ağları  biyolojik sinir ağlarını örnek alınarak oortaya çıkmıştır
* biyolojik sinir ağları insanlarda oldukça karışıktır
* insandaki sinir ağ yapısını takip eden yapay sinir ağları 3 katmandan oluşur

# Biyolojik Sinir Ağları
* Nöron : sinir sistemini oluşturan sinir hücreleridir.işleleri sinirsle uyarıoları elektirilsel sihnyaller biçiminde iletmektir
* Sinaps : nöronlar arasında iletişimi sağlayan bağlantılardır
* Aksiyom : nöronların sinyalleri iletmek için kullandığı uzantılardır
* Dendrit : nöronların diğer nöronlardan gelen sinyalleri almak için kullandığı uzantılardır
* Akson : nöronların diğer nöronlara sinyalleri iletmek için kullandığı uzantılardır
* Sinir hücreleri birbirleriyle sinaps adı verilen bağlantılarla iletişim kurar

### Heb Öğrenme Kuralı (1949)
* en eski ve basit öğrenme kuralıdır.
* eğer birbirine bağlu iki nöron aynı anda aynı iaşrete sahispope bu nöronlar arasındaki aplrık dğeri artılır.
* eğer birbirine bağlı iki nöron aynı anda farklı işaretlere sahipse bu nöronlar arasındaki bağlantı değeri azalır.

#### Heb Öğrenme Kuralı için eğitim algoritması
* Adım 1: Ağırlıkların başlatılması
  * Ağırlıklar genellikle rastgele değerlerle başlatılır.
* Adım 2: Girdi ve Çıkışların Belirlenmesi
  * Girdi ve çıkış verileri belirlenir.
* Adım 3: Ağırlıkların Güncellenmesi
  * Ağırlıklar, girdi ve çıkış verilerine göre güncellenir.
* Adım 4: Hata Hesaplama
  * Hata, beklenen çıkış ile elde edilen çıkış arasındaki farktır.
* Adım 5: Ağırlıkların Güncellenmesi
  * Ağırlıklar, hata değerine göre güncellenir.

* Örnek tablo:
| Girdi 1 | Girdi 2 | Çıkış |
|---------|---------|-------|
| 0       | 0       | 0     |
| 0       | 1       | 0     |
| 1       | 0       | 0     |
| 1       | 1       | 1     |



### Perceptron Modeli
* Treshold logic unit modeli öğrenmeye elverişli değildi
* 1949 yılında doanld hebb biyolojik noronlar hakkında bir görüş ortaya attı
* hebb e göre aynı sinap iki noron aynı anda etkinleştirilse bağ güçlenir ve öğrenme kolaylaşltırıldı
* bu tezi örnek alan rosenblatt 1958 yılında perceptron modelini yani öğrenilen yapay sinir ağ modeli geliştirdi.
* bu modele göre her girdi kendi ağırlığı ile çarpılır
* nu çarpımlar toplanır ve dengeleyici olarak bir bias değeri eklenir
* bulnan çıkış bir aktivasyon fonksiyonuna sokulur ve çıkış y değeri bulunur
* bu aynı zamanda ileri beslemeli bir ağ örneğidir.

# Aktivasyon Fonksiyonları
* aktivasyon fonksiyolarmı teöel görevi belirnen eşik değerler arasında bir değere çevirmektir.
* birçıj aktivasyon fonksiyonu olmasına rağmen yaygın olanları linear,sigmoid,tanh,relu , softmax ve binary step tir.

| Activation Func  | Equation                               | Derivative                             | Range   |
|------------------|----------------------------------------|----------------------------------------|---------|
| Sigmoid          | f(x) = 1 / (1 + e^(-x))                | f'(x) = f(x)(1 - f(x))                 | (0, 1)  |
| Tanh             | f(x) = (e^x - e^(-x)) / (e^x + e^(-x)) | f'(x) = 1 - f(x)^2                     | (-1, 1) |
| ReLU             | f(x) = max(0, x)                       | f'(x) = 1 (x > 0), 0 (x <= 0)          | [0, ∞)  |
| Leaky ReLU       | f(x) = x (x > 0), αx (x <= 0)          | f'(x) = 1 (x > 0), α (x <= 0)          | (-∞, ∞) |
| Softmax          | f(x_i) = e^(x_i) / Σ(e^(x_j))          | f'(x_i) = f(x_i)(1 - f(x_i))           | (0, 1)  |
| Softplus         | f(x) = log(1 + e^x)                    | f'(x) = 1 / (1 + e^(-x))               | (0, ∞)  |
| Binary Step      | f(x) = 1 (x >= 0), 0 (x < 0)           | f'(x) = 0                              | {0, 1}  |
| Linear           | f(x) = x                               | f'(x) = 1                              | (-∞, ∞) |
| Swish            | f(x) = x * sigmoid(x)                  | f'(x) = f(x) + sigmoid(x)              | (-∞, ∞) |
| ELU              | f(x) = x (x > 0), α(e^x - 1) (x <= 0)  | f'(x) = 1 (x > 0), αe^x (x <= 0)       | (-α, ∞) |
| SELU             | f(x) = λ * (x > 0 ? x : α(e^x - 1))    | f'(x) = λ * (1 (x > 0), αe^x (x <= 0)) | (-∞, ∞) |
| Piecewise Linear | f(x) = x (x > 0), 0 (x <= 0)           | f'(x) = 1 (x > 0), 0 (x <= 0)          | (-∞, ∞) |
| Gaussian         | f(x) = e^(-x^2)                        | f'(x) = -2x * e^(-x^2)                 | (0, 1)  |
| Sinusoidal       | f(x) = sin(x)                          | f'(x) = cos(x)                         | (-1, 1) |

---

## 1. Sigmoid
- **Fonksiyon:**  
  \( f(x) = \frac{1}{1 + e^{-x}} \)
- **Türev:**  
  \( f'(x) = f(x)(1 - f(x)) \)
- **Aralık:**  
  (0, 1)
- **Açıklama:**  
  Çıktıları 0 ile 1 arasında sıkıştırır. Özellikle olasılık gibi yorumlanan çıktılar için uygundur. Ancak büyük değerlerde "vanishing gradient" (kaybolan gradyan) sorununa neden olabilir.

---

## 2. Tanh (Hiperbolik Tanjant)
- **Fonksiyon:**  
  \( f(x) = \frac{e^x - e^{-x}}{e^x + e^{-x}} \)
- **Türev:**  
  \( f'(x) = 1 - f(x)^2 \)
- **Aralık:**  
  (-1, 1)
- **Açıklama:**  
  Sigmoid'e benzer ama çıktılar -1 ile 1 arasındadır. Bu, verinin merkezlenmesini sağlar ve öğrenmeyi hızlandırabilir.

---

## 3. ReLU (Rectified Linear Unit)
- **Fonksiyon:**  
  \( f(x) = \max(0, x) \)
- **Türev:**  
  \( f'(x) = 1 \ (x > 0), \ 0 \ (x \leq 0) \)
- **Aralık:**  
  [0, ∞)
- **Açıklama:**  
  Pozitif değerleri geçirir, negatifleri sıfıra kırpar. Hesaplaması basittir ve derin ağlarda çok etkilidir. Ancak negatif değerler için "ölü nöron" problemi oluşabilir.

---

## 4. Leaky ReLU
- **Fonksiyon:**  
  \( f(x) = \begin{cases} x, & x > 0 \\ \alpha x, & x \leq 0 \end{cases} \)
- **Türev:**  
  \( f'(x) = \begin{cases} 1, & x > 0 \\ \alpha, & x \leq 0 \end{cases} \)
- **Aralık:**  
  (-∞, ∞)
- **Açıklama:**  
  ReLU'nun geliştirilmiş halidir. Negatif değerler için küçük bir eğim (α) verir, böylece ölü nöron sorununun önüne geçilir.

---

## 5. Softmax
- **Fonksiyon:**  
  \( f(x_i) = \frac{e^{x_i}}{\sum_j e^{x_j}} \)
- **Türev:**  
  \( f'(x_i) = f(x_i)(1 - f(x_i)) \)
- **Aralık:**  
  (0, 1)
- **Açıklama:**  
  Çıktıları 0 ile 1 arasında normalize eder ve hepsinin toplamı 1 olur. Çok sınıflı sınıflandırma problemlerinde kullanılır.

---

## 6. Binary Step
- **Fonksiyon:**  
  \( f(x) = \begin{cases} 1, & x \geq 0 \\ 0, & x < 0 \end{cases} \)
- **Türev:**  
  \( f'(x) = 0 \)
- **Aralık:**  
  {0, 1}
- **Açıklama:**  
  Bir eşiğe göre karar verir. Ancak türevinin sıfır olması nedeniyle geriye yayılım (backpropagation) için uygun değildir.

---

## 7. Linear
- **Fonksiyon:**  
  \( f(x) = x \)
- **Türev:**  
  \( f'(x) = 1 \)
- **Aralık:**  
  (-∞, ∞)
- **Açıklama:**  
  Doğrusal bir dönüşümdür. Ancak doğrusal aktivasyonlar, ağın karmaşık öğrenme yapmasını engeller.

---

## 8. Swish
- **Fonksiyon:**  
  \( f(x) = x \times sigmoid(x) \)
- **Türev:**  
  \( f'(x) = f(x) + sigmoid(x) \)
- **Aralık:**  
  (-∞, ∞)
- **Açıklama:**  
  Google tarafından önerilmiştir. Özellikle derin sinir ağlarında iyi sonuçlar verir.

---

## 9. ELU (Exponential Linear Unit)
- **Fonksiyon:**  
  \( f(x) = \begin{cases} x, & x > 0 \\ \alpha(e^x - 1), & x \leq 0 \end{cases} \)
- **Türev:**  
  \( f'(x) = \begin{cases} 1, & x > 0 \\ \alpha e^x, & x \leq 0 \end{cases} \)
- **Aralık:**  
  (-α, ∞)
- **Açıklama:**  
  ReLU gibi çalışır ama negatif değerlerde de küçük çıkışlar verir. Böylece ağırlıkların sıfıra saplanmasını önler.

---

## 10. SELU (Scaled Exponential Linear Unit)
- **Fonksiyon:**  
  \( f(x) = \lambda \times \begin{cases} x, & x > 0 \\ \alpha(e^x - 1), & x \leq 0 \end{cases} \)
- **Türev:**  
  \( f'(x) = \lambda \times \begin{cases} 1, & x > 0 \\ \alpha e^x, & x \leq 0 \end{cases} \)
- **Aralık:**  
  (-∞, ∞)
- **Açıklama:**  
  Özellikle derin sinir ağlarında "self-normalizing" (kendi kendine normalleşen) özellik gösterir. Böylece ağı daha stabil hale getirir.

---

## 11. Piecewise Linear
- **Fonksiyon:**  
  \( f(x) = \begin{cases} x, & x > 0 \\ 0, & x \leq 0 \end{cases} \)
- **Türev:**  
  \( f'(x) = \begin{cases} 1, & x > 0 \\ 0, & x \leq 0 \end{cases} \)
- **Aralık:**  
  (-∞, ∞)
- **Açıklama:**  
  ReLU ile çok benzerdir. Sınırlı doğrusal bir yapı sunar.

---

## 12. Gaussian
- **Fonksiyon:**  
  \( f(x) = e^{-x^2} \)
- **Türev:**  
  \( f'(x) = -2x \times e^{-x^2} \)
- **Aralık:**  
  (0, 1)
- **Açıklama:**  
  Girdi değerini bir Gauss eğrisine göre dönüştürür. Belirli uygulamalarda kullanılır.

---

## 13. Sinusoidal
- **Fonksiyon:**  
  \( f(x) = \sin(x) \)
- **Türev:**  
  \( f'(x) = \cos(x) \)
- **Aralık:**  
  (-1, 1)
- **Açıklama:**  
  Girdiyi sinüs fonksiyonuna göre değiştirir. Özellikle periyodik verilerle çalışırken kullanışlıdır.

---

## 14. Softplus
- **Fonksiyon:**  
  \( f(x) = \log(1 + e^x) \)
- **Türev:**  
  \( f'(x) = \frac{1}{1 + e^{-x}} \)
- **Aralık:**  
  (0, ∞)
- **Açıklama:**  
  ReLU'nun yumuşatılmış versiyonudur. Negatif değerlerde de küçük bir çıkış verir. Bu, "ölü nöron" sorununu azaltır.

---

## 15. Swish
- **Fonksiyon:**  
  \( f(x) = x \times \text{sigmoid}(x) \)
- **Türev:**  
  \( f'(x) = f(x) + \text{sigmoid}(x) \)
- **Aralık:**  
  (-∞, ∞)
- **Açıklama:**  
  Google tarafından önerilen bir aktivasyon fonksiyonudur. Derin sinir ağlarında iyi sonuçlar verir. Özellikle derin öğrenme uygulamalarında kullanılır.

---

## 16. Gaussian
- **Fonksiyon:**  
  \( f(x) = e^{-x^2} \)
- **Türev:**  
  \( f'(x) = -2x \times e^{-x^2} \)
- **Aralık:**  
  (0, 1)
- **Açıklama:**  
  Girdi değerini bir Gauss eğrisine göre dönüştürür. Belirli uygulamalarda kullanılır.

---

## 17. Sinusoidal
- **Fonksiyon:**  
  \( f(x) = \sin(x) \)
- **Türev:**  
  \( f'(x) = \cos(x) \)
- **Aralık:**  
  (-1, 1)
- **Açıklama:**  
  Girdiyi sinüs fonksiyonuna göre değiştirir. Özellikle periyodik verilerle çalışırken kullanışlıdır.

---

#### Perceptron Öğrenme Kuramı
* petceptron öğrenme lagoritmasnın amaco poizitif girdileri ve negatif girrdileri doğru sınıflandırabilen bir karar sınırı oluşturmaktır.

#### Perceptron Öğrenme Kuramında kullanılan parametreler
* Bias: çıktı değerini kontrol edebilmeyi sağlayan sabit dğerdir. bütün girdiler sufur olduğunda sürecin hala devam edebilmesini de sğalar
* bias değeri aktivasyon fonksiyonunu sağa veya sola ötelenmesini shift sağlar
* learning rate öğrenme oranıu olarka bilinir daha sonra ayrıntıları ile anlatılacak.

#### Perceptron Öğrenme Algoritması
* **1. Başlatma**  
  - Ağırlıklar (w) ve bias (b) küçük rastgele değerlerle veya sıfırla başlatılır.
* **2. Girdi Seçimi**  
  - Eğitim veri setinden bir giriş örneği (x) seçilir.  
  - Bu örneğin doğru çıktısı (y) biliniyor olmalıdır.
* **3. Çıktıyı Hesaplama**  
  - Girdi ve ağırlıklar çarpılarak bir toplam hesaplanır:  
    z = (w . x) + b  
  - Aktivasyon fonksiyonu uygulanır (genellikle Binary Step fonksiyonu):  
    Eğer z >= 0 ise tahmin edilen çıktı (y^) = 1,  
    Eğer z < 0 ise tahmin edilen çıktı (y^) = 0.
* **4. Hata Hesaplama**  
  - Gerçek çıktı (y) ile tahmin edilen çıktı (y^) arasındaki hata hesaplanır:  
    Hata = y - y^
* **5. Ağırlık ve Bias Güncelleme**  
  - Eğer hata sıfır değilse, ağırlıklar ve bias güncellenir:  
    w = w + (öğrenme oranı × hata × x)  
    b = b + (öğrenme oranı × hata)
* **6. Tüm Veriler İçin Tekrarlama**  
  - Tüm eğitim verileri üzerinde bu işlem adım adım uygulanır.  
  - Eğer hata yapan örnek kalmazsa veya maksimum epoch sayısına ulaşılırsa durulur.
* **7. Modelin Eğitimi Tamamlanır**  
  - Eğitim bittiğinde perceptron, verilen verileri doğru şekilde sınıflandırmayı öğrenmiş olur.
