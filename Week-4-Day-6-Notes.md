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