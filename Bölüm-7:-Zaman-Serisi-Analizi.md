# **[ZAMAN SERİSİ ANALİZİ](#zaman-serisi-analizi)**

Zaman serileri, istatistik ve Veri Bilimi\'ndeki temel sorunlardan bazılarıdır. Bir veri; gün, ay ve yıl gibi zamanla sınırlı bir öznitelikte örneklendiğinde bir zaman serisi haline gelir ve bu da ona içsel bir düzen verir.

## **[Zaman Serisi Verisi (Time Series Data)](#zaman-serisi-verisi)** 
Zamanla değişen ve genellikle belirli aralıklarda sıralı toplanan veriler. 

***Örnek:*** Günlük trafik hacmi (her saat için geçen araç sayısı), bir şehrin aylık sıcaklık ölçümleri, aylık satışlar, hisse senedi fiyatları, sensör verisi analizi.

## **[Zaman Serisi Bileşenleri](#zaman-serisi-bileşenleri)**

**- Durağanlık (Stationarity) :** Serinin istatistiksel özelliklerinin zaman içinde değişmemesidir. Yani, serinin ortalaması, varyansı ve kovaryansı zaman boyunca değişmez. Durağan bir zaman serisi, tahmin modellerinin daha doğru ve güvenilir olmasını sağlar.


