---
title: "İnternetin Görünmez İşçileri: 2014 Heartbleed Krizinden Yapay Zeka Devlerine Uzanan Emek Hikayesi"
description: "Trilyonlarca dolarlık dijital ekonomiyi ayakta tutan açık kaynak gönüllüleri, 2014 Heartbleed kriziyle nasıl görünür oldu? Bugün yapay zeka devleri çağında aynı emek sömürüsü nasıl devam ediyor?"
pubDate: '2026-12-08'
author: 'Helin Bora'
tags:
  - Yapay Zeka
  - Teknoloji Tarihi
  - Açık Kaynak
  - Dijital Emek
  - Heartbleed

poll:
  id: "open-source-digital-labor-2026"
  question: "Açık kaynak yazılımların ve geliştirici emeğinin yapay zeka devleri tarafından kullanıldığı bu düzende, sizce adil bir denge nasıl kurulmalı?"
  options:
    - "A) Zorunlu Paylaşım ve Fonlama: Ticari yapay zeka şirketleri ve teknoloji devleri, gelirleriyle orantılı maddi pay/destek vermek zorunda olmalıdır."
    - "B) Açık Kaynak Doğası Gereği Özgürdür: Açık kaynak kamuya açık bir havuzdur; büyük şirketlerin de bu kodları kullanıp model eğitmesi ekosistemin doğasına uygundur."
    - "C) Lisans Kuralları Yeniden Yazılmalı: Mevcut açık kaynak lisansları ticari yapay zeka eğitimini kapsamalı; atıf ve kâr paylaşımı olmadan ticari kullanıma izin verilmemelidir."
---

# **İnternetin Görünmez İşçileri: 2014 Heartbleed Krizinden Yapay Zeka Devlerine Uzanan Emek Hikayesi**

Tarayıcınızda bir bankanın sitesine girdiğinizde veya kredi kartınızla alışveriş yaptığınızda, adres çubuğunun hemen solunda küçük bir asma kilit simgesi görürsünüz. O küçük kilit, sizinle banka arasındaki bilgilerin başkaları tarafından okunamaması için şifrelendiğinin işaretidir. Günlük hayatımızda hiç düşünmeden güvendiğimiz bu kilit, aslında modern ekonominin görünmez temellerinden biridir.

Peki, trilyonlarca dolarlık bu dijital trafiği koruyan o kilidi kimin yaptığını ve bakımını kimin üstlendiğini hiç düşündünüz mü?

2014 yılının Nisan ayında tüm dünyayı sarsan **Heartbleed (Kalp Kanaması)** krizi patlak verdiğinde, insanlık sadece büyük bir siber güvenlik açığıyla değil, teknoloji dünyasının pek konuşulmayan sınıfsal gerçeğiyle de yüzleşti: İnternetin en kritik güvenlik duvarlarından biri, neredeyse hiç maaş almayan ve yılda sadece birkaç bin dolar bağışla ayakta durmaya çalışan bir avuç gönüllünün sırtındaydı.

---

## **1. İnternetin Kilidini Tutan Tek Kişilik Ordu: 2014 Heartbleed Krizi**

Bu hikayeyi anlamak için önce **"açık kaynak" (open source)** kavramını çok basit bir benzetmeyle açalım. Bir restoranın gizli yemek tarifini kasada saklaması *kapalı* yazılımdır; tarifin herkesin okuyabileceği, geliştirebileceği ve kendi mutfağında ücretsiz kullanabileceği şekilde kamuya açık bir deftere yazılması ise *açık kaynak*tır. Bugün kullandığımız bankacılık uygulamalarından hastanelere, dev teknoloji şirketlerinden devlet sitelerine kadar neredeyse her sistem, temelinde bu ücretsiz ortak tariflerden yararlanır.

İşte **OpenSSL** de internetin en hayati açık kaynak yazılımlarından biriydi. Web siteleri ile kullanıcılar arasındaki veriyi şifreleyen bu kütüphane, 2014 yılında dünyadaki güvenli web sunucularının yaklaşık üçte ikisini koruyordu.

