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
  * DBSCAN: Yoğunluk tabanlı bir yöntemdir. Yoğun bölgelerdeki veri noktalarını kümelemeye çalışır ve düşük yoğunluktaki bölgeleri ayrık değer olarak işaretler.
  * Hierarchical Clustering: Veri noktalarını hiyerarşi içinde kümeler. Ağaç yapısı içinde dendrogram olarak gösterir.  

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

# Clustering (Kümeleme)  

## K-Means Kümeleme  
* K-Means, veriyi k sayıda küme veya gruba ayırmayı amaçlayan bir algoritmadır.  
* Çalışma prensibi:  
  * **Küme sayısı belirleme**: İlk olarak kullanıcı belirli bir k sayıda küme sayısı seçer.  
  * **Başlangıç merkezleri**: Rastgele k merkez (centroid) seçilir.  
  * **Atama adımı**: Her veri noktası en yakın merkezle ilişkilendirilir.  
  * **Güncelleme adımı**: Her küme için merkez, kümeye ait noktaların ortalaması alınarak güncellenir.  
  * **Tekrarlama**: Atama ve güncelleme adımları, merkezlerin değişmediği veya çok az değiştiği noktaya kadar tekrar edilir.

### K-Means Kümeleme - Özellikler ve Kullanım
* **Özellikler**:
  * Basit ve hızlı: Genellikle büyük veri setleri için uygundur.
  * Küme sayısı belirlenmeli: K önceden belirlenmelidir.
  * Hassasiyet: Başlangıç merkezlerine duyarlıdır ve yerel minimumlara takılabilir.
* **Kullanım alanları**: 
  * Pazar segmentasyonu
  * Görüntü sıkıştırma
  * Belirli özelliklere göre veri gruplama

### K-Means Kümeleme - Küme Seçme - Dirsek Metodu
* **Dirsek yöntemi (Elbow Method)**:
  * Farklı küme sayıları için küme içi varyans hesaplanır ve küme sayısına karşı inertia grafiği çizilir.  
  * Grafiğin dirsek noktası, küme sayısı artışının getirisinin azaldığı ve küme sayısının daha fazla artmasının anlamlı bir iyileşme sağlamadığı noktayı gösterir.

### K-Means Kümeleme - Küme Seçme - Siluet Analizi
* **Siluet analizi**:
  * Her bir veri noktasının siluet değeri hesaplanır.
  * Siluet değeri, bir veri noktasının kendi kümesindeki diğer noktalara olan uzaklık ortalamasının, diğer kümelerdeki en yakın noktaya olan ortalama uzaklığa oranıdır. Siluet değeri -1 ile +1 arasında değişir.
  * **1**'e yakın değerler iyi kümelemeyi, **0**'a yakın değerler belirsiz kümelemeyi ve **-1**'e yakın değerler yanlış kümelemeyi gösterir.

## Hiyeraşik Kümeleme