![image](https://github.com/user-attachments/assets/f9cffaab-192d-4618-a709-70e0bad4a4dd)


**- Trend :** Zaman serisindeki yavaş, uzun vadeli değişimleri ifade eder. Bir serinin uzun bir süre boyunca nispeten daha yüksek veya daha düşük değerlere hareketini gösteren verilerdeki bir modeldir. Başka bir deyişle, zaman serisinde artan veya azalan bir eğim olduğunda bir trend gözlenir.
**Yolcu sayısı zaman serisine baktığımızda yukarı yönlü bir trend olduğunu gözlemlemekteyiz.**


![image](https://github.com/user-attachments/assets/44829130-63b4-4f7c-b931-dfbb4972f94b)



**- Mevsimsellik (Seasonality) :** Zaman serisinin belirli bir davranışı belirli periyotta tekrar etmesi durumuna denir. Mevsimsellik, trend bileşeninden bağımsızdır ve bazen durağanlık analizinde dikkate alınması gerekebilir. Bayramlarda, yılbaşında ve sevgililer gününde, tüketicilerin satın alma davranışındaki değişikliklerde gözlemlenir.


![image](https://github.com/user-attachments/assets/ef19252a-c06a-4ec3-b01c-527d4d76eaa3)


**- Döngüsellik (Cycle) :** Dış etkilerden kaynaklanan uzun vadeli dalgalanmaları temsil eder. Kısmi mevsimsellik barındırır ancak yapısal nedenlerle konjektürel etkilerle değişir.

Mevsimsel döngüler bir takvim yılı içinde gözlenirken, düşük işsizlik oranları nedeniyle artan satışlar gibi döngüsel etkiler bir takvim yılından daha uzun zaman dilimlerini kapsayabilir.

Dalgalanmalar sabit bir frekansta değilse, döngüseldir; sıklık değişmiyorsa ve takvimin bazı yönleriyle ilişkiliyse, model mevsimseldir. Genel olarak döngülerin ortalama uzunluğu, mevsimsel modelin uzunluğundan daha uzundur ve döngülerin büyüklükleri, mevsimsel modellerin büyüklüklerinden daha değişken olma eğilimindedir.


## **[Zaman Serisi Tahmini](#zaman-serisi-tahmini)** 
Geçmiş verileri alıp gelecekteki değerleri tahmin etme sürecidir.


## **[ARIMA](#arıma)** 
ARIMA modeli, gelecekteki değerleri tahmin etmek için geçmiş değerleri kullanan bir doğrusal model sınıfıdır. ARIMA, Autoregressive Integrated Moving Average (Otoregresif Entegre Hareketli Ortalama) anlamına gelir ve bu tekniklerin her biri nihai tahmine katkıda bulunur.


## **[Otoregresif (AR)](#otoregresif)** 
Bir otoregresyon modelinde, ilgi duyulan değişkeni, o değişkenin geçmiş değerlerinin doğrusal bir kombinasyonunu kullanarak tahmin ederiz. Otoregresyon terimi, değişkenin kendisine karşı bir regresyonu olduğunu belirtir. Yani, hedef değişkenin gecikmeli değerlerini, gelecek için değerleri tahmin etmek üzere girdi değişkenlerimiz olarak kullanırız. 
p mertebesindeki bir otoregresyon modeli şöyle görünecektir:

                             m ~t~ = ~0~ + ~1~ m ~t-1~ + ~2~ m ~t-2~ + ~3~ m ~t-3~ +...+ ~p~ m ~t-p~


Yukarıdaki denklemde, m\'nin şu anda gözlenen değeri, geçmiş p değerlerinin doğrusal bir fonksiyonudur. \[ 0, p\], eğitimden sonra belirlenen regresyon katsayılarıdır. p\'nin optimum değerlerini belirlemek için bazı standart yöntemler vardır ; bunlardan biri, Otokorelasyon ve Kısmi Otokorelasyon fonksiyon grafiklerini analiz etmektir. 


Otokorelasyon fonksiyonu (ACF), aynı değişkenin mevcut ve geçmiş değerleri arasındaki korelasyondur. Ayrıca, değerlerin doğrudan bir etkiden ayrı olarak zamanla taşındığı çeviri etkisini de dikkate alır. Örneğin, 2 gün önceki petrol fiyatları 1 gün önceki ve sonunda bugünkü fiyatları etkileyecektir. Ancak 2 gün önceki petrol fiyatları da ACF\'nin ölçtüğü bugün üzerinde bir etkiye sahip olabilir.


Öte yandan Kısmi Otokorelasyon (PACF) yalnızca geçmiş değerler ile mevcut değerler arasındaki doğrudan korelasyonu ölçer. Örneğin, PACF yalnızca 2 gün önceki petrol fiyatlarının bugün üzerindeki etkisini ölçer ve hiçbir çeviri etkisi olmaz.


ACF ve PACF grafikleri, geçmiş değer bağımlılığını belirlememize yardımcı olur ve bu da AR\'de p\'yi çıkarmamıza yardımcı olur.


## **[Entegre (I)](#entegre)** 
Entegre, verileri durağan hale getirmek için uygulanması gereken herhangi bir farkı temsil eder. Verilerde durağanlığı kontrol etmek için bir dickey-fuller testi (aşağıdaki kod) çalıştırılabilir ve ardından farklı fark faktörleriyle deneyler yapılabilir. Bir fark faktörü, d=1, iemt-mt-1 gecikmesi anlamına gelir. Orijinal ve fark verilerinin bir grafiğine bakalım.

                                                             
![image](https://github.com/user-attachments/assets/ee2b06d2-34c5-4bfe-8416-8ac24d35e13a)

*Orijinal*
 


![image](https://github.com/user-attachments/assets/e553b204-aa6e-4408-9e96-76421da581b8)

*d=1 uygulandıktan sonra*



Aralarındaki fark açıktır. Fark aldıktan sonra orijinalden önemli ölçüde daha durağan olduğunu ve ortalamanın ve varyansın yıllar boyunca yaklaşık olarak tutarlı olduğunu görebildik.


## **[Hareketli Ortalama (MA)](#hareketli-ortalama)** 
Hareketli ortalama modelleri,  gelecekteki değerleri tahmin etmek için regresyon benzeri bir modelde geçmiş değerler yerine geçmiş tahmin hatalarını kullanır.

Hareketli ortalama modeli aşağıdaki denklemle gösterilebilir:

                                m ~t~ = ~0~ + ~1~ e ~t-1~ + ~2~ e ~t-2~ + ~3~ e ~t-3~ +...+ ~q~ e ~t-q~

Buna MA(q) modeli denir . Yukarıdaki denklemde, e bir hata olarak adlandırılır ve model ile hedef değişken arasındaki rastgele kalıntı sapmalarını temsil eder. e yalnızca modele uydurulduktan sonra belirlenebildiğinden ve aynı zamanda bir parametre olduğundan bu durumda e gözlemlenemeyen bir parametredir . Bu nedenle, MA denklemini çözmek için OLS yerine Maksimum Olasılık Tahmini gibi yinelemeli teknikler kullanılır.


**Python Örneği:**
```python
from statsmodels.tsa.arima.model import ARIMA

# Örnek satış verileri (aylık)
sales_data = [250, 270, 300, 320, 310, 280, 260, 275, 290, 310, 340, 360]

# ARIMA modeline uyun
model = ARIMA(sales_data, order=(1, 1, 1))
model_fit = model.fit()

# Önümüzdeki 6 ayı tahmin edin
tahmin = model_fit.forecast(steps=6)
print(tahmin)

```


 **Avantajları :**
-   Mevsimsel olmayan verilerle kısa ve orta vadeli tahminler için iyi çalışır.
-   Sabit veriler için idealdir (gerekirse farkları alınarak).
 
 **Sınırlamalar :**
-   Mevsimselliği doğrudan ele alamayız.


## **[SARIMA](#sarıma)** 
SARIMA, Mevsimsel-ARIMA anlamına gelir ve tahmine mevsimsellik katkısını içerir. Mevsimselliğin önemi oldukça açıktır ve ARIMA bu bilgiyi örtük olarak kapsamayı başaramaz.
 
Modelin Otoregresif (AR), Entegre (I) ve Hareketli Ortalama (MA) kısımları ARIMA\'nınkiyle aynı kalır. Mevsimselliğin eklenmesi SARIMA modeline sağlamlık katar. Şu şekilde temsil edilir: 

![image](https://github.com/user-attachments/assets/45d03dc3-1838-4514-a9fc-5fd6ed1aaa8a)


Burada m, yıl başına gözlem sayısıdır. Modelin mevsimsel kısımları için büyük harfli gösterimi, modelin mevsimsel olmayan kısımları için küçük harfli gösterimi kullanırız. 
ARIMA\'ya benzer şekilde, modelin mevsimsel bölümleri için P,D,Q değerleri verilerin ACF ve PACF grafiklerinden çıkarılabilir.

**Python Örneği:**
```python
# statsmodels.tsa.statespace.sarimax adresinden SARIMAX'ı içe aktarın
from statsmodels.tsa.statespace.sarimax import SARIMAX
# Örnek havayolu yolcu verileri (aylık)
passenger_data = [112, 118, 132, 129, 121, 135, 148, 148, 136, 119, 104, 118]
# SARIMA modeline uydur
model = SARIMAX(passenger_data, order=(1, 1, 1), season_order=(1, 1, 1, 12))
model_fit = model.fit()
# Önümüzdeki 12 ayı tahmin et
tahmin = model_fit.forecast(steps=12)
print(tahmin)

``` 


 **Avantajları :** 
-   ARIMA\'nın yapamadığı mevsimselliği etkin bir şekilde yönetiyor.
-   Mevsimsel desenlerin mevcut olduğu uzun vadeli tahminler için uygundur .
 
 **Sınırlamalar :**
-   Ek mevsimsel bileşenler nedeniyle ARIMA\'dan daha karmaşıktır.
-   Hem mevsimsel hem de mevsimsel olmayan parametrelerin dikkatli bir şekilde ayarlanmasını gerektirir.



## **[SARIMAX](#sarımax)** 
SARIMAX, dışsal değişkenlere (X) izin vererek SARIMA\'yı geliştirir , yani zaman serisini etkileyebilecek dış faktörleri içerir. Bu, özellikle pazarlama harcamaları, enflasyon oranları veya promosyonlar gibi faktörlerin hedef değişkeni etkilemesi durumunda faydalıdır.



**Python Örneği:**
```python
# numpy'ı np olarak
import numpy as np
# statsmodels.tsa.statespace.sarimax'tan SARIMAX'ı içe aktarın
from statsmodels.tsa.statespace.sarimax import SARIMAX
# Örnek satış ve reklam verileri (haftalık)
satış_verileri = [200, 210, 220, 215, 230, 240, 250, 245, 255, 260]
reklam_harcaması = [50, 55, 60, 58, 65, 70, 72, 68, 75, 80]
# SARIMAX modeline uyum sağlayın (dışsal değişken: reklam_harcaması)
model = SARIMAX(satış_verileri, exog=reklam_harcaması, order=(1, 1, 1), seasonal_order=(1, 1, 1, 52))
model_fit = model.fit()
# Gelecekteki reklam harcamaları dahil olmak üzere önümüzdeki 10 haftayı tahmin edin
future_ad_spend = np.array([82, 85, 88, 90, 92, 95, 98, 100, 102, 105])
tahmin = model_fit.forecast(steps=10, exog=future_ad_spend)
print(tahmin) 

```

  **Avantajları :**
-   Zaman serisini etkileyen dış faktörleri hesaba katar.
-   Ek değişkenlerin (hava durumu veya pazarlama kampanyaları gibi) hedef değişkeni etkilediği durumlarda tahmin yapmak için idealdir.

 **Sınırlamalar :**
-   Detaylı bilgi ve dış değişkenlerin mevcudiyetini gerektirir.
-   ARIMA veya SARIMA\'ya kıyasla akordu daha karmaşıktır.



## **[Prophet](#prophet)** 
Prophet, Facebook tarafından geliştirilen son derece otomatik, kullanıcı dostu bir araçtır. Trend, mevsimsellik ve tatilleri modellemede mükemmeldir. Prophet, bir zaman serisini otomatik olarak trend, mevsimsel ve tatil bileşenlerine ayırır ve bu da onu tatiller ve düzensiz trendler gibi olayları yönetmesi gereken iş kullanıcıları için ideal hale getirir.
 


**Python Örneği:**
```python
from fbprophet import Prophet
import pandas as pd
# Örnek günlük web sitesi trafiği verileri
data = {'ds': ['2021-01-01', '2021-01-02', ..., '2023-12-31'],
        'y': [120, 135, ..., 300]}
df = pd.DataFrame(data)
# Prophet modelini başlat ve uydur
model = Prophet()
model.add_seasonality(name='daily', period=1, fourier_order=3)
model.add_country_holidays(country_name='US')
model.fit(df)
# Önümüzdeki 90 günü tahmin et
future = model.make_future_dataframe(periods=90)
prediction = model.predict(future)
print(forecast[['ds', 'yhat']].tail(90)) 

```

 **Avantajları :** 
-   Mevsimsellik, trendler ve tatillerin otomatik olarak yönetilmesi.
-   **Kullanımı kolay :** Prophet, birçok adımı otomatikleştirerek tahminlemeyi basitleştirir.
-   Eksik verileri ve aykırı değerleri iyi idare eder.

 **Sınırlamalar :** 
-   Kısa vadeli tahminlerde ARIMA veya SARIMAX kadar doğru olmayabilir.
-   Dışsal değişkenler içeren karmaşık ilişkileri ele alma konusunda sınırlıdır.





| Model | Mevsimsellik | Dışsal Değişkenler | Kullanım Kolaylığı | En İyi Kullanım Alanı | Örnek Kullanım Alanı |
|-------|-------------|---------------------|-------------|---------------|------------------|
| ARIMA | Hayır | Hayır | Orta | Mevsimsel olmayan, durağan veriler | Mevsimsellik içermeyen aylık satış tahmini |
| SARIMA | Evet (mevsimselliği yönetir) | Hayır | Karmaşık | Mevsimsel veri, uzun vadeli tahminleme | Mevsimsel zirveler içeren hava yolu yolcu tahmini |
| SARIMAX | Evet (mevsimselliği yönetir) | Evet | Karmaşık | Mevsimsel veri ve dış faktörler | Reklam harcamalarını içeren haftalık satış tahmini |
| Prophet | Evet (birden fazla mevsimsellik) | Sınırlı | Kolay | Düzensiz trendler, tatil günleri içeren veriler | Kara Cuma gibi tatilleri içeren günlük web trafiği tahmini |





## **[ÖZET](#özet)**


ARIMA, SARIMA, SARIMAX ve Prophet zaman serisi tahmini için güçlü modellerdir, ancak her biri belirli veri türlerine ve tahmin ihtiyaçlarına uygundur. ARIMA ve SARIMA geleneksel tahmin görevleri için harikadır ancak dikkatli parametre ayarlaması gerektirir ve durağan verileri varsayar. SARIMAX, dışsal değişkenlere izin vererek daha esnektir, Prophet ise trend ve mevsimsellik tespitini otomatikleştirerek süreci basitleştirir ve bu da onu uzman olmayanlar için tercih edilen bir seçenek haline getirir.\
Seçim nihayetinde verilerinizin özelliklerine ve tahmin probleminin karmaşıklığına bağlıdır. Her modelin güçlü ve zayıf yönlerini anlayarak, bilinçli bir karar verebilir ve tahminlerinizin doğruluğunu artırabilirsiniz.
 



## **[KAYNAKLAR](#kaynaklar)**


[<https://kishanakbari.medium.com/arima-vs-sarima-vs-sarimax-vs-prophet-for-time-series-forecasting-a59d3cc932a3>](https://kishanakbari.medium.com/arima-vs-sarima-vs-sarimax-vs-prophet-for-time-series-forecasting-a59d3cc932a3)

[<https://neptune.ai/blog/arima-sarima-real-world-time-series-forecasting-guide?utm_source=chatgpt.com>](https://neptune.ai/blog/arima-sarima-real-world-time-series-forecasting-guide?utm_source=chatgpt.com)

[<https://medium.com/@nrmnbabalik/zaman-serileri-analizi-1-b%C3%B6l%C3%BCm-temel-bile%C5%9Fenler-88c8bf5b8e5f>](https://medium.com/@nrmnbabalik/zaman-serileri-analizi-1-b%C3%B6l%C3%BCm-temel-bile%C5%9Fenler-88c8bf5b8e5f)
***
