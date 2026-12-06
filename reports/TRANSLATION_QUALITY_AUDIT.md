# AlpenTheorie Lastwagen C · Çeviri kalite denetimi

**DOT TASK 003 · 6 Aralık 2026 · Bağımsız uzman incelemesi bekleyen taslaklar.** Bu çalışma mevcut soru ve çeviri bankalarıyla görselleri değiştirmez. Soru çevirisi eklemez. [Ortak teknik terminoloji sözlüğü](./TRANSLATION_GLOSSARY.md) ayrı dosyadadır.

## Kapsam ve yöntem

| Üretim görevi | Almanca soru | Dört dilde kayıt | Sabit çeviri commit’i |
|---|---:|---:|---|
| 001 | 24 | 96 | [`cf62263`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/tree/cf62263e924ed7ac6493cb1675b18138278ed902) |
| 002 | 30 | 120 | [`f5c18db`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/tree/f5c18db6b6a5cf6d0e1759a2473129dcc4424dd7) |
| 003 | 24 | 96 | [`f5045e2`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/tree/f5045e2808117eb1ecf47b3523404b06e9b7cc62) |
| 004 | 15 | 60 | [`e609477`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/tree/e609477e90defcdb2c4a53307a463b2f011a5236) |
| 005 | 75 | 300 | [`a67a51d`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/tree/a67a51d6887bd28e3cfb9e072732500cba05125e) |
| 006 | 30 | 120 | [`2201a65`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/tree/2201a65ad626c77c0ec810d8cb603811801cec4c) |
| 007 | 30 | 120 | [`3e26303`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/tree/3e26303d494d6a8c6e7a34f25fe34f7c474e1861) |
| 008 | 30 | 120 | [`8ac85c0`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/tree/8ac85c0389f2e2a28e593c487751b7aa67983023) |
| **Toplam** | **258** | **1.032** | **32 dosya** |

Dört dilde Almancaya hizalanmış 1.032 satırın soru kökü, sıralı üç seçeneği, özet açıklaması ve üç seçenek gerekçesi içerik açısından karşılaştırıldı (8.256 alan konumu; özet ile seçenek gerekçesindeki tekrarlar ayrı bulgu sayılmaz). Anlam, teknik terim, İsviçre bağlamı, yazım ve öğretim açısından yanlış bir çıkarım yaratabilecek ifadeler değerlendirildi.

[Veri bütünlüğü raporunun `e2473f2`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/blob/e2473f2/reports/DATA_INTEGRITY_AUDIT.md) kimlik, indeks, kapsam ve görsel/kaynak eşleşmeleri yeniden hesaplanmadı. Odaklı dil incelemesinde eksik öğrenci metni, korunmamış doğru-yanıt indeksi veya teyitli sayı/birim değeri kayması saptanmadı. Saat gösterimi, ondalık ve binlik ayırıcılar veya eşdeğer yazıyla sayı biçimleri tek başına hata sayılmadı. İndeksin aynı kalması, seçenek veya gerekçedeki anlamın aynı kaldığını garanti etmez. Mevzuat ve üretici kaynaklarına ilişkin önceden doğrulanan noktalar için [güncel kaynak kalitesi raporu `87e58b3`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/blob/87e58b3/reports/SOURCE_QUALITY_AUDIT.md) esas alındı.

**Bulgu okuma:** Anlam/teknik bulgulara, yanlış davranış veya kavram öğretebilecek farklar dahildir. Terim tutarlılığı ve yazım bulguları ayrı ele alınır. Bir önerinin cevap indeksini koruması, düzeltmenin kaynak onayı olmadan uygulanabileceği anlamına gelmez. Dil bazlı tablolardaki bir satır, aynı sorunu paylaşan birden çok kimliği kapsayabilir.

## Öncelikli bulgular

- **fr-CH:** C-TRV-011’de uyarı görevlileri sabit uyarı noktası gibi okunabiliyor; C-AK-014’te başarısız kilit kontrolü belirsiz bir sonuç gibi ifade edilmiş.
- **it-CH:** C-SBH-016’da geri manevra sırasında « avanti » ileri hareketi çağrıştırabiliyor; C-ARZ-015 dinlenme alanı ile hizmet tesisini karıştırıyor.
- **tr:** C-SBH-028’de aynada görünmeme yolun boş olduğu izlenimini veriyor; C-RAD-015’in doğru seçenek gerekçesinden üretici onayı olmadan ek tork uygulamanın riski düşmüş. Uyarı özet açıklamada duruyor.
- **sq:** C-TRV-011’in genel ikaz ifadesi üçgeni dörtlü lambalardan yeterince ayırmıyor; C-GAM-068’in çevirisi ön aksın döner tablasını döner yük platformu gibi gösterebiliyor.

Tablolar **119 bulgu satırı** içerir (fr-CH **28**, it-CH **18**, tr **39**, sq **34**). Bu sayı benzersiz hatalı soru adedi değildir; satırlar bazen birden çok kimliği kapsar ve yazım/terim tercihleri de sayıya dahildir. Almanca veya görsel kaynaklı bulgular aşağıda ayrı tutuldu.

## Fransızca (fr-CH)