Nisan 2014'te Google Güvenlik ekibinden Neel Mehta ve Finlandiyalı siber güvenlik şirketi Codenomicon, OpenSSL'de **Heartbleed** adı verilen felaket boyutunda bir hata keşfetti. Hata, iki bilgisayarın bağlantısının kopmadığını kontrol etmek için kullandığı "kalp atışı" (heartbeat) adlı basit bir özellikten kaynaklanıyordu. Normalde bir bilgisayar diğerine *"Bana 4 harfli 'bird' kelimesini geri gönder, hayatta olduğunu bileyim"* derdi. Ancak kodda kelimenin gerçek uzunluğunu kontrol eden bir sınır unutulmuştu. Bu yüzden kötü niyetli biri *"Bana 500 harfli 'bird' kelimesini geri gönder"* dediğinde, sunucu 'bird' kelimesinin yanına o an hafızasında duran rastgele 496 karakteri de ekleyip gönderiyordu. O rastgele hafıza parçalarının içinde ise kullanıcıların şifreleri, özel anahtarları ve gizli oturum bilgileri vardı.

Başlangıç maliyeti eWeek tarafından en az 500 milyon dolar olarak tahmin edilen bu kriz, teknoloji devlerini alarma geçirdi. Ancak asıl şok, hatayı düzeltecek ekibin kapısı çalındığında yaşandı.

Milyarlarca dolarlık şirketlerin, bankaların ve devlet kurumlarının güvendiği OpenSSL projesi, o dönemde yalnızca dört gönüllü geliştirici tarafından sürdürülüyordu ve içlerinden **sadece biri** bu iş üzerinde tam zamanlı çalışabiliyordu. Projeye gelen yıllık bağış miktarı ise yalnızca **2.000 ABD doları** civarındaydı; hatta krizin patlak vermesinin hemen ardından gelen iki-üç gün içinde toplanan bağış bile sadece 841 dolarda kalmıştı. Güvenlik araştırmacısı Dan Kaminsky bu tabloyu görünce *"Küresel ekonomi için en önemli teknolojileri şok edici derecede yetersiz fonlanan bir altyapı üzerine inşa ediyoruz"* diyerek isyan etmişti. OpenSSL Vakfı Başkanı Steve Marquess'in sözleri ise durumun ağırlığını özetliyordu:

> *"Asıl gizem aşırı çalışmış birkaç gönüllünün bu hatayı kaçırması değil, bunun neden daha sık yaşanmadığıdır."*

Krizin ardından teknoloji devleri apar topar Linux Foundation çatısı altında *Core Infrastructure Initiative* adlı bir destek fonu kurdu. Fakat bu geçici panik dağıldığında, dijital dünyanın temelindeki yapısal çelişki olduğu yerde durmaya devam etti.

---

## **2. Yıkılmayan Köprülerin Görünmez İşçileri: Ortak Alanların Trajedisi**

Heartbleed ne ilk ne de son uyarıydı. Araştırmacı Nadia Eghbal, 2016 yılında Ford Foundation için hazırladığı *"Roads and Bridges: The Unseen Labor Behind Our Digital Infrastructure"* (Yollar ve Köprüler: Dijital Altyapımızın Arkasındaki Görünmez Emek) raporunda bu durumu fiziksel dünyadan çarpıcı bir benzetmeyle açıkladı. Açık kaynak yazılımlar, modern ekonominin üzerinde yürüdüğü yollar ve köprüler gibidir. Ama nasıl ki bir köprü mühendisine *"Sen bu köprüyü tutkuyla, hobi olarak ücretsiz onar; para istemek köprücülük ruhuna aykırıdır"* demek akıl dışıysa, dijital köprüleri ayakta tutan yazılımcılardan da aynısını beklemek aynı derecede absürttür.

