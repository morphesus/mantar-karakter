# Mantar karakteri · Blender’da modelleme ve animasyon

Bu projede küçük bir mantar karakteri iki adım atıyor, duruyor, kollarını açıyor ve sıçrıyor. Yere değdiğinde dizlerini bükerek inişi yumuşatıyor. Hareket **4 saniye**, toplam **96 kare** sürüyor.

[Projeyi ZIP olarak indir](https://github.com/morphesus/mantar-karakter/archive/refs/heads/main.zip) · [Animasyonu izle veya indir](Mantar.mp4) · [Son Blender dosyası](09_Mantar.blend)

| Ön | Yan | Arka |
|:---:|:---:|:---:|
| [![Karakterin önden görünüşü](On.png)](On.png) | [![Karakterin yandan görünüşü](Yan.png)](Yan.png) | [![Pelerinin arkadan görünüşü](Arka.png)](Arka.png) |

## İlk kez açıyorsan

1. ZIP’i bir klasöre çıkar. Blender **4.5.18 LTS** ile **File → Open** üzerinden `09_Mantar.blend` dosyasını aç.
2. **File → Save As** ile `10_Deneme.blend` adında bir kopya kaydet. Aşağıdaki denemeleri bu kopyada yap.
3. Fareyi 3B görünümün üzerine getir. **Shift + Sol Ok** ile ilk kareye dön. **Boşluk** ile oynat ve durdur. Tek tek ilerlemek için sağ ve sol okları kullan.
4. Önce **61, 70 ve 81. karelere** git. Zaman çizelgesindeki geçerli kare kutusuna sayıyı yazıp Enter’a bas. Karakterin sıçramadan önce ve inişten sonra neden iki kez çömeldiğine bak.
5. Modeli yakından incelemek için sayısal tuş takımındaki **0** ile kamera görünümünden çık. Sağ üstteki nesne listesinde (**Outliner**) bir nesne seç. Sayısal tuş takımındaki **nokta** seçime odaklanır. Sayısal tuş takımı yoksa **View → Frame Selected** kullan.

> Seçim çizgileri ve iskelet görünmüyorsa 3B görünümün sağ üstündeki üst üste iki daire simgesinden **Show Overlays** seçeneğini aç. Modelin yüzeyini incelemek için bir mesh seçip **Tab** ile Edit Mode’a geç. Tekrar **Tab** ile Object Mode’a dön.

## Model nasıl yapıldı?

Hazır 3B model kullanılmadı. Ön, yan ve arka referanslardan oranlar çıkarıldı. Geometri Blender’ın Python arayüzüyle oluşturuldu. Her ana aşama ayrı bir Blender işlemi olarak çalıştırılıp ayrı dosyaya kaydedildi. Aşağıdaki adımlar aynı yöntemi Blender araçlarıyla elle denemen için yazıldı. Depoda düzenlenebilir sahneler bulunuyor. Üretim betiği ve kaynak WhatsApp dosyaları pakete dahil değil.

**Dosyaları sırayla karşılaştır.** Her dosya önceki aşamaları da içerir. Örneğin `05_Uzuvlar.blend` ile `06_Pelerin.blend` arasındaki farkı görmek, yaprakların omuzlara nasıl oturduğunu anlamanın en kolay yoludur. Ctrl+Z geçmişi yalnızca açık Blender oturumunda tutulur. Dosyayı yeniden açtığında eski bir aşamaya dönmek için numaralı kayıtları kullan.

### 1. [Gövde ve baş](01_Govde.blend)

Karakterin ön yönü **−Y**, yüksekliği **Z**, sağ ve sol genişliği **X** ekseninde. Önden bakarken genişliği, yandan bakarken derinliği kontrol et. Model yaklaşık 7,8 Blender birimi yüksekliğinde. Şapka yaklaşık 4,2, baş ise 2,2 birim genişliğinde.

Bluz ve yüzün temel biçimleri, farklı yüksekliklerdeki oval halkalar birleştirilerek oluşturuldu. Bu yöntem şapkada, kollarda ve ayakkabılarda da kullanıldı.

1. Boş bir deneme sahnesinde **Shift + A → Mesh → Circle** ile 32 köşeli bir çember ekle.
2. **Tab** ile Edit Mode’a geç. **S**, ardından **Y** ile çemberin derinliğini değiştir.
3. **E**, ardından **Z** ile halkayı yukarı uzat. **S** ile yeni halkayı büyüt veya küçült. Her tekrarda iki halka arasına dört köşeli yüzler eklenir.
4. Yüz için altta dar başla, yanak hizasında genişle, şapkanın altında tekrar daral. Bluzu ayrı bir nesne olarak belden omuzlara doğru şekillendir. Açık uçlardaki halkaları tek tek seçip **F** ile kapat.
5. Object Mode’da **Subdivision Surface** ekle. Görünüm ve render seviyelerini **2** yap. **Shade Smooth** uygula. Şekli değiştirmek için ana halkaları düzenleyebilmen adına modifier’ı uygulamadan bırak.

### 2. [Mantar şapkası](02_Sapka.blend)

Şapkayı tek bir kesintisiz yüzey olarak düşün. Alt yüzün ortasından dışarı git, geniş kenarı dön, sonra kubbenin tepesine doğru daral.

- Her halkada **56 köşe** kullanıldı. En geniş halkada yarıçap yaklaşık **2,11** birim. Kenardaki halkalar birbirine yakın, kubbedekiler daha seyrek.
- Hafif dalga için kenar boyunca eşit aralıklı dört noktayı biraz yükselt. **O** ile orantılı düzenlemeyi açıp fare tekerleğiyle etki alanını ayarla. Aradaki bölgeleri biraz indir. Tepeye yaklaştıkça dalgayı azalt.
- Aynı nesneye iki materyal ekle. Kubbe **Karamel**, alt yüz ve ince kenar **Şapka kenarı**. Edit Mode’da alt yüzleri seçip Material Properties içinden açık renkli materyale **Assign** uygula.

**Kontrol:** Önden bakınca açık renkli kenar kesintisiz görünmeli. Yandan bakınca şapkanın hem yüzün önüne hem de başın arkasına taştığını görmelisin.

### 3. [Yüz ifadesi](03_Yuz.blend)

1. Gözler için iki küçük **UV Sphere** ekle. Z yönünde uzatıp Y yönünde incelt. Yüzün eğimine uymaları için hafifçe döndür.
2. Her gözün önüne küçük beyaz bir küre yerleştir. Bu parıltılar ayrı nesneler olduğu için ışık değişse de gözde kalır.
3. Kaşları ince, yanakları basık oval kürelerle oluştur. Burnu kısa ve yuvarlak tut. Yan görünüşte yanakların havada kalmadığını kontrol et.
4. Gülümseme için ortası biraz daha aşağıda olan bir eğri kullan. Bu modelde 21 noktalı bir **Poly** eğrisine **0,023** birim Bevel Depth verildi. İki küçük küre ağız uçlarını yuvarlıyor.
5. Yüz parçalarını ve şapkayı `03 • Baş` kontrolüne bağla. Elle yapmak için önce parçaları, en son kontrolü seç ve **Ctrl + P → Object (Keep Transform)** kullan. Baş döndüğünde ifade de onunla hareket eder.

### 4. [Şort ve kemer](04_Sort_Kemer.blend)

Şort belde tek parça başlar, aşağıda iki paçaya ayrılır. Bel ve kalçayı halkalarla oluştur. Kalçanın alt halkasında ön ve arka orta noktaları birleştiren kısa bir ağ köprüsü kur. Köprünün iki yanında kalan açıklıkları ayrı ayrı aşağı uzat. Paçaların son halkalarını içeri kıvırarak kenarlara kalınlık ver.

Kemer gövdeden ayrı bir halka. Öndeki yumuşak çıkıntı yatay uzatılmış bir küre. Kemer gövdeye, şort ise ana hareket kontrolüne bağlı. Çömelirken ikisinin birleştiği yere özellikle bak.

### 5. [Kollar, bacaklar ve ayakkabılar](05_Uzuvlar.blend)

- **Kollar:** Her kol ve el tek bir yüzey. Omuzdan bileğe doğru incelen 20 köşeli halkalar, el hizasında tekrar genişler. Parmaklar ayrı modellenmedi. Dönüş merkezi omuzda olduğu için kol buradan sallanır.
- **Bacaklar:** Her bacağı 24 köşeli halkalarla kur. Üst ucu paçanın, alt ucu ayakkabı bilekliğinin içine biraz girer. Diz çevresinde bükülmeye yetecek ara halkalar bırak.
- **Ayakkabılar:** Alt halkaları geniş ve düz tut. Üst halkaları daralt. Burun kısmını öne, yani −Y yönüne kaydır. Bilekliği ayrı bir halka olarak ekle. Pabuç ve bilekliği aynı `Ayak.L` veya `Ayak.R` kontrolüne bağla.

`.L` ve `.R` karakterin kendi solunu ve sağını gösterir. Karakter sana bakarken onun sol kolu ekranın sağında görünür.

### 6. [Üç katlı yaprak pelerin](06_Pelerin.blend)

Arka görünüşte **20 ayrı yaprak** var. Altta 5 uzun, ortada 9 orta boy, üstte 6 kısa yaprak kullanıldı.

1. Tek yaprak için 7 × 7 köşeli bir yüzey oluştur. Boyna bağlanan ucu dar, ortayı geniş, dış ucu sivri yap.
2. Orta çizgiyi hafifçe yükselt. Kenarları aşağı büküp ucu sırta doğru sarkıt. Işık bu kıvrım sayesinde orta damarı belirginleştirir.
3. Sırayla **Subdivision Surface** (2), **Solidify** (0,037 birim) ve **Bevel** (0,012 birim, 3 segment) ekle.
4. Yaprağı çoğalt. Köklerini boyun çevresinde bir yay üzerine yerleştir. Alt ve orta katlarda yaklaşık 27°, üstte 29° aralık kullan. Yanlara gelen yaprakları kısalt.
5. Arkadan üst üste binmeyi, yandan omuzları kontrol et. İlk denemede omuzlar yaprakların içinden görünüyordu. Kolun üst halkalarını küçültüp pelerinin bağlandığı yüksekliği değiştirerek bunu düzelttik.

### 7. [İskelet ve hareket kontrolleri](07_Iskelet.blend)

Bu karakterde bacaklar kemiklerle bükülüyor. Baş, kollar ve ayakkabılar ayrı nesne kontrolleriyle hareket ediyor. **Empty**, renderda görünmeyen ve bağlı nesneleri birlikte hareket ettiren bir kontrol nesnesidir.

| Outliner’da seçilecek nesne | Görevi |
|---|---|
| `01 • Hareket` | Tüm karakteri ileri ve yukarı taşır. |
| `02 • Gövde` | Bluzu, kemeri, kolları, pelerini ve başı birlikte eğer. |
| `03 • Baş` | Gövdeye göre başın ve şapkanın açısını değiştirir. |
| `İskelet` | İki uyluk, iki baldır ve bir kalça kemiğini içerir. |
| `Kol ve el.L`, `Kol ve el.R` | Omuzdan döner. Kolların ayrı dirsek kemikleri yoktur. |
| `Ayak.L`, `Ayak.R` | Pabuç ve bilekliğin konumunu ve açısını belirler. |

**Bacakları kurmak için** şu sırayı izle.

1. **Shift + A → Armature** ile bir iskelet ekle. Edit Mode’da uyluk kemiğini kalçadan dize, baldırı dizden bileğe uzat. Modelde eklem yükseklikleri sırasıyla **2,86**, **1,81** ve **0,76** birim. Her kemik 1,05 birim uzunluğunda.
2. Baldırı uyluğa **Connected** seçeneğiyle bağla. Diğer tarafta aynı yapıyı kur. Kemik adlarını `Uyluk.L`, `Baldır.L`, `Uyluk.R` ve `Baldır.R` yap. Şortun üst bölümünü tutmak için ayrı bir `Kalça` kemiği ekle.
3. Bacaklar ve şort üzerinde kemiklerle aynı adları taşıyan **Vertex Groups** oluştur. Her grubun ağırlığı, o kemiğin bir köşeyi ne kadar hareket ettireceğini belirler.
4. Diz üstünde uyluğa, diz altında baldıra daha çok ağırlık ver. Diz çevresinde ikisini yumuşakça karıştır. Şortun paçalarını ilgili bacağa, belde kalan ağırlığı kalçaya dağıt.
5. Bu üç mesh’e **Armature** modifier’ı ekle ve hedef olarak `İskelet` seç. Modifier listesinde **Eklem**, **Yumuşatma** işleminin üstünde olsun. Böylece önce ana yüzey bükülür, ardından sonuç yumuşatılır.

**Kontrol:** İskeleti seç, **Pose Mode**’a geç ve bir baldırı hafifçe döndür. Diz çevresi yumuşak bükülmeli. Denemeyi **Ctrl + Z** ile geri al. Ayakkabılar ayrı kontrol edildiği için kemiği tek başına değiştirirsen pabucun konumunu da ayarlaman gerekir.

### 8. [Materyaller, kamera ve ışık](08_Studyo.blend)

Materyaller ilk aşamadan itibaren parçalar oluşturuldukça atandı. Aşağıdaki değerler **Principled BSDF** için kullanılan başlangıç paletidir. Renderda ışık ve gölge nedeniyle tonlar farklı görünür.

| Parça | Renk | Yüzey pürüzlülüğü (Roughness) |
|---|---|---:|
| Ten ve bluz | `#F5E5D3` | 0,52 |
| Şapka ve alt kenar | `#B38866` / `#FAE8CD` | 0,37 / 0,52 |
| Gözler ve yanaklar | `#282125` / `#F3B5A7` | 0,36 / 0,52 |
| Şort ve kemer | `#977562` / `#DDBE96` | 0,52 |
| Pabuçlar | `#866958` | 0,40 |
| Yapraklar | `#779655` / `#8CAB66` | 0,52 |

1. Animasyon için perspektif kamera kullan. `Kamera • yürüyüş` karaktere ön eksenden 48° yana kaymış bir açıyla, 9° yukarıdan bakıyor. Kamera sabit. Kadraj içindeki ilerlemeyi karakterin hareketi sağlıyor.
2. Üç disk biçimli **Area Light** yerleştir. Ana ışık **700 W / 4 birim**, dolgu **193 W / 6 birim**, kontur **72 W / 6 birim**. İlk denemede şapka fazla parlak çıktığı için özellikle arka ışık azaltıldı.
3. **World** ile gri arka plan oluştur. Bu sahnede **Light Path → Is Camera Ray** ile kameranın gördüğü gri ton ve karakteri aydınlatan ortam rengi ayrı ayarlanıyor. Renk dönüşümü **Standard**.
4. Modeli incelemek için ayrıca `Ön`, `Yan` ve `Arka` adlarında üç ortografik kamera var. Bu kameralar perspektif küçülmesi olmadan oranları karşılaştırmayı kolaylaştırır.

## 9. [Animasyonu adım adım kurma](09_Mantar.blend)

Kaynak video 24 fps hızında 96 kare olarak incelendi. Yere basış, duruş, çömelme, sıçrama ve iniş anları belirlendi. Önemli pozların arasına geçiş pozları eklendi. **Anahtar kare**, seçilen konum, açı veya ölçek değerinin belirli bir karedeki kaydıdır. Blender iki kayıt arasındaki hareketi hesaplar.

### Önce ana pozları bul

Zaman çizelgesindeki işaretler aşağıdaki sırayı izler. Bir hareketi anlamak için önce iki komşu işaret arasında ileri geri git.

| Kare | İşaret | Neye bakmalısın? |
|---:|---|---|
| 1 | Yürüyüş | Ayaklar yerde, kollar gövdenin iki yanında. |
| 15 | Sol temas | Sol ayak öne gelir, karşı kol ileri sallanır. |
| 34 | Sağ temas | Diğer ayak öne geçer, kol salınımı yön değiştirir. |
| 49 | Dur | Ayaklar yan yana gelir ve ileri hareket durur. |
| 56 | Kollar açık | Kollar yanlardan yukarı kalkar, gövde hafifçe geriye yatar. |
| 61 | Çömelme | Dizler bükülür, gövde öne eğilir, kollar geriye gider. |
| 64 | İtiş | Bacaklar açılır, kollar öne ve yukarı savrulur. |
| 70 | Tepe | Ayaklar yerden kesilmiştir, eller şapkanın kenarına yaklaşır. |
| 76 | İniş | Ayaklar tekrar yere değer. Kollar hâlâ öndedir. |
| 81 | Esneme | Dizler inişin etkisini karşılar, gövde alçalır. |
| 91–96 | Denge | Karakter doğrulur ve son pozu korur. |

### Hareketi katman katman oluştur

**1. Ana hareketi kaydet.** Kare aralığını 1–96, kare hızını 24 fps yap. `01 • Hareket` nesnesini seç. **N → Item → Transform** bölümünde konumu ayarla. Fareyi **Location** değerlerinin üzerine getirip **I** tuşuna bas. Sonraki kareye git, değeri değiştir ve tekrar **I** ile kaydet. Aşağıdaki değerler son dosyadan okunmuştur. X her satırda sıfırdır.

| Kare | Y konumu | Z konumu |
|---:|---:|---:|
| 1 | 0,000 | 0,000 |
| 49 | −2,304 | 0,000 |
| 61 | −2,304 | −0,390 |
| 70 | −2,737 | 1,547 |
| 76 | −3,187 | −0,008 |
| 81 | −3,187 | −0,340 |
| 96 | −3,187 | 0,000 |

**2. Yürüyüşte ayak kaymasını önle.** Gövde ilerlerken yere basan ayağın dünya konumu sabit kalmalı. Örneğin ana kontrol −Y yönünde 0,2 birim ilerlerse basan ayağın yerel Y konumuna 0,2 ekle. Havaya kalkan ayağı ise hafif bir yay çizerek öne taşı. Önce sol ayağı, sonra sağ ayağı, son olarak sol ayağı diğerinin yanına getir.

**3. Dizleri ayaklara uydur.** Bu projede kalça ile hedef bilek arasındaki uzaklıktan iki kemiğin dönüş açıları hesaplanıp Pose Mode kemiklerine anahtar kare olarak kaydedildi. Elle çalışırken önce uyluğu, sonra baldırı döndürerek bileği pabucun üstüne hizala. Kemik dönüşlerini **Rotation** alanında **I** ile kaydet. Özellikle 61 ve 81. karelerde yandan kontrol et.

**4. Gövde, baş ve kolları ekle.** Yürüyüşte kolları karşı bacakla eşleştir. Gövdeyi hafifçe çevir, başı ters yönde daha az döndür. Böylece bakış daha sabit kalır. 56–64 arasında kolları yanlara aç, geriye götür ve öne savur. Kolların dönüşleri **Quaternion** biçiminde saklanıyor. Elle poz verirken **R** ile döndürüp Rotation alanına anahtar ekleyebilirsin.

**5. Sıçrama ve inişi ayır.** 61’de vücudu alçalt, 64’te bacakları aç, 70’te en yüksek noktaya ulaş. 76’da ayaklar yere değse bile hareketi hemen durdurma. Gövde 81’e kadar biraz daha alçalsın. 91’e doğru tekrar dikleşsin. Bu beş karelik ikinci bükülme, inişin sert görünmesini önler.

**6. Pelerini ve elleri kontrol et.** Omuzlara yakın yapraklara, kollar yükseldikçe küçük dönüşler ver. Eller başın üzerine çıktığında kolun yerel uzunluğu da hafifçe değişiyor. Şapkayla kesişme olup olmadığını 64–74 arasında kare kare izle. Referanstaki gibi sıçramanın tepesinde şapkanın üst kısmı kısa süreliğine kadrajı aşar.

### İlk alıştırma · Sıçramayı biraz yükselt

1. `10_Deneme.blend` kopyasında 70. kareye git ve `01 • Hareket` nesnesini seç.
2. **N → Item → Location** altında Z değerini **1,547’den 1,65’e** çıkar. Fare bu alanın üzerindeyken **I** ile anahtarı güncelle.
3. 64–76 arasını oynat. Tepe çok sivri görünürse **Graph Editor** içinde **Z Location** eğrisini aç. 68 ve 71. karelerdeki komşu anahtarları da biraz yükselt.
4. Kamera görünümünde şapkanın ne kadarının dışarı çıktığını kontrol et. Karakterin tamamını görmek istiyorsan kameranın **Focal Length** değerini biraz düşür. Bu değişiklik tüm çekimi genişletir.

## Render alma

- **Tek kare:** Kamera görünümünde istediğin kareye git. **F12** ile render al. Render penceresinde **Image → Save As** ile kaydet.
- **Video:** Output Properties içinde çıktı yolunu örneğin `//Mantar_deneme` yap. Böylece mevcut önizlemeyi korursun. **1280 × 720**, **24 fps**, **1–96**, **FFmpeg Video → MPEG-4 → H.264** ayarlarını kontrol et. **Render → Render Animation** veya **Ctrl + F12** kullan. Teslim videosu Cycles ile 16 örnek ve gürültü giderme açık olarak üretildi.
- **Ön, yan ve arka görseller:** Ayrı bir kopyada 1. kareye dön. **Scene Properties → Camera** alanından istediğin kamerayı seç. Çözünürlüğü **960 × 1620**, çıktı biçimini **PNG**, Cycles örnek sayısını **40** yap. Teslim görsellerinde ayak gölgesi için Z = −0,001 yüksekliğinde geniş, mat gri bir düzlem geçici olarak eklendi. Aynı gölgeyi istiyorsan **Shift + A → Mesh → Plane** ile düzlemi ekleyip genişlet. Her görünüşü F12 ile ayrı kaydet.

**Son kontrol:** Videonun ilk ve son karesini karşılaştır. Ardından 15 ve 34’te ayak temasını, 56 ve 70’te el ile şapka arasını, 61 ve 81’de dizleri kontrol et. Bir şey bozulursa yalnızca ilgili numaralı aşamayı açarak kendi kopyanla karşılaştırabilirsin.