| Soru kimliği | Tür | Alan, bulgu ve öneri |
|---|---|---|
| C-ARZ-004, C-ARZ-005, C-ARZ-018–021, C-ARZ-023 | Terim | Analog *Einlageblatt* için « feuille d’enregistrement/de remplacement » ve « feuille » yerine OTR 1 m. 14a/14c’deki « disque d’enregistrement » temel alınmalı. C-ARZ-017’deki dijital arızaya özgü « feuille ad hoc » ayrıdır. |
| C-ARZ-006 | Terim | Kökte « si le transport est soumis » ifadesi bağlı olduğu koşulu taşımanın kendisine yüklüyor. Bağlamdaki araç/sürücü ve tescildeki toplam ağırlık ilişkisini açık tutun. |
| C-ARZ-011, C-ARZ-013 | Terim | Yanlış seçenek gerekçelerindeki « autres travaux » ile seçeneklerdeki « autres temps de travail » aynı takograf faaliyetini gösteriyor; etiketi birleştirin. |
| C-TRV-005 | Üslup | Özet ve doğru gerekçede « cortège », *Festumzug*’un şenlik niteliğini tek başına aktarmıyor. Kantonun takdir yetkisini koruyun. |
| C-TRV-011 | Anlam | Doğru seçenek, özet ve gerekçede « postes d’avertissement » sabit nokta/tesis gibi okunabilir. OCR m. 21/3’te *Warnposten* trafiği uyaran kişiler; fiziksel « signaux de panne » ayrı. A gerekçesinde görüşü kapatan virajın arkasında kalma ilişkisini koruyun. |
| C-TRV-017 | Terim | Kökte « durée de conservation », gerekçelerde « délai de consommation » kullanılıyor. OCR’deki « période de consommation » saklama ömrüyle aynı kavram değildir. Senaryonun 30 günden az olması korunabilir; yasal üst sınırı katı “30’dan az” diye genellemeyin. |
| C-TRV-019 | Üslup | Kökte « Quel volume de chargement peut-on au maximum compléter » Almanca kalıp izliyor; diğer mallara ayrılabilecek hacmi, paydanın toplam yükleme hacmi olduğunu koruyarak sorun. |
| C-TRV-020 | Üslup | Özet/B gerekçesinde « la couverture est limitée » sigorta çağrıştırabilir; süreyi kapsayanın mevzuat istisnası olduğunu belirtin. |
| C-UV-013 | Anlam | A’daki « l’échange des coordonnées du conducteur » tek sürücünün bilgisini iletmek gibi okunabilir. Sürücü açısından bilgi alışverişini kolaylaştırma ile acil koruma eylemi ayrı kalsın; A doğru seçenek haline gelmemeli. |
| C-UV-022 | Anlam | A gerekçesinde « fermé », *verschlossen*’in kilitli/açılamayan kapı bilgisini zayıflatıyor. Alternatif giriş ve görsel etiket ilişkisini koruyun. |
| C-UV-014, C-UV-020; C-ARZ-024; C-TRV-010, C-TRV-016, C-TRV-023 | Terim | *Disposition* için « service de répartition » ve « service de planification » tutarsız. Şirket sevk birimini acil çağrı merkezinden ayrı tutun. |
| C-RAD-007 | Anlam | « Pouvez-vous reprendre la route ? » evet/hayır sorusuna dönüşüyor, seçenekler ise eylem. Karar sorusunu koruyun; B’de atölye standardı yalnızca « correctement » ile zayıflamasın. |
| C-RAD-010 | Terim | « ouverture de clé » ile anahtar ağzı/lokma ölçüsünü açık adlandırın. Kök ve gerekçelerde aynı terimi kullanın. Değer hatası yok. |
| C-GAM-060 | Terim | « charge remorquable » yerine İsviçre OETV’deki « poids remorquable »; belge sınırında « poids remorquable autorisé ». C gerekçesindeki özne-yüklem bağını sadeleştirin. |
| C-GAM-063; C-AK-015, C-AK-016, C-AK-018, C-AK-024 | Terim | « Charge d’appui » kaplinin teknik değerini açıklarken kullanılabilir. Çeki okunun aktardığı yükün yasal tanımında « charge du timon » ile ayrımı gösterin. |
| C-GAM-072 | Anlam | C’de « conditions d’inscription en virage » genel viraj alma koşulu gibi okunuyor. İsviçre OCR’deki « mouvement giratoire » ve dönme zarfı kastediliyor; C-GAM-073 ile tutarlı tutun. |
| C-SBH-004 | Üslup | B’de « Fixer le même point des yeux » yapay; C’de « sans bouger les yeux » bakış yönü değişmez gibi okunabilir. Bakış yönü ile göz konumunu ayırın. |
| C-SBH-002, C-SBH-005, C-SBH-006, C-SBH-021 | Terim | « rétroviseur d’accostage/frontal » anlaşılır; Swiss OETV m. 112/4 için **miroir d’accostage** ve **antéviseur** tutarlı olsun. UN R46’daki cihaz sınıfını ayrıca koruyun. |
| C-SBH-007, C-SBH-019 | Terim | Fiziksel *Prüfkörper*, « repère » (işaret) değildir; « objet d’essai » ile tutarlı tutun. |
| C-RF-015 | Anlam | B gerekçesindeki « moyenne des deux essieux » aksların ortalaması diye okunuyor; ortalaması alınan unsur iki soğuk basınç hedefidir. |
| C-RF-019 | Terim | Özet/A’daki « toile apparente » ile B’deki « armature visible » aynı tabakayı kastediyor; mevzuat terimiyle tutarlı tutun. |
| C-RF-021 | Üslup | « correspond sur les trois indications de dimension » doğal değil; üç ölçü göstergesinin de eşleştiğini açıkça belirtin. |
| C-RF-026 | Terim | « câbles porteurs » metal halat gibi anlaşılabilir. UN R54’teki **câblés** (kordlar) ve **plis/nappes** (katlar) ayrımını koruyun. |
| C-AK-003, C-AK-004, C-AK-007, C-AK-021, C-AK-025, C-AK-026; ayrıca C-AK-005, C-AK-027 | Terim | RO 400’de « axe d’attelage » (ana pim) ile « téton de contrôle » (gösterge) ayrı. « Goupille de contrôle » çıkarılabilir pim çağrıştırabilir. C-AK-003/005/026/027’de *Fangmaul* için üreticinin « pavillon d’attelage » terimi tercih edilebilir. |
| C-AK-006, C-AK-021 | Terim | « homologation du fabricant » / « homologation exacte » üretici uyumluluk onayını resmî tip onayı gibi gösterebilir. UNECE sınıflandırmasını ayrı tutun. |
| C-AK-014 | Anlam | Doğru B’de « n’est pas concluant » sonuç belirsiz gibi; *nicht bestanden* kontrolün başarısız olduğunu söylüyor. İndeks değişmez. |
| C-AK-017 | Anlam | B gerekçesinde « empêche tout accès » mutlak garanti ekliyor. Opsiyonel kilidin koruma amacı ile garantiyi ayırın. |
| C-AK-018 | Anlam | Özet ve B gerekçesinde « renseigne sur l’ajustement » uyum/ayar gibi okunuyor. Bağlı küre ve başlıktaki aşınmanın değerlendirilmesi vurgulanmalı. |

