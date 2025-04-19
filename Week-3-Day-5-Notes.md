19 April 2025  
Week 3 Day 5  

Tüm bu yazılanlar GitHub wiki için uygun formatta yazılacaktır.  

# Unsupervised Learning (Gözetimsiz Öğrenme)  

## Unsupervised Learning (Gözetimsiz Öğrenme)  
* Unsupervised learning, etiketlenmemiş verilerle çalışan bir makine öğrenimi yaklaşımıdır.  
* Bu yöntemler, veri setindeki yapıları ve ilişkileri keşfetmek için kullanılır.  
* Verinin içsel yapısını anlamak, veri noktalarını gruplandırmak, benzerlikleri ve farkları ortaya çıkarmak için kullanılır.  
* Örnek kullanım alanları:  
  * Müşteri segmentasyonu  
  * Anomali tespiti  
  * Veri sıkıştırma  
  * Boyut azaltma  
  * Veri keşfi  

## Clustering (Kümeleme)  
* Kümeleme, veri noktalarını benzerliklerine göre gruplandırma işlemidir.  
* Her bir grup içindeki veriler birbirine daha yakındır.  
* Yöntemler:  
  * K-Means: Veri noktalarını k sayıda küme ile böler. Her nokta en yakın küme merkezine atanır.  
  * Hierarchical Clustering: Veri noktalarını hiyerarşi içinde kümeler. Ağaç yapısı içinde dendrogram olarak gösterir.  
  * DBSCAN: Yoğunluk tabanlı bir yöntemdir. Yoğun bölgelerdeki veri noktalarını kümelemeye çalışır ve düşük yoğunluktaki bölgeleri ayr��k değer olarak işaretler.  

## Dimensionality Reduction (Boyut Azaltma)  
* Boyut azaltma, veri setindeki özellik sayısını azaltarak veriyi daha yönetilebilir ve anlamlı hale getirme işlemidir.  
* Yöntemler:  
  * PCA (Principal Component Analysis): Verinin varyansını en iyi açıklayan yeni özellik temelleri oluşturur ve veriyi bu yeni özelliklerle projekte eder.  
  * t-SNE (t-Distributed Stochastic Neighbor Embedding): Yüksek boyutlu veriyi iki veya üç boyuta indirgerken veri noktalarının komşuluk ilişkilerini korur.  

## Özellik Öğrenme  
* Autoencoder: Veriyi sıkıştırarak ve yeniden inşa ederek önemli özellikleri öğrenir. Genellikle boyut azaltma ve özellik mühendisliği için kullanılır.  
* Principal Component Analysis: Özellik mühendisliği ve veri özetleme için kullanılır.  

## Anomali Tespiti  
* İstatistiksel yöntemler: Verinin normal dağılımına göre aykırı değerleri tespit eder.  
* Yoğunluk tabanlı yöntemler: DBSCAN gibi algoritmalar, veri yoğunluğunu kullanarak aykırı değerleri belirler.

# Clustering ( Kümeleme )