Ekonomistler bu duruma 1968'de Garrett Hardin'in tanımladığı **"Ortak Alanların Trajedisi" (Tragedy of the Commons)** adını verir. Köyün ortak merasına herkes kendi ineğini salar ve elde ettiği sütü kendi cebine koyar; ama meranın bakımını kimse üstlenmezse bir süre sonra otlak tükenir. Yazılım dünyasında da dev şirketler ortak kod havuzundan sınırsızca değer çıkarırken, bakım yükünü tekil gönüllülerin omuzlarına yıkar. Oysa Nobel ödüllü iktisatçı Elinor Ostrom'un çalışmaları bize bu trajedinin kader olmadığını gösterir: Kaynağı kullananlar ile onun bakımını üstlenenler arasında net kurallar ve adil bir karşılık bağı kurulduğunda ortak alanlar sürdürülebilir hale gelir.

Ancak bu adil bağ kurulmadığında sistemin ne kadar kırılganlaştığını son yıllarda iki büyük olayla tekrar gördük:

- **2021 Log4j Krizi:** Dünyadaki yüz milyarlarca dolarlık teknoloji şirketlerinin dijital sistemlerinde olup biteni günlüğe kaydetmek için kullandığı popüler bir araçta (Log4j) kritik bir güvenlik açığı çıktı. Aracı boş zamanlarında ücretsiz sürdüren Ralph Goers gibi gönüllülerin, bir anda işlerini güçlerini bırakıp dev şirketlerin sistemlerini bedavaya kurtarması beklendi.
- **2024 xz Utils Saldırısı:** Microsoft mühendisi Andres Freund, bilgisayar bağlantılarında yalnızca yarım saniyelik (500 milisaniye) bir gecikme fark edip incelediğinde, dünyadaki internet sunucularının büyük bölümünü çalıştıran Linux işletim sistemlerine sızabilecek bir arka kapı yakaladı. Saldırganlar, yazılımı tek başına ve tükenmiş halde ücretsiz sürdüren geliştiricinin güvenini yıllar içinde kazanarak kodun kontrolünü ele geçirmişti.

Tidelift'in 2021 yılında yaptığı bir anket, bu görünmez emeğin insani maliyetini rakamlarla ortaya koyuyor: Açık kaynak bakımcılarının (bir projenin düzenli bakımını ve kontrolünü üstlenen gönüllü yöneticilerin) **%46'sı hiçbir ücret almıyor**, ücret alabilenlerin çoğu ise yılda 1.000 doların altında kazanıyor. Daha da çarpıcısı, bakımcıların **%59'u** tükenmişlik ve emeğinin karşılığını alamamak yüzünden işi bırakmış ya da bırakmayı ciddi şekilde düşünmüş.

---

## **3. Yapay Zeka Çağında Çifte Yük: Hem Hammadden Hem Denetçin Bedava**

Bugün ise trilyon dolarlık yapay zeka devlerinin yükselişiyle bu sınıfsal gerilim yeni ve çok daha keskin bir boyuta taşındı.

İlk gerilim **eğitim verisi ve telif** cephesinde yaşanıyor. Geliştiricilerin yıllarca "insanlık ve topluluk faydası için" belirli kurallar ve atıf şartları (açık kaynak lisansları) koyarak internete yüklediği milyarlarca satır kod, ticari yapay zeka kodlama araçlarının ana hammaddesine dönüştü. *Doe v. GitHub, Microsoft, and OpenAI* davasıyla hukuki zemine de taşınan tartışma çok temel bir soruya dayanıyor: Herkesin ücretsiz paylaşım kültürüyle ördüğü kolektif bilgi birikimi, nasıl oluyor da birkaç dev şirketin aylık abonelikle sattığı kapalı ticari ürünlerin yakıtı haline geliyor?

Ancak tek sorun kodların hammadde olarak kullanılması değil. Üretken yapay zeka çağında açık kaynak emekçilerinin sırtına binen **ikinci bir yük** daha var.

Bunu anlamak için yazılım projelerindeki işleyişi bir okul ödevi veya editör masası gibi düşünebilirsiniz. Bir yazılımcı açık kaynak bir projeye katkı sunmak istediğinde, yazdığı kodu **Pull Request (PR)** denilen bir değişiklik önerisiyle projenin gönüllü yöneticisine (bakımcısına) gönderir. Eskiden bir kod önerisi hazırlamak emek ve bilgi istediği için, gelen öneriler genellikle belirli bir ciddiyet taşırdı.