## İtalyanca (it-CH)

| Soru | Dil | Alan / öncelik | Kanıt, etkisi ve öneri |
|---|---|---|---|
| C-SBH-016 | it-CH | Kök ve A seçeneği / orta | Geri manevrada DE «weiter» hareketi sürdür demektir. IT «avanti» ileri istikameti de bildirebilir ve dikkati görüş kaybı kuralından manevra yönüne kaydırır. Aynı yönü koruyarak devam etmeyi belirten nötr komut kullanılsın. Doğru B korunur. |
| C-SBH-012 | it-CH | A ve C seçenekleri / orta | Kök otomobilin görüntüde daha küçük göründüğünü doğru verir; A'da «dimensione dell’immagine» görselin boyutu/ekran büyüklüğü gibi okunur. C'de «lo spazio nell’immagine» fiziksel boşluk yerine resim üzerindeki aralığa işaret edebilir. Görünen araç boyutu ile şerit değiştirme için gerçek trafik boşluğu ayrıştırılsın. Doğru A korunur. |
| C-ARZ-015 | it-CH | C seçeneği, özet ve B gerekçesi / orta | DE «Rastplatz» → «area di servizio». USTRA, kısa dinlenme noktası (area di sosta) ile restoran/akaryakıt sunabilen servis alanını (area di servizio) ayırıyor; çeviri ilk uygun kısa duruş yerini daha dar bir yer türüne kaydırabilir. En yakın uygun duruş sırası ve C anahtarı korunmalı. [USTRA ayrımı](https://www.astra.admin.ch/it/faq-7). |
| C-AK-018 | it-CH | C seçeneği / orta | DE «abnehmbare Kugelstange» → «collo di cigno estraibile». Kaynak, çıkarılabilen bilyalı bağlantı kolunun şekli hakkında bilgi vermiyor; kuğu boynu belirli bir geometridir. Genel bileşen adı korunsun; B doğru kalır. |
| C-GAM-043 | it-CH | Kök / orta | «furgone frigorifero» bütün aracı anlatabilir, oysa kaynak iki farklı kapalı üstyapıyı (Aufbauten/Koffer) karşılaştırıyor. C seçeneğinde zaten kullanılan üstyapı terimine dönülsün ve gerekçede 45 mm’nin yan duvar kalınlığı olduğu açık tutulsun. C anahtarı ve sayılar korunur. |
| C-GAM-060 | it-CH | Kök, A ve ilgili gerekçeler / orta | «carico rimorchiabile» anlaşılır fakat İsviçre OETV m. 8/3 tanımı «carico rimorchiato»; izin belgesindeki sınır için «carico rimorchiato ammesso». Kök ve A, 17,0 t’nin aracın ruhsatına işli izin verilen çekilen yük olduğunu aynı terimle tanımlasın. A ve rakamlar korunur. [OETV, m. 8](https://www.fedlex.admin.ch/eli/cc/1995/4425_4425_4425/it#art_8). |
| C-GAM-035 | it-CH | Özet ve B gerekçesi / düşük | «8,4 t sulla sella» ölçüyü koruyor, ancak aynı bölümde Sattellast için OETV m. 8/2 «carico della sella» başlığı kullanılır; diğer görsel sorularla aynı terim ailesi önerilir. |
| C-GAM-034, C-GAM-036, C-GAM-063 | it-CH | Kök, seçenek ve gerekçeler / düşük | Sattellast için «carico sulla sella», «carico sulla sella d’appoggio», «carico sostenuto dalla sella» varyantları ve GAM-034'te «sella d’appoggio» geçiyor. OETV m. 8'deki «carico della sella» (Sattellast) terimini «carico d’appoggio» (Stützlast) ile karıştırmadan tutarlılaştırın. C-GAM-063'te C zaten doğru olan ikinci kavramı kullanıyor. |
| C-GAM-009 | it-CH | A gerekçesi / düşük | «Ai colli scaricati si sommano i 200 kg» kütleyi fiziksel koli sayısına ekliyormuş gibi okunabilir. 200 kg'nin indirilen kolilerin ağırlığına eklendiğini açık söyleyin. |
| C-GAM-022 | it-CH | Kök / düşük | «gruppi di assi doppi non motori di rimorchi» kalıp yığılması, her grubun iki akstan oluştuğunu bulanıklaştırıyor. Anatomiyi açıkça adlandırın ve teknik terimi C-GAM-024 ile tutarlı tutun. B anahtarı ve sınırlar korunur. |
| C-TRV-011 | it-CH | Özet ve C gerekçesi / düşük | «fermata di carico» yalnız yüklemeyi çağrıştırırken DE gerçekleşen işlemi teslimattaki yükleme/boşaltma kapsamında ele alır. Kök zaten «movimentare le merci» diyor; gerekçeyi genel yük elleçleme/yükleme-boşaltma terimiyle hizalayın. «segnale di veicolo fermo» doğru İsviçre terimidir. |
| C-TRV-025 | it-CH | Özet ve C gerekçesi / düşük | «persone che si spostano con mezzi simili a veicoli» anlaşılır; ONC m. 41/2’deki daha yerleşik «utenti di mezzi simili a veicoli» ile aynı terim tutarlı kullanılsın. Geçiş önceliği anlamı zaten korunuyor. |
| C-TRV-028 | it-CH | Kök ve özet/A gerekçesi / düşük | «consegna notturna autorizzata» üslup olarak resmî izin alınmış izlenimi veriyor; DE «zulässig» yalnız hukuken mümkün/izinli olduğunu bildiriyor. Sonraki IT «tragitto notturno consentito» daha nötr. Tekrar eden «evitare i rumori evitabili» de aynı incelemede sadeleştirilebilir. |
| C-ARZ-007 | it-CH | B seçeneği / düşük | «peso totale immatricolato» aracı değil ağırlığı tescil edilmiş gibi gösteren bir kalıp. C-ARZ-006’daki «peso totale iscritto nella licenza di circolazione» ile hizalayın. Almanca kökteki belirsiz zamiri İtalyanca «Il trasporto» diye doğru çözmüş. |
| C-ARZ-017 | it-CH | B seçeneği ve özet / düşük | «foglio separato» ayrı bir kâğıdı ifade ediyor, ancak OLR 1 m. 14b/4’te ve DE’deki «besonderes Blatt» için düzenlemenin terimi «foglio speciale». Görselde anılan zamanların eksikliği önceki raporlardaki kaynak/görsel bulgusudur, çeviri hatası değildir. |
| C-AK-014 | it-CH | A gerekçesi / düşük | «blocco del nottolino» pimin/mandalın kilitlenmesinin kontrolü gibi okunabilir; kaynak yaslanma ile mandalın emniyet işlevinin ayrı kontrolünü anlatır. Aynı satırdaki «nottolino di sicurezza» unsuruyla ilişki açık tutulsun. |
| C-RF-026 | it-CH | Kök ve seçenekler / düşük | «tele portanti» katmanları, DE «Karkassfäden» katmanlardaki taşıyıcı kordları/iplikleri belirtir; yönelimi açıklarken katman ile kord ayrımı korunmalı. B’deki topuktan topuğa istikamet zaten doğru. |
| C-RF-001 | it-CH | C gerekçesi / düşük | «22.5» yanak kodunun harfi harfine aktarımı olarak kalabilir; doğal nesirde sayıya dönüşürse «22,5 pollici» biçimiyle C-RF-003’e uyum sağlanmalı. Bu, farklı sayısal değer değil. |

C-RAD grubunda 15 kayıt için soru, seçenek ve gerekçelerde maddi İtalyanca anlam/teknik terim hatası saptanmadı. C-RAD-005/007/008/015 «prigioniero» tekerlek saplaması, C-RAD-011 «chiave dinamometrica», C-RAD-012 «riserrare» uygun. Geri kalan küçük üslup farkları veya kaynakla eşdeğer çözümler bulgu sayılmadı.

## Türkçe (tr)

| ID | Öncelik | Alan, kanıt ve düzeltme yönü |
|---|---|---|
| C-ARZ-001 | Orta | “Römorksuz üç bataryalı elektrikli motorlu araç”, üç ayrı araç yerine üç bataryalı tek aracı düşündürebilir. Araç adedi ve her aracın römorksuz olduğu açık olmalı. |
| C-ARZ-004 | Düşük | Özet “kamyonun kilometre göstergeleridir” der; Kilometerstände cihaz değil, araç değişiminde okunan sayaç değeridir. |
| C-ARZ-010 | Düşük | A’daki “km/sa’in” Türkçe ek açısından hatalı. Değer ve birim değişmeden yazım standardize edilmeli. |
| C-ARZ-015 | Düşük | C gerekçesi “ilk mümkün duruşun başında” Almanca sözdizimini izliyor; ilk durulabilen yerde, duruş başında bilgisi açık olmalı. |
| C-ARZ-020 | Düşük | “üzerine kayıt alındıktan” doğal değil; disk üzerine kayıt işlendiğini belirtin. |
| C-TRV-002 | Düşük | A “onaylı bir yere” onaylı yolcu yerini belirtmiyor. C gerekçesi “Molanın türü” derken senaryo dinlenme süresi; DE’de de Pause var, kaynak incelemesinde ayrı ele alınmalı. |
| C-TRV-006 | Orta | A ve gerekçe Halter → “araç sahibi”. İsviçre Halter kavramı mülkiyetle özdeş değil; kayıtlı işleten/sorumlu ayrılmalı. |
| C-TRV-011 | Orta | Pannensignale, C ve gerekçesinde “arıza uyarı işaretleri”. C-UV-004/005’te “reflektör”; herhangi bir yansıtıcı olabilir. VRV’nin taşınabilir üçgeni için ortak terim kullanılmalı; Warnposten ayrı. |
| C-TRV-016 | Düşük | “yakındaki bir sonraki depoya” gereksiz fiziksel yakınlık ekleyebilir. |
| C-TRV-023 | Düşük | “iki güzergâhtan birini kullanarak”, kaynakta teslimatın her iki güzergahta da mümkün oluşunu zayıflatıyor. |
| C-TRV-025 | Düşük | Vortritt hem “geçiş hakkı” hem “geçiş önceliği”; standardize edin. İsviçre’ye özgü fahrzeugähnliche Geräte için “taşıta benzer araçlar” yerine sözlük tanımı. Trottinett burada ayakla itilen tür. |
| C-UV-004, C-UV-005 | Orta | Pannensignal → “reflektör” belirsiz. C-TRV-011 ile aynı taşınabilir üçgeni adlandırın. Mesafe/konum korunmuş. |
| C-UV-010 | Düşük | B gerekçesi Gleisbereich → “demiryolu hattının üzerindedir”; tam ray üstü değil, demiryolu/ray bölgesini ifade eder. |
| C-UV-014 | Düşük | “Eller serbest sisteminden” doğal değil; eller serbest sistemi aracılığıyla aramayı ifade etmeli. |
| C-UV-018 | Orta | “mit Ihrem Mitfahrer flüchten” → “yolcunuzla araçtan ayrılmadan”; yangından uzaklaşmak için tahliye/kaçış sıradan ayrılma gibi okunuyor. C ve mesafe gerekçesi korunmuş. |
| C-RAD-002 | Düşük | A “kayıp gitmesini” kayma ile yuvarlanmayı karıştırır; takozun önlediği istemsiz yuvarlanma. A gerekçesinde dönüş korunmuş. |
| C-RAD-009 | Düşük | “bu geçişte” (Durchgang) sıkma turu/kademesi anlaşılmıyor. |
| C-RAD-010 | Orta | “Anahtar ağzı ölçüsü 30 mm olan tekerleğe” ölçüyü tekerleğin niteliği gibi gösteriyor. 30 mm bijon somunu için kullanılan anahtar/lokma ölçüsü. Tork ve model korunmuş. |
| C-RAD-015 | Orta | C gerekçesinde Almancanın ikinci cümlesi eksik: üretici onayı olmadan ek torkun saplamalara aşırı yük bindirebileceği. TR özet uyarıyı içeriyor; seçenek gerekçesi tek başına bunu aktarmıyor. |
| C-GAM-021 | Düşük | Adhäsionsgewicht yalnız “tahrikli dingil yükü”. Tek tahrik dingilli örnekte doğru; genel sözlükte bir veya daha çok tahrik dingili üzerindeki toplam yük. |
| C-GAM-060 | Düşük | Aynı araç Zugfahrzeug “çeken araç”, Motorwagen “motorlu araç”. Okunabilirlik için bağlamdaki tek araç açık kalmalı; çekiciyle özdeşleştirmeyin. |
| C-GAM-071 | Düşük | “standart bir solo kamyon” yerine römorksuz kamyon kavramı. |
| C-SBH-012 | Düşük | “Sağdaki görüntünün daha küçük olmasından” deniyor; DE otomobilin sağda daha küçük gösterilmesini ifade ediyor, tüm görüntüyü değil. |
| C-SBH-013, C-SBH-014 | Düşük | Velo olarak bisiklet, Velofahrerin olarak bisikletli doğru; güvenlik kararında nesne ve risk altındaki kişi ayrımını koruyun. C-UV-012/024’te “bisikletçi” sporcu/tamirci olarak okunabilir. |
| C-SBH-028 | Orta | “sol ana aynada yol boş görünüyor” aynada bir şey görünmemesiyle yolun boşluğunu karıştırıyor. Görüşte olmamanın aracın yanında bulunmayı dışlamadığı açık olmalı. |
| C-SBH-030 | Orta | Doğru A “dönüş yolunun açık olduğunu doğrulamama” hem olumlu birinci kişi yönelme hem olumsuz mastar gibi okunuyor; doğrulamayı açık olumlu ifade edin. Soru kökündeki scooter, 025-TRV’deki ayakla itilen türle tutarlı olmalı. |
| C-RF-004 | Düşük | A gerekçesi “haftası daha büyük olan sayı”; daha yüksek hafta numarasının daha eski yıla ait olması kastediliyor. |
| C-RF-005 | Düşük | “iki ikiz lastikten biri” iki çift lastik gibi okunabilir; aynı taraftaki çiftin bir üyesi. 3350 kg ve endeks korunmuş. |
| C-RF-007 | Düşük | “servis tanımı” atölye/hizmet tanımı gibi okunuyor; Betriebskennung burada yük endeksi ve hız sembolü işareti. |
| C-RF-013 | Orta | “diş deseni yeniyken eşitti” iki lastiğin deseninin aynı olduğunu söyleyebilir; gleichmässig profiliert her lastiğin sırtının başlangıçta eşit/düzenli olmasını anlatır. |
| C-RF-019 | Orta | Doğru A gerekçesinde Gewebe → “lastiğin dokusu”, belirli karkas kord/dokuma tabakasının açığa çıkması belirsiz. |
| C-RF-022 | Düşük | A’da “kapasitesinin altında” kaynak innerhalb’dan dar; sınırla eşit değer de kapsam içindedir. C korunmuş. |
| C-RF-027 | Düşük | “tekrarlanan ek esneme” büyük ölçüde doğru; Walkarbeit dönme sırasında tekrarlı deformasyonun ürettiği ısıyı anlatır; 029'la terim standardizasyonu. |
| C-RF-028 | Düşük | “eşit oranda arttı” kaynakta bildirilmeyen yüzdesel eşitlik iddiası; gleichmässig dengeli/benzer artışı anlatır. |
| C-AK-004 | Düşük | Handhebel → “el kolu” ayırt edici değil; elle kumandalı mekanizma kolu. “geometrik olarak kenetler” için biçimsel/mekanik kenetlenme notu. |
| C-AK-012 | Düşük | “İkisi de sürüş konumundadır” kontrol işlemlerine bağlanıyor. Çizimlerdeki bağlı araç/takım sürüş konumunda. |
| C-AK-018 | Düşük | “iki parçanın bağlı durumdaki uyumu” tip uyumluluğu gibi; ölçülen mevcut bağlantıdaki ortak aşınma/temas işlevi. |
| C-AK-024 | Düşük | Stützlast aynı satırda “statik düşey destek yükü”, “destek yükü”, “statik destek yükü”; 015–018 ve GAM-059/063 ile birleştirin. |
| C-AK-029 | Düşük | Gleitscheiben → “kaydırma plakaları” aktif kaydırma yapan parçayı çağrıştırır; kayıcı/yataklama yüzeyi plakaları. JSK kılavuzuyla standardize edin. |

## Arnavutça (sq)

| Soru kimliği | Alan | Öncelik | Kanıt / öneri |
|---|---|---|---|
| C-ARZ-008 | Kök | Orta / teknik | `Abschleppwagen` → «automjet tërheqës» sıradan çekici anlamına gelebilir. Arıza kurtarması için çekme aracı olarak ayrıştırın; 100 km yarıçap kuralı değişmez. |
| C-ARZ-009 | B | Düşük / yazım | «e përjashton zbatimin e përjashtimit» gereksiz tekrar; istisna uygulanmaz anlamını koruyun. |
| C-ARZ-011, C-TRV-002 | Seçenekler; C-ARZ-016 özet | Orta / terim | Almanca `Pause` ile `Ruhezeit` ayrı kavramlar. 001 genelde «pushim / periudhë çlodhjeje» ayırıyor, C-TRV-002 C'de `Ruhezeit` «periudhë pushimi» oluyor. Bütün set için kalkıştan önce mola ile yasal dinlenme dönemini ayıran tutarlı çift kullanın. |
| C-ARZ-015 | B | Düşük / anlam | `späteren ... Zielort` zaman sırası iken «destinacionin më të largët» fiziksel mesafe ekliyor. Daha sonra varılan Almanya varış noktasını ifade edin. |
| C-ARZ-023 | Kök | Düşük / yazım | «Printimet ... janë bërë secili» çoğul özne ile zayıf uyum; her bir çıktının bozuk kart nedeniyle alındığı açıkça belirtilebilir. B/C gerekçe eşleşmesi ayrı, Almancadan devralınan bir sorundur. |
| C-TRV-009 | A/B | Orta / terim | `Fahrbahn` → «pjesën e rrugës» yaya alanlarını da kapsayıp sınırı belirsizleştirebilir; taşıtların kullandığı yol bölümü ile `Fahrstreifen` (korsi) ayrı terimler kalsın. Aynı fark C-UV-002/004/005/006/010/015/018 ile C-GAM-013/019/034/063 ve C-RF-025 bağlamına göre incelenmeli. |
| C-TRV-011, C-UV-001/004/005 | C ve C gerekçesi; çapraz terim | Orta / güvenlik terminolojisi | `Pannensignal(e)` C-TRV-011'de genel «sinjalizim avarie» (A'daki ikaz lambalarıyla karışabilir), C-UV-004/005'te açıkça «trekëndëshi paralajmërues». Fiziksel uyarı aygıtını dört yönlü ikaz lambasından ayırın ve C'deki gözcüyü bağımsız seçenek olarak kalsın. |
| C-TRV-025, C-SBH-030 | Kök; C-TRV-025 B | Düşük / tutarlılık | Aynı `Trottinett` için «monopatinë» / «trotinetë» kullanılıyor. Seçilen bir ana terimi standardize edin; Almanca elektrikli olduğunu söylemiyor. |
| C-UV-006 | A, A/C gerekçesi | Düşük / terim | `Fahrbahn Richtung Bern` «anën e autostradës» olarak anlaşılır, ama yalnızca taraf değil, fiziksel ayrılmış Bern yönü taşıt yoludur; «korsi» (tek şerit) ile de karıştırmayın. |
| C-UV-014 | B ve B gerekçesi | Düşük / tutarlılık | `Portal` seçenekte açıklayıcı «hyrja ose dalja e tunelit», gerekçede «portalin e tunelit». Acil durumda ikisinin aynı yapı olduğunu açık kılın. |
| C-UV-024 | A/B/C | Düşük / dilbilgisi | A «T’i jap» 1. tekil belirli nesne, B/C «Të jap» farklı kalıpla; her üçünde ortak seçenek yapısı ve noktalama. Anlam ve anahtar doğru. |
| C-RAD-005 | Kök | Düşük / yazım ve terim | «mëngë qendërzuese» teknik ödünçleme olmakla birlikte merkezleme adaptörü/kılavuz kovanı olduğu açık olmalı, yazım qendërzim köküyle tutarlı olmalı. |
| C-RAD-006, C-RAD-013 | Kök, A gerekçesi / 013 B | Orta / teknik | `Radnabe` → «qendra e rrotës» parça ile geometrik merkezi karıştırabilir; göbek parçası anlamı açık olmalı. 013 B'de `Lauffläche` «sipërfaqet rrotulluese» değil, lastiğin yola basan yüzüdür; C-RF-009/010/025'teki «sipërfaqe e shkeljes» ile uyumlu olun. |
| C-RAD-010 | Kök ve A/B/C gerekçeleri | Düşük / teknik | «çelës 30 mm» anlaşılır fakat `Schlüsselweite` karşılıklı anahtar ağzı ölçüsü; anahtarın uzunluğu değil. Ölçülerin tümünü koruyun. |
| C-ARZ-001/006/007/009, C-GAM-001/002/009/014/015/033/038/054/059/060/066/072 | Varyantlar | Orta / teknik tutarlılık | `Gesamtgewicht` 001'de «peshë e përgjithshme», 005'te «peshë totale», yer yer bu terim gerçek tartı ağırlığını da çağrıştırabilir. Ruhsata yazılı **izinli azami** değer, teknik üretici sınırı, tartılmış fiili ağırlık ve katar sınırı farklıdır. Sözlükte anlam pimi olsun ve Alman terimini ilk kullanışta gerektiğinde parantezde koruyun. C-GAM-059/060 bağlamında `Gesamtzugsgewicht` bu aracın değil katarın kayıtlı sınırıdır. |
| C-GAM-010 | Kök | Orta / anlam | `vollständige beladene Paletten` → «paleta të ngarkuara plotësisht» paletin ağzına kadar doldurulmasını anlatıyor; amaç verilen standart yükü olan bölünmez tam palet adetleridir. |
| C-GAM-021 | Kök | Düşük / teknik | «pesha e aderencës» doğru mühendislik kavramına yakın ama ilk kullanımda tekniği açıklayın: tahrikli aks(lar) üzerindeki yük. |
| C-GAM-030, C-GAM-066 | Kök | Düşük / dil | «rregullit të 25 për qind / dy për qind» yapısı doğal değil; yüzde ifadesini isimle uyumlu kurun, % değerlerini koruyun. |
| C-GAM-031–033/043/049/061, C-SBH-020/025/029 | Kök / gerekçeler | Düşük / tutarlılık | `Aufbau / Wechselaufbau` için «superstrukturë» ve «karroceri» birlikte kullanılıyor. Genel gövde, değiştirilebilir üstyapı ve kapalı yük kasası için kavramsal ayrım oluşturun. |
| C-GAM-068 | Kök | Orta / teknik | `Drehschemelanhänger` → «platformë të përparme rrotulluese» döner yük platformunu çağrıştırıyor; ön aks grubunun döner tablası/direksiyon mekanizması netleşmeli. |
| C-SBH-017 | Kök | Düşük / dil | «Në cilën shenjë kalon kjo rrotë?» işaretin üzerinden geçildiğini belirsiz kurar; işaretin üzerinden geçen arka teker izi anlamını koruyun. |
| C-SBH-029 | B | Düşük / anlam açıklığı | «rrugën më të shkurtër prapa» dönüş rotasını çağrıştırabilir; bağlam geri viteste geri çıkış, U dönüşü değil. |
| C-RF-001/003/021, C-RAD-006/013 | Gerekçeler; RF-003 kök | Orta / teknik | Almanca `Felge` 007'de «disku i rrotës», 004'te «felga». Jant/diski ayırın; RF-003 lastiğin oturma çapıdır, fren diski veya tekerin komple çapı değildir. |
| C-RF-007 | Kök | Düşük / teknik | `Betriebskennung` «shënimi i përdorimit» genel bir ifadeye dönüşüyor; birlikte işaretlenen yük indeksi ve hız sembolünü anlatmalı. |
| C-RF-008, C-RF-025 | Gerekçe ve kök | Düşük / teknik | «kamerë ajri» anlaşılır ama «dhomë ajri» C-RF-018'de zaten iç hava hacmini tarif ediyor. `Schlauch` sökülebilir iç lastik, hava hacmi ile aynı bileşen değil; iki terimi tutarlı ayırın. |
| C-RF-010 | B | Orta / anlam | «Mesatarja e tri pikave të matjes» fiziksel ölçüm noktalarının ortalaması anlamına kayıyor; ortalama alınan üç **ölçüm değeri**. |
| C-RF-014 | A/B | Düşük / biçim | «06.00 / 08.00» ile 001/002'deki «06:30 / 22:00» aynı sayısal anlam; yayımlama aşamasında saat biçimini standardize edin. |
| C-AK-004, C-AK-028 | Doğru gerekçe / B | Düşük / terminoloji | `formschlüssig` için «kapjes mekanike të formave» ve «kapjes së formave» kalıp; sürtünmeden değil geometrik/geçmeli kilitlenmeden bahsedildiği açık olsun. |
| C-AK-008 | Kök | Düşük / teknik | `balligen Teil` «pjesën e fryrë» şişme çağrışımı yapar; içbükey değil dışbükey/bombeli ölçüm yüzeyini tanımlayın. |
| C-AK-009 | Kök | Düşük / anlam | `meldet` → «i shënon» raporlamayı kayıt eylemine dönüştürüyor; sonuca etkisi yok. |
| C-AK-010/027 | Kök / seçenek / gerekçe | Düşük / terminoloji | `Spiel` teknik olarak izinli mekanik boşluk; «lojë» sektörde anlamlı olsa da genel okuyucu için «hapësirë/lëvizje e lirë» gibi mekanik karşılıkla ilk geçtiği yerde açıklayın. |
| C-AK-017 | B ve B gerekçesi | Düşük / terminoloji | «Brava me shtypje» `Druckschloss` için kelimesi kelimesine; kilidin opsiyonel hırsızlık/izinsiz işlem önleme bileşeni olduğu anlaşılsın, doğru bağlanma göstergesiyle karışmasın. |
| C-AK-019/020 | Kök/gerekçeler | Düşük / terminoloji | «ferota fërkimi» yerel kullanımda fren balatasını çağrıştırır; stabilizatörde küreye basan sürtünme pabuçları olduğunu açıklayın. Görsel adlandırması ayrıca Almanca/görsel kaynak problemidir. |
| C-AK-022 | A ve gerekçe | Düşük / teknik | `Fahrzeugrahmen` için «shasi» doğal, fakat `Rahmen` taşıyıcı şasi çerçevesi; metal yük yolu tarifinde çerçeveyi belirtin. |

## Dört dili etkileyen kaynak, görsel ve yayın notları

Aşağıdaki kayıtlar dil tablosundaki çeviri kusurlarına eklenmez; Almanca ve/veya görselden devralınan sorunlardır.

| Kimlik | Dil kapsamı | Kaynak sorunu / önerilen işlem |
|---|---|---|
| C-ARZ-007 | fr-CH, it-CH, tr, sq | Almanca “Sie” zamirinin gönderimi belirsiz. Çevirilerin özel taşımayı özne olarak yorumlaması makul; kesin Almanca ifade onaylanırsa dört dili buna göre kontrol edin. |
| C-ARZ-017 | dört dil | `c-arz-017` görseli dört faaliyet türünü gösteriyor, saat/süre değerlerini göstermiyor. Kökün görseldeki sürelerden mi, süre **türlerinden** mi bahsettiğini netleştirin. |
| C-ARZ-023 | dört dil | Almanca yanlış seçenek gerekçeleri, reddedilen eşleşmede bulunmayan geçerli belgeyi anıyor. Anahtar ayrı; B/C gerekçelerini Almanca onayından sonra birlikte düzeltin. |
| C-UV-013, C-UV-016 | dört dil | Kaynak raporundaki konum işaretleme/koruma ve işaretlenmiş kaçış güzergâhı ayrımlarını DE incelemesiyle teyit edin. Bazı dillere özgü ek farklar dil tablosundadır. |
| C-UV-022, C-UV-023; C-ARZ-018, C-ARZ-022, C-ARZ-023 | dört dil | Mevcut WebP’lerde cevap için gereken Almanca etiketler var. Yalnızca hedef dil metnine bakan aday için görsel de erişilebilir olmalı. Eski 001–008 yerelleştirme notları hangi görsel ve kimliklerin etkilendiğini listeler. |
| C-AK-005 | dört dil | Almanca gerekçe RO 400’ün orta çizgisini tek konum gibi sunuyor. [Üretici kılavuzu](https://www.hirschi.com/media/itemfile/2022-06/284_211_1.pdf#page=9) ve `87e58b3` bulgusu uyarınca, merkez üst sınır olarak sorulursa mevcut çizgi II ve indeks korunabilir. Kılavuzun dillerinde sabit çeki oklu/merkez dingilli römork ifadesi farklılaşabildiğinden, atıf yapılacak araç tipinin ve sürümün uygunluğunu onaylayın. |
| C-AK-011 | dört dil | Alman kaynakta C seçeneği parçaları sayıp işlemi söylemiyor. [Kılavuzun §3.1’i](https://www.hirschi.com/media/itemfile/2022-06/284_211_1.pdf#page=11) işlemi doğruluyor; Almanca onay sonrası dört dilde eşleştirin. |
| C-AK-019 | dört dil | Kaynak kökte “Kontrollkarte” diyor; bağlı görsel etiketli mekanizma çizimi. Kök ve görseli onaylı tek bir ifadeye bağlayın. |

- 002 ve 006’da satırdaki `locale` ile dosya adındaki dil aynı. Diğer altı bankada dil dosya adından alınır. `topic`, `type`, `difficulty` gibi mevcut Almanca etiketler uygulamada aynen gösterilirse ayrıca yerelleştirme gerekir; banka biçiminde öğrenci metni eksikliği olarak sayılmadı. `language_de` alanı hedef dillerin inceleme onayı değildir.
- Görsel kaynaklar ve çeviri dalları değişmedi. 009–014, rezerv 015 ve Work 016/018 bu görevin kapsamı dışında. Onaylı Almanca sürüm geldiğinde değişen soru kimlikleri üzerinden hedefli inceleme yapın; mevcut dört dilde değişmeyen satırları gereksiz yere yeniden yazmayın.
