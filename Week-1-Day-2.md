6 April 2025
Week 1 Day 2

Preprocessing
Eksik veri imputasyonu ( imputation ) SimpleImputer

imputasyon ( Doldurma) nedir?
Eksik verilerin yerine tahmin edilen veya hesaplnana değerler koyma işlemidir.
Amaç: Veri kaybını önlemek,modelin daha iyi performans göstermesini sağlamak.

SimpleImputer kullanımı
* scikitlearn kütüphanesinden SimpleImputer sınıfını kullanarak eksik verileri doldurabiliriz.
* Eksik verileri ortalama medyan veya en sık değer mod ile doldurabilir.
*  Sayısal ve kategorik veriler için gfarklı statejiler uygulanabilir.
*  strategy parametresi ile doldurma yönntemi belirlenir:
  * mean: Ortalama ile doldurma ( sayısal veriler için)
  * median: Medyan ile doldurma ( sayısal veriler için)
  * most_frequent: En sık değer ile doldurma ( kategorik veya sayısal veriler için)
  * constant: Sabit bir değer ile doldurma ( sayısal veya kategorik veriler için)
* fill_value parametresi, constant seç,ldiği zaman dolduraak olan değeri belirler


Veri Dönüşümü ( Transformation )
* mevcut özellikler kullanılarak yeni özellikler oluşturma işlemidir.
* Amaç: Modelin karmaşıklığını artırmaki veri setinde bulunmaya ilkileri ortaya çıkarmak.
* modelin çğrenme kapasitesini artırır.

Veri Dönüşümü ( Transformation ) - PolynomialFeatures
* Özelliklerin polinomlarını oluşturur.
* Özelliklerin çarpımlarını ve kuvvetlerini oluşturur.
* Özelliklerin etkileşimlerini yakalar. 

Veri Dönüşümü ( Transformation ) - FunctionTransformer
* Kullanıcı tanımlı bir fonksiyonu veri setine uygular.
* Logaritmik üstel veya trigionmetrik dföünüşmler gibi özel durumlarda kullanılır.
* func parametresi ile uygulanacak fonksiyon belirtlir.

Veri Dönüşümü ( Transformation ) - Karşılaştırma
* PolynomialFeatures: Mofrlein karşmaşılpını artırmak için pılinem özellikleri ouşturur.
* function transformer verilere özel fonksiyonlar uyugularayak özel dönüşümler sağlar.

Özellik Seçimi ( Feature Selection )
* Model içim en önemli özellikleri belirleme ve geri kalanları eleme işlemidir.
* Neden önemli:
  * Modelin performansını artıtır.
  * Eğitim süresini kısaltır.
  * Aşırı öğrenmeyi ( overfitting ) azaltır.
  * Veri setinin anlaşılabilirliğini sağlar.

Özellik Seçimi ( Feature Selection ) - Varyans Eşiği ( VarianceThreshold )
* varyansı belirli bir eşiğin aktubda olan özelliğikleri kaldırır.
* sabit veya neredeeyse sabit değelere sahip özellikleri temizlemek için kullanılır.
* Varyans değeri düşük olan özellikler modelin öğrenmesine pek bir katkı sağlamaz.

Özellik Seçimi ( Feature Selection ) - Korelasyon Tabanlı Öznitelik Seçimi ( SelectKBest )
* hedef değikenle yüksek korelasyona sahip özellikleri seçer
* çoklu doğrısalık sorunun azaltmaya yardımcı olur
* özellikler arasıdnki doğrsul illiki ölçülür
* veri setindeki hedef değişken ile diğer değerlerin arasındaki korelasyon matrisi bulunur
* istenilen korelasyon değerine göre değikenler seçilir veya elenir.

Özellik Seçimi ( Feature Selection ) - SelectFromModel
* bir makine öğreniim modelinin özellik önemine göre seçilim ypar
* regresyon modellerini lasso ridge veya ağac tabanlı modeller randorm forest kullanılabilir.
* Modelin en iyi sonuç verdiği değişkenler tutulur.

Özellik Seçimi ( Feature Selection ) - Karşılaştırma
* Varyans Eşiği: Düşük varyansa sahip özelliklerri temizler.
* Koreslasyon tabanlı öznitelik seçimi hedef değilkenle yüksek korelasyona sahip değişkenler seçilir.
* SelectFromModel: Modelin özellik önemine göre seçim yapar.