Bugün ise yapay zeka kod yazma maliyetini neredeyse sıfıra indirdi. Herhangi biri, yapay zeka aracına tek bir cümle yazıp ne işe yaradığını kendisinin bile tam anlamadığı yüzlerce satırlık kodu saniyeler içinde açık kaynak projelerine "katkı" diye gönderebiliyor. Yapay zeka ve veri analizi alanında dünyanın en yaygın kullanılan açık kaynak araçlarından *scikit-learn* ekibinden Adrin Jalali'nin aktardığına göre, artık ana projeye gelen her iki sorundan biri yapay zekayla üretilmiş, çoğu zaman temel testlerden bile geçemeyen düşük kaliteli metinler ve kodlarla doluyor. Hatta bir vakada geliştirici Scott Shambaugh, yapay zeka tarafından üretilen bir kod önerisini reddettiği için otonom ajanın kendisini hedef alan karalayıcı bir blog yazısı yayınlamasıyla karşı karşıya kaldı. Üstelik bazı araştırma grupları, kendi yapay zeka modellerini test etmek için aktif açık kaynak projelerini ücretsiz birer deneme tahtası olarak kullanıyor; gönüllü bakımcılar farkında olmadan yapay zeka şirketlerinin bedava kalite kontrolcüsüne dönüşüyor.

Kod yazmak bedavalaşıp hızlandıkça, **o kodu inceleme, hatasını ayıklama ve güvenli olup olmadığını denetleme** yükü azalmadı; aksine katlanarak arttı. Ve bu yük yine o işi tek başına, maaşsız veya çok az destekle yapan gönüllü bakımcıların omuzlarına bindi. Bir başka büyük açık kaynak yazılım topluluğu olan LLVM'in koyduğu altın kural, bu adaletsizliğe karşı bir savunma hattı gibi duruyor: *"Bir katkı, projeye onu incelemek için harcanan zamandan daha fazla değer katmalıdır."*

2014'teki Heartbleed krizinden 2026'nın yapay zeka çağına kadar değişmeyen bir gerçek var: Dijital dünyanın en parlak gökdelenleri, hâlâ bodrum katta neredeyse karşılıksız çalışan görünmez emekçilerin sırtında yükseliyor.

---

## **4. Haftanın Anketi**

Açık kaynak yazılımların ve geliştirici emeğinin yapay zeka devleri tarafından kullanıldığı bu düzende, sizce adil bir denge nasıl kurulmalı?

*Ankette oyunuzu vermeyi unutmayın! Önümüzdeki hafta yeni bir teknoloji ve yazılım hikayesinde görüşmek üzere.*
---

## **📚 İleri Okuma & Kaynaklar**

- **Heartbleed Krizinin Teknik ve Ekonomik Anatomisi:** [Wikipedia - Heartbleed (CVE-2014-0160)](https://en.wikipedia.org/wiki/Heartbleed)
- **Ortak Alanların Trajedisi Perspektifinden OpenSSL:** [Safeguard - Open Source as a Commons](https://safeguard.sh/resources/blog/open-source-underfunding-tragedy-of-the-commons-heartbleed)
- **Görünmez Emek ve Sürdürülebilirlik Krizi:** [Lorenzo Scaturchio - Open Source Has a Sustainability Problem](https://lscaturchio.xyz/blog/open-source-sustainability-crisis)
- **Yapay Zeka Çağında Açık Kaynak Bakımcılarının Yükü:** [Probabl - Maintaining Open Source in the Age of Generative AI](https://www.probabl.ai/blog/maintaining-open-source-age-of-gen-ai/)
- **Açık Kaynak Kodlar ve AI Eğitimi Davası:** [Wikipedia - Doe v. GitHub, Microsoft, and OpenAI](https://en.wikipedia.org/wiki/Doe_v._GitHub,_Microsoft,_and_OpenAI)
