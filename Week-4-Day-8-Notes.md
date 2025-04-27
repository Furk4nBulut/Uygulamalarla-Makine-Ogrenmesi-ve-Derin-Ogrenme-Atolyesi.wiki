# Deep Learning ( Derin Öğrenme ) Nedir?
* derin öğrenme ypaay sinir ağalrının haliyle yapay zekanı bir alt dalıdır
* aslında çok katmanlı yapay sinir ağlarına verilen isimdir.
* büyük miktarda veri ile çalışmak için ideal bir yapıdadır.
*şu anda ypay zeka ile ypaılan çalışmaların büyük bölümü derin ağlar ileyapılmaktadır.
* yapay sinir ağlarında olan epştşim öğrenme test gibi kavramların tamamı ve daha faszlası derin öğrenmeye transfer olmuştur
* makine öğrenmesinin büyük veri karsısındaki başarımınn istenilen seviyelerde omamasından dolayı 2010 yılından itibaren derin öğrenme ile ilgili çalışmalar hız kazanmıştır.

## Derin Öğrenme Teknik Meseleler
* derin öğrenme mimarisi bir yapay sinir ağıdır o yüzden bunları birbirine raki olarak değilde çok iyi bir gikrin dajice gelişirilmiş hali olarak tanımlamalı.
* klasik yapay sinir ağı giriş ve çıkış katmanları arasına 1 2 g,zli katman varken derin ağlarca bu  sayı binlerce onlarca seviyesinde olabilmektedir.
* gizi katmanların önemini kabaca anlatmak fgerkeirse 1 2 gizli katman kış ve insanu birbriniden ayırt wedevilrken biraz daha gizli katman koyduğunda kışların alt familyasını ayırt eder daha da eklersen cinslerini daha da eklersen türleri ayırtadebekirsin.
* ancak unutulmamalıdır ki her katman sistem kaynaklaru öin fazladan yüktür
* o yüzden katman dengelemesi iy yapılmalıdr
* katman sayısı artıkça performans kritine göre başarım artar gibi bir genelleme yoktur
* genel presibimz basit düşün basitle başla.
* tek bir doğru yoktur doğruya ulaşılabilecek bir çok yol vardır.

### Peki derin öğrenme için neden bu kadar beklendi
* a) yetersiz veri setleri
* b) birçok matematiksel hesala ve fonksi,yonun yetresiz kalması
* c) donanısal yetersizlikler ( düşük ram, düşük cpu dar veriyolları GPU)

## Derin öğrenme nasıl çalsıır?
* derin öğrenme bir çok katmanlı yapay sinir ağlarıdır
* giriş katmanı gizli katmanlar ve çıkış katmanı vard
geri besemeli olarka ağırlıkları geriye doğrı giderek değiştirlme yöneti ile çalısır
* ödül ceza yöntemine göre ağırlıklar değiştirlerek model dengelerinir
* diğer özelikleri yapay sinir ağları ile benzerlik göstermektedir.
* çok fazla hidden layer ( derinlik buradan geliyor ) bir yapay sinir ağıdır.
* ilk olarak rastgele ağırlıklar verilerek katmanlar oluştururlurç
* daha sonra gerçek veriler katmanlardan geçerek tahmin değerlerini ortaya çıakrır
* gerçek hedefler tahminlerle birlikte kayıp fonksyunna eklenerek bir akyıp ğunaı belirlenir ve bu kayıp puanına göre optimize edici fonksiyon ile ağrılıklar yeniden hesaplanur
* kayıp skorunu loss skorunu en düşük olduğu yere kadar işlemler tekrarlanır.

## Derin öğrenmede eğitim aşaması
* sıfıran öğrenme: ağırlıklar rastgele alnarak sıdıedan model eğitimi yspılır. Daha uzun eğitim zamanı gerektiri
* transfer learning bnenzer bir problemin çözümüne yönelik bir modelin mimarisi parametreleri ve ağırlıklarını kendi problemimizin çözümü için aktarılması udurmudur7
* özellik çıkarımı sınıflandırma regreasyon amaçlar aolmadan sadece verisetine ait özelik çıkarma işlemidir.

## Bazı derin öğrenme mimarileri
* CNN: Convolutional Neural Network
* RNN: Recurrent Neural Network
* LSTM: Long Short Term Memory
* GAN: Generative Adversarial Network
* VAE: Variational Autoencoder
* Transformer
* BERT: Bidirectional Encoder Representations from Transformers
* GPT: Generative Pre-trained Transformer

# Convolution ( Evrişim ) Nedir?
* matematikte ve özellike fonksiyonel analizde konvolüsyon ya da evrişim bir fonksiyon şeklinin başka fonksiyon tarafından nasıl modifiye edildiğini göster  bir integral işlemdir. bi f ile fonksiyonun konvolüsoynu .(f*g) ile gösteririz.