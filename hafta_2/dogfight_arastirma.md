# DOGFIGHT
 ### Temel Özellikleri:
 #### Amaç:
  Rakip uçağın arkasına geçip atış veya silah kilidi pozisyonu almak, aynı zamanda vurulmaktan kurtulmak.

 ## Problemi Çözme Yöntemleri:
 ### 1. Algılama ve Hedef Takibi - Yönetimi:
  Kriterler: Düşük ağırlık, maliyet ve güç tüketimi (SWaP-C), elektromanyetik girişimsizlik (pasif algılama), düşük işlem gecikmesi (latency), ışık ve arka plan değişimlerine direnç, ani manevralarda kilit sürekliliği.
 #### Çözüm: 
  Minimal Donanım + Ağırlıklı Yazılım tabanlı Hibrit Füzyon Mimarisi (Sunucu Telemetrisi + Sabit Yüksek FPS Optik Kamera + IMU Destekli Edge AI ve Öngörücü Takip).
 #### Alternatifler:
    Ağır Donanım Odaklı Yaklaşım (Radar / Soğutmalı Termal): Yarışma platformunun ağırlık, güç ve bütçe sınırlarını aşar. Sabit kanatlı İHA ağırlaştığında kanat yüklemesi artar, dönüş yarıçapı büyür ve it dalaşında manevra üstünlüğü rakibe geçer.

    Hafif 2 Eksenli Gimbal veya Çift Kamera (Geniş + Dar Açı): Gimbal; ekstra ağırlık, titreşim ve mekanik arıza riski ekler. Çift kamera ise iki ayrı görüntü akışını aynı anda işleyerek uçuş bilgisayarını (Edge GPU) zorlar ve FPS düşüşüne yol açar.

    Sadece Görüntü İşleme Odaklı Yaklaşım (Tek Başına Nesne Tespiti / YOLO): Hedef görüş açısının dışındayken yönelim sağlayamaz. Görüş içindeyken güneş parlaması, hareket bulanıklığı (motion blur) veya karmaşık yer arka planında anlık kilit kopmaları (track loss) yaşanır.

    Sadece Telemetri ve Klasik Doğrusal Takip: Yarışma sunucusundan gelen rakip GPS verileri belirli bir gecikmeyle ulaşır. Hedefi sabit hızla giden doğrusal bir cisim gibi modelleyen basit algoritmalar, rakibin ani dönüşlerinde hedefi geriden takip eder ve kilitlenme şartını sağlayamaz.

 #### Önerilen Yöntem Nasıl Çalışır?
  Sistem, birbirini yedekleyen üç katmanlı bir boru hattı (pipeline) olarak çalışır:

    1. Kaba Yönelim ve Veri Eşleştirme Katmanı (Telemetri + Öngörü):

        Rakip İHA henüz kameranın görüş açısında değilken sunucudan gelen telemetri verisi kullanılır. Haberleşme gecikmesini telafi etmek için ham konuma değil, Kalman filtresi ile tahmin edilen bir sonraki konuma yönelim sağlanır.

        Rakip kadraja girdiğinde sunucudaki GPS koordinatları kamera düzlemine iz düşürülür (projeksiyon); Macar Algoritması (Hungarian Algorithm) veya Mahalanobis mesafesi kullanılarak ekrandaki kutunun hangi rakip ID'sine ait olduğu eşleştirilir (Data Association).

    2. Algılama ve Kesintisiz Takip Katmanı (Edge AI + IMU + Görsel Takipçi):

        Gövdeye sabitlenmiş yüksek FPS'li kameradan gelen görüntü, uçuş bilgisayarı (örneğin Jetson serisi) üzerinde TensorRT ile hızlandırılmış hafif bir nesne tespit modelinden geçer.

        Yapay zekânın anlık bulanıklıkta hedefi kaçırmaması için tespit verisi, hafif bir görsel takip algoritması (ByteTrack / Optical Flow) ve Kalman filtresiyle birleştirilerek kilit canlı tutulur.

        İHA'nın kendi ani yatış (roll) ve yunuslama (pitch) hareketlerinin rakibin manevrası sanılmaması için uçuş kontrolcüsünden alınan IMU verisiyle öz-hareket telafisi (Ego-Motion Compensation) uygulanır.

    3. Hedef Yönetimi ve Karar Katmanı (Otonom Önceliklendirme + Durum Makinesi):

        Hava sahasında birden fazla rakip bulunduğunda her hedef için mesafe, yaklaşma açısı (arkaya geçme kolaylığı) ve irtifa/enerji avantajına göre bir Angajman Skoru hesaplanır.

        Yasaklı bölge (geofence) içine çeken veya kafa kafaya çarpışma rotası oluşturan rakiplerin skoru sıfırlanarak otomatik elenir.

        Sistem; Arama → Yaklaşma → Takip → Kilitlenme → Kurtarma (Recovery) adımlarından oluşan bir Durum Makinesi (State Machine) ile çalışır. İHA'nın enerjisini tüketen veya yakalanamayacak kadar hızlı rakiplerde vazgeçme mantığı devreye girer ve en verimli yeni hedefe geçilir.

 #### Güçlü Yönler:
  Aerodinamik ve Enerji Avantajı: Gimbal ve aktif sensör kullanılmadığı için İHA hafif kalır, batarya ömrü korunur ve kendi telemetri/GPS antenleriyle elektromanyetik girişim (EMI) oluşmaz.

  Gecikme (Latency) Kontrolü: Model optimizasyonu (TensorRT/FP16) ile 30–60 FPS hızında gerçek zamanlı algılama sağlanır; kalan milisaniyelik gecikme Kalman filtresinin öngörü adımıyla telafi edilir.

  Tek Nokta Arızasına Karşı Dayanıklılık: Sunucu telemetrisi koptuğunda İHA kendi üzerindeki optik takipçisiyle görüş içi angajmanı sürdürebilir; görüntü anlık bozulduğunda ise Kalman ve telemetri verisi kilidi korur.

  #### Zayıf Yönler ve Risk Yönetimi:
   Görüş Açısı (FOV) İkilemi: Sabit kamerada geniş lens uzak hedefi çok küçük piksele düşürür, dar lens ise yakın manevrada hedefi kadrajdan kaçırır. Çözüm: Yarışma kilitlenme mesafesine uygun optimize edilmiş orta-geniş açılı lens seçimi yapılacaktır.

   Gövdeye Bağımlı Takip: Gimbal olmadığı için kilit tutma başarısı doğrudan İHA'nın dönüş hızına bağlıdır. Çözüm: Uçuş kontrolcüsü ve gövde tasarımı yüksek manevra kabiliyeti (düşük kanat yüklemesi) odağında optimize edilecektir.

   Zaman Senkronizasyonu ve Kalibrasyon Riski: Kamera karesi ile IMU verisi arasındaki milisaniyelik kaymalar veya montaj eğriliği hatalı tahmin üretir. Çözüm: Donanım/sistem tabanlı zaman damgalama ve uçuş öncesi mekanik/yazılımsal kalibrasyon uygulanacaktır.

   Saha Veri Seti Farkı (Domain Gap): Simülasyon ile gerçek yarışma ortamı (güneş ışığı, farklı rakip gövde renkleri) arasında fark oluşabilir. Çözüm: Veri seti gerçek uçuş görüntüleri ve sentetik veri artırma (augmentation) teknikleriyle zenginleştirilecektir.

   Edge GPU Isınması (Thermal Throttling): Kapalı gövde içinde işlemci ısınırsa FPS düşer. Çözüm: Gövde içi hava akışı (pasif/aktif soğutma) tasarım aşamasında planlanacaktır.
 
 ##### Teknik Terim Açıklamaları:
    SWaP-C (Size, Weight, Power, Cost): Boyut, ağırlık, güç tüketimi ve maliyet dengesidir; bir donanımın İHA'ya uygunluğunu ölçen temel kriterdir.

    Elektromanyetik Girişim (EMI) & Pasif Algılama: Dışarıya sinyal (radar/RF) yayan cihazların İHA'nın kendi GPS veya haberleşme antenlerini bozmasıdır. Kamera gibi sinyal yaymayan pasif sensörler bu sorunu yaratmaz.

    Hibrit Füzyon Mimarisi: Farklı kaynaklardan gelen verileri (telemetri + kamera + IMU) tek bir sistemde birleştirerek daha kararlı sonuç üretme yapısıdır.

    Telemetri: İHA'ların GPS konumu, hızı ve irtifası gibi uçuş verilerinin kablosuz olarak sunucuya/yer istasyonuna aktarılmasıdır.

    FPS (Frames Per Second): Kameranın ve yazılımın saniyede işlediği görüntü karesi sayısıdır.

    IMU (Inertial Measurement Unit): İHA'nın kendi ivmesini ve dönüş hızlarını ölçen sensördür (jiroskop + ivmeölçer).

    Edge AI / Edge GPU (Jetson serisi): Yapay zekânın yer istasyonunda değil, doğrudan İHA'nın üzerindeki küçük bilgisayarda (uçta) çalıştırılmasıdır.

    Soğutmalı Termal: Çok hassas ısı tespiti için içinde soğutucu mekanizma barındıran, yüksek maliyetli ve ağır kızılötesi kameradır.

    Kanat Yüklemesi: İHA'nın toplam ağırlığının kanat alanına oranıdır; arttıkça uçağın dönüş yarıçapı büyür ve manevra kabiliyeti düşer.

    Gimbal: Kamerayı motorlarla hareket ettirerek uçağın sarsıntısından bağımsız tutan ve hedefe çeviren mekanik düzenektir.

    Motion Blur (Hareket Bulanıklığı): Hızlı hareket sırasında kamera görüntüsünde oluşan bulanıklıktır.

    Track Loss (Kilit Kopması): Hedefin bulanıklık, ışık veya ani manevra yüzünden takip sisteminden çıkmasıdır.

    ----------------------------------------------------------------

    Pipeline (Boru Hattı): Verinin sırayla bir katmandan diğerine (algılama → takip → karar) aktığı yazılım akış düzenidir.

    Kalman Filtresi: Gürültülü ve gecikmeli verileri düzeltip hedefin bir sonraki saniyede nerede olacağını matematiksel olarak tahmin eden algoritmadır.

    Projeksiyon (İz Düşüm): Sunucudan gelen 3 boyutlu GPS konumunu, kameranın 2 boyutlu ekran koordinatlarına dönüştürme işlemidir.

    Data Association (Veri Eşleştirme): Ekranda tespit edilen kutunun, sunucudan gelen hangi rakip ID'sine ait olduğunu doğru eşleştirmektir.

    Macar Algoritması (Hungarian Algorithm): Çoklu hedef ortamında hangi kutunun hangi hedefe ait olduğunu en düşük hata payıyla atayan algoritmadır.

    Mahalanobis Mesafesi: İki nokta arasındaki uzaklığı ölçümdeki hata payını (belirsizliği) da hesaba katarak ölçen istatistiksel mesafedir.

    TensorRT / FP16: Yapay zekâ modelini NVIDIA GPU'larda hızlandıran araç (TensorRT) ve hesaplama hassasiyetini 32-bit'ten 16-bit'e çekerek hızı artıran yöntemdir (FP16).

    ByteTrack / Optical Flow: Kareler arasında nesneyi takip eden yöntemlerdir. ByteTrack tespit kutularını eşleştirerek ID korur; Optical Flow piksellerin hareket yönünü hesaplar.

    Roll (Yatış) ve Pitch (Yunuslama): Uçağın kanatlarını sağa-sola yatırması (roll) ve burnunu yukarı-aşağı hareket ettirmesidir (pitch).

    Ego-Motion Compensation (Öz-Hareket Telafisi): İHA'nın kendi dönüşlerinin kamerada yarattığı kaymayı IMU verisiyle görüntüden çıkarma işlemidir.

    Angajman Skoru: Mesafe, açı ve irtifa avantajına göre her rakibe verilen öncelik puanıdır.

    Geofence (Yasaklı Bölge): İHA'nın girmemesi gereken, GPS ile sınırlandırılmış sanal hava sahasıdır.

    Durum Makinesi (State Machine) ve Recovery (Kurtarma): Sistemin hangi görev modunda olduğunu ve geçiş şartlarını belirleyen karar yapısıdır. Recovery, kilit koptuğunda hedefi yeniden arama/toparlanma modudur.

    ------------------------------------------------------------------

    Tek Nokta Arızası (Single Point of Failure): Tek bir bileşen (örneğin sadece kamera veya sadece telemetri) bozulduğunda tüm sistemin çökmesi riskidir.

    FOV (Field of View - Görüş Açısı): Kameranın tek seferde görebildiği açısal alandır.

    Zaman Damgalama (Timestamping) ve Kalibrasyon: Her sensör verisine alındığı anın tam saatini eklemek (zaman damgalama) ve kamera ile IMU arasındaki açısal/konumsal sapmaları sıfırlamaktır (kalibrasyon).

    Domain Gap ve Data Augmentation: Eğitim verisi ile gerçek yarışma ortamı arasındaki farka Domain Gap denir. Mevcut görüntülerin ışığını, açısını ve bulanıklığını yapay olarak değiştirip veri setini büyütmeye Data Augmentation (veri artırma) denir.

    Thermal Throttling (Isıl Kısma) & Pasif/Aktif Soğutma: İşlemci aşırı ısındığında yanmamak için hızını düşürmesidir (FPS düşer). Pasif soğutma gövde içi hava akışı/soğutucu blokla, aktif soğutma ise fanla yapılan soğutmadır.

 ### 2. Karar Verme ve Güdüm Stratejisi(Rakibe Nasıl Kilitleneceğiz?):
 Kriterler: Kısa sürede rakibin arkasına geçme (hızlı yakınsama), salınım yapmadan kararlı kilit tutma, hızlı ve yumuşak mod geçişi, rüzgâr ve bozucu etkilere direnç, otopilot ile çatışmasız entegrasyon, çarpışma ve yasaklı bölge (geofence) güvenliği, enerji/hız korunumu (stall olmamak), deterministik ve doğrulanabilir karar yapısı.

 #### Çözüm:
 Otopilot (PX4/ArduPilot) ile uyumlu, aşamalı Hibrit Güdüm Mimarisi: Uzak mesafede rüzgâr telafili ve kafa kafaya çarpışma önleyici Offset / Öncül Takip (Lead Pursuit), yakın mesafede çift referanslı hız kontrolüne sahip Görüntü Tabanlı Görsel Servoing (IBVS), modlar arası Asimetrik Histerezis ve tüm süreçte otopilot destekli Enerji/Güvenlik/Savunma Kısıtlı Kontrol (TECS + Geofence + Doğrulanmış Kaçınma Filtresi).

 #### Alternatifler:
    Sadece Saf Takip (Pure Pursuit): İHA'nın burnunu sürekli rakibin o anki konumuna çevirir. Hareketli hedefi sürekli geriden takip ettiği için yüksek G'li keskin dönüşler gerektirir ve hedefi ıskalayarak yanından geçer (overshoot).

    Sadece Oransal Seyrüsefer (Proportional Navigation - PN): Füzeler için tasarlanmıştır; matematiksel amacı hedefle çarpışmaktır. Savaşan İHA görevinde hedefle çarpışmak değil, arkasına (6 yönüne) yerleşip kamera kadrajında kilitli kalmak gerekir.

    Model Öngörülü Kontrol (MPC): Teorik olarak en yumuşak yörüngeyi üretir ancak uçağın aerodinamik katsayılarının milimetrik modellenmesini gerektirir; model hatasına karşı kırılgandır ve Edge GPU (Jetson) üzerinde YOLO ile aynı anda çalışırken işlemciyi zorlar.

    Sadece Pekiştirmeli Öğrenme (RL) Tabanlı Güdüm: Simülasyondan gerçek rüzgâr ve uçuş fiziğine aktarımı (sim-to-real) zordur; "kara kutu" yapısı nedeniyle uçuş güvenliği ve geofence sınırları için deterministik garanti verilemez.

    Alt Seviye Kontrolü Sıfırdan Yazmak: Uçuş kontrolcüsünün (Pixhawk) iç döngülerini devre dışı bırakıp doğrudan motor/kanatçık komutu basmak, otopilot ile çatışma ve uçuş kararsızlığı riski doğurur.

 #### Önerilen Yöntem Nasıl Çalışır?
 Güdüm ve karar mekanizması, görev bilgisayarı (Jetson) üzerinde çalışarak otopilotun (PX4/ArduPilot) alt seviye stabilizasyonuyla çatışmadan dört katmanda işler:

    1. Uzak Mesafe Yaklaşma Katmanı (Offset Lead Pursuit + Rüzgâr Telafisi + Otopilot TECS):
     - Rakip henüz kamera menziline girmediğinde, telemetri ve Kalman filtresinden gelen hız/yön verisiyle rakibin gelecekteki konumuna yönelim sağlanır.
     - Kafa Kafaya (Head-On) Çözümü: Rakibin burnu doğrudan bizim İHA'mıza dönükse, çarpışma rotasına girmemek için doğrudan rakibe değil, rakibin güvenli bir yan açıklığına (offset / Dubins yaklaşma noktası) yönelinir ve yanından geçer geçmez arkasına dönülür.
     - Otopilotla Uyumlu Komut Seviyesi: Bu aşamada otopilota doğrudan yatış/yunuslama açısı değil; hedef yönelim (heading), irtifa ve hava hızı komutları gönderilir. Böylece otopilotun kendi TECS (hız/irtifa kontrolcüsü) aktif kalarak enerji ve rüzgâr telafisini (crab angle) sorunsuz yönetir.
    
    2. Mod Geçiş Katmanı (Asimetrik Histerezis / Bumpless Transfer):
     - Rakip kadraj kenarında girip çıktığında iki güdüm modu arasında yalpalamayı (chattering) önlemek ve kilitlenme süresinden saniye kaybetmemek için asimetrik histerezis uygulanır.
     - Hızlı Giriş / Geç Çıkış: Hedef ardışık 2–3 kare boyunca tespit edildiğinde gecikmeden IBVS'e geçilir; ancak hedef anlık kaybolursa hemen terk edilmez, 8–10 kare boyunca beklendikten sonra Lead Pursuit'e dönülür. Komutlar yumuşatılarak (bumpless transfer) devredilir.
     
    3. Yakın Mesafe Kilitlenme Katmanı (IBVS + Çift Referanslı Hız Kontrolü):
     - Rakip kadrajda kararlı hâle geldiğinde kısa süreliğine attitude (sınırlandırılmış yatış/yunuslama) kontrolüne geçilir ve hedef kutusunun ekran merkezinden piksel sapması ($\Delta x, \Delta y$) sıfırlanarak hedef kadrajda tutulur.
     - Çift Referanslı Gaz Kontrolü: Rakip yan döndüğünde kutu boyutunun aniden değişip motoru yanıltmasını (hunting / yanlış gaz kesme) önlemek için gaz (throttle) kontrolü yalnızca ham kutu boyutuna bağlanmaz; telemetriden gelen yaklaşık mesafe + alçak geçiren filtreden geçirilmiş kutu boyutu değişim hızı birlikte kullanılır.

    4. Güvenlik, Kaçınma ve Savunma Katmanı (Otopilot Geofence + Uçuş Zarfı + Doğrulanmış Break Turn):
     - Tüm güdüm komutları otopilotun Geofence ve Uçuş Zarfı Koruması (Flight Envelope Protection) sınırları içinde kalır. Yakın takip (attitude) fazında TECS devrede olmadığı için minimum hava hızı (stall sınırı) ve maksimum yatış açısı ayrı bir güvenlik limiti olarak sürekli izlenir.
     - Doğrulanmış Savunma Kaçınması (Break Turn): Gecikmeli telemetri yüzünden yanlış alarmla kendi hedefimizi bırakmamak için, başka bir rakibin İHA'mızın arkasına (6 yönüne) geçip ardışık birkaç saniye boyunca yaklaşma hızıyla kalması doğrulanırsa saldırı askıya alınır ve kısa süreli sert kaçınma manevrası uygulanır.

 #### Güçlü Yönler:
 Otopilotla Çatışmasız ve Güvenli Uçuş: Uzak fazda TECS'i koruyan, yakın fazda ise hız/yatış limitlerini gözeten komut seviyesi sayesinde yazılım hatasında dahi uçuş güvenliği bozulmaz.

 Kilit Süresini Maksimize Eden Geçiş: Asimetrik histerezis sayesinde rakip kadraja girdiği anda zaman kaybetmeden kilitlenme başlar, anlık kopmalarda kilit sayacı korunur.

 Sahada Hızlı Ayar (Tuning) ve Doğrulama: MPC gibi kırılgan aerodinamik modellere bağımlı değildir; Gazebo / PX4 SITL ortamında rüzgârlı senaryolarda parametrik olarak hızla test edilip optimize edilebilir.

 #### Zayıf Yönler ve Risk Yönetimi:
 Pitch–Gaz Etkileşimi ve IBVS Salınımı: Sabit kanatlı İHA'da burnu aşağı eğmek uçağı hızlandırır; agresif IBVS katsayıları hedefi geçip yalpalamaya yol açar. Çözüm: Yatış/yunuslama hızı sınırlandırılacak, hava hızına göre kazanç planlaması (gain scheduling) uygulanacak ve PID katsayıları rüzgârlı SITL simülasyonunda ayarlanacaktır.

 Rakibin Aniden Yavaşlaması ve Hedefi Geçme (Overshoot): Sabit kanatlı İHA havada duramayacağı için rakip sert yavaşladığında önüne geçebilir. Çözüm: Çift referanslı aktif gaz kontrolü ve gerekirse enerjiyi irtifaya çevirip yeniden arkaya düşme (yo-yo manevrası) mantığı eklenecektir.

 Sabit Kanat Manevra Sınırı: Çok keskin dönen bir rakibe karşı İHA'nın dönüş yarıçapı yetmeyebilir. Çözüm: Durum makinesindeki vazgeçme mantığı devreye girer; enerji kaybetmek yerine rakip bırakılıp daha uygun açıdaki yeni hedefe geçilir.

 ##### Uygulama Planı: 
 Riskleri azaltmak için önce temel kilitlenme çekirdeği (Faz 1: Telemetri + YOLO/ByteTrack + Temel IBVS) sahada doğrulanacak, ardından ileri katmanlar (Faz 2: IMU telafisi, veri eşleştirme, asimetrik histerezis ve kaçınma manevrası) modüler olarak entegre edilecektir.

 ##### Teknik Terimler:
    Lead Pursuit (Öncül Takip): Hedefin şu anki konumuna değil, hız ve yönüne bakarak bir süre sonra bulunacağı önleme noktasına yönelen güdüm yöntemidir.
   
    Pure Pursuit (Saf Takip): İHA'nın burnunu sürekli hedefin o anki mevcut konumuna çeviren basit takip yöntemidir.
    
    Proportional Navigation – PN (Oransal Seyrüsefer): Genellikle füzelerde kullanılan, hedefle çarpışma (önleme) sağlamak için görüş hattı açı hızıyla orantılı dönüş üreten güdüm yasasıdır.
    
    Offset / Dubins Yaklaşma: Kafa kafaya çarpışmayı önlemek için hedefin yanından güvenli bir açıklıkla geçip (offset), sabit kanatlı uçağın minimum dönüş yarıçapına uygun en kısa geometrik yayla (Dubins yolu) arkasına yerleşmektir.
    
    IBVS (Image-Based Visual Servoing): 3 boyutlu konum hesabı yerine doğrudan kamera görüntüsündeki piksel hatasını ($\Delta x, \Delta y$) sıfırlayarak İHA'yı hedefe yönlendiren kontrol yöntemidir.
    
    Overshoot (Hedefi Aşma / Geçme): Yüksek hız veya agresif kontrol nedeniyle İHA'nın hedefi ya da istenen açıyı ıskalayıp ileri geçmesidir. 

    PX4 / ArduPilot ve Pixhawk: İHA'nın temel uçuş dengesini yöneten açık kaynaklı otopilot yazılımları (PX4/ArduPilot) ve bunların çalıştığı uçuş kontrol kartıdır (Pixhawk).

    --------------------------------------------------------------------

    TECS (Total Energy Control System): Otopilotun, uçağın hızını (kinetik enerji) ve irtifasını (potansiyel enerji) gaz ve yunuslama üzerinden birbirine uyumlu şekilde yöneten kontrol algoritmasıdır.

    Heading (Yönelim / İstikamet): İHA'nın burnunun pusula/kuzeye göre baktığı açısal yöndür.

    Attitude (Duruş) Kontrolü: Otopilota rota veya konum yerine doğrudan hedef yatış (roll) ve yunuslama (pitch) açılarının verilmesidir.

    Stall (Perdövites): Hava hızı kritik sınırın altına düştüğünde kanatların kaldırma kuvvetini kaybetmesi ve uçağın irtifa/kontrol kaybetmesi durumudur.

    Flight Envelope Protection (Uçuş Zarfı Koruması): İHA'nın aerodinamik sınırlarını (maksimum yatış açısı, minimum hız/stall sınırı) aşmasını engelleyen güvenlik mekanizmasıdır.

    Crab Angle (Yengeç Açısı): Yan rüzgâr altında rotadan sapmamak için İHA'nın burnunu hafifçe rüzgârın geldiği yöne doğru çevirmesidir.

    --------------------------------------------------------------------

    MPC (Model Öngörülü Kontrol): Uçağın fiziksel/aerodinamik modelini kullanarak gelecekteki adımları önceden simüle eden ve en uygun kontrol komutunu optimizasyonla seçen ileri kontrol yöntemidir.

    Pekiştirmeli Öğrenme (RL) ve Sim-to-Real: Yapay zekânın ödül-ceza yöntemiyle deneme yanılma yaparak karar vermeyi öğrenmesi (RL) ve simülasyonda eğitilen bu modelin gerçek uçuş şartlarına aktarılması sürecidir (Sim-to-Real).

    Asimetrik Histerezis: İki mod arasında sürekli gidip gelmeyi önlemek için konulan geçiş eşiğidir. Asimetrik olması, bir moda hızlı girip (2–3 kare) diğerine geç çıkması (8–10 kare) anlamına gelir.

    Chattering (Çırpınma): Eşik değerinde sistemin iki mod arasında saniyede defalarca gidip gelerek kararsız yalpalamalar yapmasıdır.

    Bumpless Transfer (Sarsıntısız Geçiş): Bir kontrol modundan diğerine geçerken komutlarda ani sıçrama olmadan yumuşak devir teslim yapılmasıdır.

    Alçak Geçiren Filtre (Low-Pass Filter) ve Hunting: Verideki ani yüksek frekanslı titremeleri temizleyip yumuşatan filtredir. Hunting, bu titreme yüzünden motorun sürekli gaz verip keserek kararsız çalışmasıdır.

    PID ve Gain Scheduling (Kazanç Planlaması): Hata değerine göre düzeltme komutu üreten klasik kontrolcüdür (PID). Gain Scheduling, hava hızı değiştikçe PID katsayılarının otomatik olarak uyarlanmasıdır.

    Break Turn (Sert Kaçınma Manevrası): Arkadan tehdit algılandığında rakibin görüş açısından hızlıca çıkmak için yapılan ani ve keskin dönüş manevrasıdır.

    Yo-Yo Manevrası: Rakibe çok hızlı yaklaşıldığında önüne geçmemek için fazla hızı tırmanarak irtifaya çevirip, ardından tekrar alçalarak rakibin arkasına düşme taktiğidir.

 ### 3. Güvenlik, Kısıtlar ve Arıza Yönetimi:
 Kriterler: Sıfır ekstra donanım maliyeti, minimum geliştirme süresi ve işlemci yükü, sıfır çarpışma ve yasaklı bölge (geofence) ihlali, otopilot ile tam uyum, tek nokta arızasına karşı donanımsal yedeklilik (failsafe), deterministik acil durum davranışı ve sahada yüksek kararlılık.

 #### Çözüm:
 Otopilot-Merkezli (Native) + Birleşik Vektör / Yapay Potansiyel Alan (APF) Güvenlik Mimarisi: Tüm kritik donanımsal ve acil durum korumalarının otopilotun (PX4/ArduPilot) yerleşik altyapısına devredildiği, görev bilgisayarında (Jetson) ise yalnızca hafif bir dikey ayrım kuralı + birleşik potansiyel alan (APF) sınır/çarpışma filtresi koşan sade ve çatışmasız yapı.

 #### Alternatifler:
    Donanımsal Kaçınma Sensörleri (LiDAR / Radar / ADS-B): Yüksek maliyet, ekstra ağırlık ve güç tüketimi getirir; sabit kanatlı İHA'nın SWaP-C sınırlarını aşar ve aerodinamik performansı düşürür.

    Tüm Güvenliği Görev Bilgisayarına (Jetson) Yazmak: Hem geliştirme süresini uzatır hem de Jetson donduğunda, aşırı ısındığında veya yazılım çöktüğünde İHA'yı tamamen korumasız bırakır.

    Bağımsız Kural Tabanlı (Çoklu If-Else) Yazılım Güvenliği: Soft-Geofence, çarpışma önleme ve saldırı modları ayrı kurallar olarak yazıldığında, İHA sınır kenarında bir rakiple karşılaşınca karar çatışması (sert yön değiştirme ve sarsıntı) yaşanır.

 #### Önerilen Sistem Nasıl Çalışır?
 Sistem, maliyeti ve işlemci yükünü minimumda tutmak için güvenlik sorumluluğunu birbirini yedekleyen üç katmana böler:

    1. Alt Katman — Otopilot Yerleşik Koruması (Native Failsafe & Hard-Geofence):

    Hard-Geofence, Uçuş Zarfı (Stall / Maksimum Yatış), Batarya ve Telemetri Failsafe kuralları için görev bilgisayarında sıfırdan kod yazılmaz; PX4/ArduPilot'un binlerce saat uçuşta doğrulanmış yerleşik parametreleri doğrudan kullanılır.

    Heartbeat (Kalp Atışı) Koruması: Jetson ile otopilot arasında sürekli sinyal kontrolü yapılır. Jetson donarsa veya 1 saniye boyunca komut kesilirse otopilot otomatik olarak Offboard/Guided moddan çıkıp güvenli Loiter (daire çizme) veya RTL (eve dönüş) moduna geçer.

    RC Override (Manuel Devralma): Herhangi bir öngörülemeyen durumda yerdeki güvenlik pilotu kumandadaki tek bir anahtarla otonomiyi anında kesip manuel kontrolü devralabilir.

    2. Üst Katman — Hafif Vektör / Potansiyel Alan (APF) ve Dikey Ayrım Filtresi (Jetson):

    Çakışan if-else güvenlik modları yerine tek bir matematiksel vektör filtresi çalışır: Kilitlenecek hedef çekici vektör, yasaklı bölge duvarları ve yakındaki rakipler ise itici vektör olarak hesaplanır.

    İHA sınıra veya bir rakibe yaklaştıkça itici kuvvet kademeli artar; uçak sert geçişlerle sarsılmak yerine yumuşak bir yay çizerek güvenli alana döner.

    Dikey Ayrım Kuralı: Kafa kafaya riskli yaklaşmalarda (CPA — En Yakın Yaklaşma Noktası eşiği aşıldığında) yalnızca yatay sapma yerine doğrudan 5–10 metre irtifa farkı uygulanarak çarpışma ihtimali sıfırlanır.

    3. Zaman Senkronizasyonu ve Kilitlenme Doğrulaması:

    Yarışma sunucusuyla milisaniyelik zaman uyumu (NTP / GPS zamanı) korunarak kilitlenme paketlerinin (JSON) doğru zaman damgasıyla ve puan kaybı olmadan iletilmesi sağlanır.

 #### Güçlü Yönler:
 Sıfır Ekstra Maliyet ve Minimum Geliştirme Süresi: Otopilotun hazır güvenlik altyapısı kullanıldığı için ek donanım masrafı çıkmaz, yazılım geliştirme ve test süresi kısalır.

 İhmal Edilebilir İşlemci Yükü: APF vektör hesabı Jetson'da milisaniyenin altında çalışır; YOLO ve takip algoritmalarının FPS performansını etkilemez.

 Yumuşak ve Çatışmasız Kaçınma: Sınır kenarında rakip görülse dahi kurallar birbiriyle çatışmaz; bileşke vektör İHA'yı sarsmadan güvenli rotaya yönlendirir.

 Yazılım Çökse Bile Tam Koruma: Görev bilgisayarı tamamen devre dışı kalsa dahi otopilot kendi yerleşik korumalarıyla uçağı güvenle indirir.

 #### Zayıf Yönler ve Risk Yönetimi:
 Yerel Minimum (Local Minima) Riski: İHA iki itici kuvvet (örneğin geofence duvarı ile bir rakip) arasında tam dengede kalırsa kararsızlaşabilir. Çözüm: APF filtresine sabit bir yanal sapma (teğetsel bileşen) ve kilitlenme iptali sonrası saha merkezine yönelen varsayılan kurtarma vektörü eklenecektir.

 İtici Katsayıların Yanlış Ayarlanması: İtici kuvvet çok yüksek ayarlanırsa İHA sınır kenarındaki rakiplere erken vazgeçer; çok düşük ayarlanırsa sınırı aşabilir (overshoot). Çözüm: Katsayılar gerçek uçuş öncesi Gazebo/PX4 SITL ortamında farklı rüzgâr hızlarında test edilerek kalibre edilecektir.

 Gecikmeli Telemetriyle Yanlış Kaçınma: Sunucu gecikmesi nedeniyle gerçekte uzaklaşmış bir rakip gereksiz itici kuvvet üretebilir. Çözüm: APF ve dikey ayrım hesabı ham GPS verisiyle değil, Kalman filtresinden geçmiş hız/konum kestirimiyle yapılacaktır.

 
 ##### Uygulama Planı: 
 İlk aşamada (Faz 1) otopilotun yerleşik Hard-Geofence, stall limitleri, Heartbeat failsafe, NTP zaman uyumu ve RC Override katmanları sahada doğrulanacak; ikinci aşamada (Faz 2) Jetson üzerindeki birleşik APF sınır/çarpışma filtresi ve dikey ayrım kuralı simülasyonda kalibre edilerek entegre edilecektir.

 ##### Teknik Terimler:
    Failsafe (Arıza Emniyeti): Sistemde kritik bir hata (bağlantı kopması, bilgisayar donması, düşük batarya) oluştuğunda İHA'nın zarar görmemesi için otomatik devreye giren koruma prosedürüdür.

    Native (Yerleşik) Altyapı: Dışarıdan ek kod yazmaya gerek kalmadan, otopilotun (PX4/ArduPilot) kendi içinde hazır ve test edilmiş olarak bulunan standart özellikleridir.

    Heartbeat (Kalp Atışı): İki sistemin (Jetson ve Pixhawk) hâlâ aktif ve bağlı olduğunu doğrulamak için birbirine düzenli aralıklarla gönderdiği kısa canlılık sinyalidir.

    Offboard / Guided Mod: Otopilotun uçuş kararlarını kendi görev planından değil, harici bir görev bilgisayarından (Jetson) gelen komutlarla uyguladığı çalışma modudur.

    Loiter (Bekleme / Daire Çizme) ve RTL (Return to Launch): Acil durumda sabit kanatlı İHA'nın bulunduğu noktada güvenli daireler çizerek beklemesi (Loiter) veya doğrudan kalkış noktasına dönüp iniş/bekleme yapmasıdır (RTL).

    RC Override (Manuel Devralma): Yerdeki güvenlik pilotunun kumandadaki bir anahtarla otonom kontrolü anında kesip uçağın yönetimini tamamen eline almasıdır.

    Soft-Geofence ve Hard-Geofence: Asıl sınır çizgisinin içine konulan ve yazılımsal olarak yumuşak dönüş başlatan tampon duvara Soft-Geofence; otopilotun kesinlikle geçilmesine izin vermediği son donanımsal sınıra ise Hard-Geofence denir.

    --------------------------------------------------------------------

    APF (Artificial Potential Field — Yapay Potansiyel Alan): Hedefi "çekici", engelleri ve sınırları ise "itici" birer kuvvet gibi modelleyip bunların bileşkesine göre İHA'ya yumuşak ve çarpışmasız rota üreten matematiksel yöntemdir.

    Yerel Minimum (Local Minima) ve Teğetsel Bileşen: APF yönteminde çekici ve itici kuvvetlerin birbirini tam sıfırlayıp İHA'yı kararsız/kilitli bırakması durumudur (Yerel Minimum). İHA'nın bu dengeden kurtulup engelin etrafından sıyrılması için eklenen yan yönlendirme kuvvetine teğetsel bileşen denir.

    CPA (Closest Point of Approach — En Yakın Yaklaşma Noktası): İki hava aracının mevcut hız ve yönleriyle devam etmeleri hâlinde birbirlerine en fazla ne kadar yaklaşacaklarını ve bu anın kaç saniye sonra gerçekleşeceğini gösteren çarpışma riski metriğidir.

    Dikey Ayrım (Vertical Separation): Çarpışma riski taşıyan iki hava aracının yatayda manevra yapmak yerine farklı irtifa katmanlarına (örneğin 5–10 metre üst/alt) ayrılmasıdır.

    --------------------------------------------------------------------

    LiDAR (Light Detection and Ranging): Çevreye lazer ışını gönderip yansıma süresini ölçerek engellerin mesafesini ve 3 boyutlu haritasını çıkaran aktif sensördür.

    ADS-B (Automatic Dependent Surveillance–Broadcast): Hava araçlarının kendi GPS konumlarını ve hızlarını radyo sinyaliyle etrafa sürekli yayınladığı havacılık takip sistemidir.

    NTP (Network Time Protocol) / GPS Zamanı: İHA'nın görev bilgisayarı ile yarışma sunucusunun saatlerini milisaniye hassasiyetinde eşitleyen zaman senkronizasyon yöntemleridir.

    JSON (JavaScript Object Notation): İHA ile yarışma sunucusu arasında telemetri ve kilitlenme verilerinin düzenli, hafif ve okunabilir şekilde paketlenip gönderildiği standart veri formatıdır.

 ### 4. Simülasyon ve Test Yönetimi:
 Kriterler: Sıfır donanım kırım riski, gerçek uçuş fiziğine ve gecikmelere yakınlık (Sim-to-Real tutarlılığı), tekrarlanabilir ve sayısal metriklerle ölçülebilir doğrulama, hızlı parametre ayarı (tuning).

 #### Çözüm: 
 Dört Aşamalı Kademeli Doğrulama (SITL → HITL → Bench Test → Saha): Gazebo + PX4/ArduPilot tabanlı yazılım simülasyonuyla başlayıp gerçek donanım sınırlarını (Jetson/Pixhawk) test ederek kademeli saha uçuşuna geçen sistemli doğrulama süreci.

 #### Önerilen Sistem Nasıl Çalışır?
    1. SITL (Gazebo + PX4/ArduPilot + ROS 2):

    Standart sabit kanatlı model (örneğin rc_cessna) kendi uçağımızın temel parametrelerine uyarlanarak 3B fizik ortamında koşturulur.

    Kafa kafaya yaklaşma, rüzgâr, yapay telemetri gecikmesi/paket kaybı, dinamik HSS ve geofence sınır testleri yapılarak PID/IBVS, asimetrik histerezis ve APF katsayıları kalibre edilir.

    2. HITL (Gerçek Jetson + Pixhawk Döngüsü):

    Simülasyon bilgisayarı ortamı üretirken algılama ve güdüm kodu doğrudan Jetson, uçuş kontrolü ise Pixhawk üzerinde çalıştırılır.

    Gerçek FPS, uçtan uca gecikme (latency), uzun süreli yük altında işlemci sıcaklığı ve Heartbeat kopma tepkisi bu aşamada doğrulanır.

    3. Pervanesiz Masaüstü Testi (Bench Test):

    Tüm elektronikler gerçek batarya ile çalıştırılarak güç tüketimi, elektromanyetik girişim (EMI) ve güvenlik pilotunun RC Override tepkisi test edilir.

    Kamera ve takip algoritması gerçek güneş ışığı ve hareketli hedeflerle yerde denenerek Domain Gap kontrolü yapılır.

    4. Kademeli Saha Uçuşu ve Log Analizi:

    Sırasıyla: Manuel uçuş → Otonom rota/geofence/failsafe testi → Sanal rakip (yer istasyonundan basılan sahte telemetri) ile yaklaşma testi → Gerçek ikinci İHA ile kilitlenme uçuşu.

    Her uçuşta ROSBag ve otopilot logları (ULog/DataFlash) kaydedilerek hata analizi yapılır.

    