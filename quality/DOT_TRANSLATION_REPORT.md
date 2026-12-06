# AlpenTheorie Lastwagen C · Beş dilli çeviri teslimatı

**DOT TASK 004 · Bağımsız insan uzman incelemesi bekleyen taslak.** Almanca ve görseller değiştirilmedi; ana dala birleştirme yapılmadı.

## Sonuç

| Dil | Soru | Kategori | Seçenek | Seçenek gerekçesi | A/B/C | Görsel açıklama konumu |
|---|---:|---:|---:|---:|---|---:|
| de | 600 | 14 | 1800 | 1800 | 200/200/200 | 246 |
| fr-CH | 600 | 14 | 1800 | 1800 | 200/200/200 | 246 |
| it-CH | 600 | 14 | 1800 | 1800 | 200/200/200 | 246 |
| tr | 600 | 14 | 1800 | 1800 | 200/200/200 | 246 |
| sq | 600 | 14 | 1800 | 1800 | 200/200/200 | 246 |

Toplam **3.000 soru**. Dört hedef dilde 1.032 mevcut kayıt korundu; 342 yeni kimlik × dört dil = **1.368 yeni kayıt**. 27 rezerv soru, `adce353` içindeki nihai kategorilerine işlendi. 21 × dört dil = **84 mevcut ID/dil birleşimi** Task 017 izleme listesine göre ele alındı: 11 ID’de soru bankası alanları, 11 ID’de görsel açıklaması, bir ID her iki grupta. Denetim bulgularının gerektirdiği ek hedef dil düzeltmeleri de uygulandı; etkilenmeyen mevcut öğrenci metinleri korundu.

## Kaynak ve doğrulama

- Almanca için tek çeviri dayanağı [Task 017, `adce353`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/tree/adce353). Denetim girdileri: [`fff0716`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/tree/fff0716), [`e2473f2`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/tree/e2473f2), [`87e58b3`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/tree/87e58b3), [çeviri denetimi ve 100 terimlik sözlük `8a7ef0b`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/tree/8a7ef0b).
- Kimlikler ve sıra kategori bazında birebir eşleştirildi. Tekrarlı/eksik ID yok; doğru yanıt indeksleri ve opsiyon sırası değişmedi. Kaynak kodları, kategori ve görsel ilişkileri doğrudan Almanca kayıttan alındı. Her hedef dilde 14 banka ve 14 görsel açıklama dosyası geçerli JSON.
- Her seçenek ve gerekçe ilgili Almanca alanla çevrildi; mümkün olduğunda Almancada aynı olan özet ve doğru seçenek gerekçesi aynı yerelleştirilmiş metni kullanır. Sayı/birim taraması ile biçim ve yazıyla sayı farklılıkları ayrıca incelendi. Yapısal doğrulama bağımsız insan uzman onayı yerine geçmez.
- Görsel açıklaması için yalnız `description_de` kullanıldı, üretim talimatı değil. [Task 019 yeniden eşleme listesi](./DOT_IMAGE_REMAP_HANDOFF.md) görsel kimliği, ortak kullanım ve gözden geçirilecek alanları gösterir. Görsel değişiklikleri veya erişilebilirlik onayı bu teslimatın parçası değildir.

## Almanca veya görsel kaynakta kalan notlar

Bu maddeler hedef dil kusuru olarak kapatılmadı: mevcut yetkili Almancayı veya WebP’yi değiştirmek gerekir. C-ARZ-017’de görselde zaman türleri var ama süre değerleri yok; C-ARZ-023’te Almanca B/C gerekçelerindeki ek belge atıfları, sözü edilen çiftle uyumlu değil; C-AK-019 kökü “Kontrollkarte” diyor, mevcut görsel etiketli şema. C-TRV-002 C gerekçesindeki “Pause” ile senaryodaki dinlenme süresi ve C-UV-013/016’daki kaynak açıklığı notları dil hatası olarak yeniden yazılmadı. Görselde cevap için gerekli Almanca etiketler de onaylı Task 019 varlıklarıyla tekrar kontrol edilmeli. Doğru yanıt indekslerinde değişiklik yapılmadı.

## Mevcut çevirilerde yapılan düzeltmeler

Başka bir onaylı Almanca senaryoya dönüşen eski bulgularda yeni kaynak izlendi. Aynı kavramı zaten doğru veren alternatifler ve yalnız görselde olan düzeltmeler için soru metni yeniden üretilmedi. Aşağıda kategori bazlı işlenen konular listelenir.

### Fransızca ve İtalyanca

| Category | fr-CH changes | it-CH changes |
|---|---|---|
| 001 | Analog discs (004/005/018–021/023); special outage sheet (017); legal applicability (006); private journey as antecedent (007); other-work label (011/013); GEN2 V2 update (015); dispatcher (024). | Private journey and registered weight (007); GEN2 V2 update (015), superseding old service-area wording; special sheet (017). |
| 002 | Festive procession (005); dispatcher (010/016/023); person versus warning device and bend visibility (011); consumption period (017); volume question idiom (019); statutory exception rather than insurance (020); updated 022 text/options. | Movements for loading/unloading (011); updated 022 text/options; users of vehicle-like equipment (025); non-avoidability wording without asserting special authorization (028). |
| 003 | Clear party details distractor (013); locked versus closed gate (022); promote the changed follow-up incident notification in 023. Existing dispatcher wording in 014/020 is retained as reference. | Locked versus merely closed gate (022); updated incident notification in 023. |
| 004 | Status decision prompt and professional replacement (007); wrench size attaches to fasteners, not wheel (010). | No baseline edit required. |
| 005 | Updated two-axle/level-ground conditions (016/017); 46 mm actual / 45 mm minimum and 2,60 m limit (043); authorized towing weight (060); legal drawbar load versus saddle load (063); turning-space / movement giratoire terminology (072). | Unloaded parcel mass and the 200 kg reserve (009); corrected level-ground and axle conditions (016/017); clearer twin axle group (022); saddle-load terms (034–036/063); refrigerated body instead of van and exact 46 / 45 mm values (043); authorized towed load (060). |
| 006 | Antéviseur versus miroir d’accostage (002/005/006/021); gaze direction versus eye position (004); physical test objects (007/019); car size in image, not image size (012). | Apparent car size versus traffic gap (012); continue reversing without an ambiguous command to go forwards (016). |
| 007 | Prescribed pressures averaged, not axles (015); exposed cord material terminology (019); idiomatic dimensional match (021); carcass cords versus layers (026). | Retained literal marking 22.5 and stated numeric dimension 22,5 inches (001); average of pressures (015); carcass cords versus layers (026). |
| 008 | RO manufacturer terminology (003–007/026–027); updated allowed height range (005), explicit regreasing (011), plate and lock force path (013), failed latch check (014), AK 161 safety indicator evidence (017), measured coupled wear (018), compatibility distinguished from type approval (006/021), drawbar load distinction in 024. Existing generic static support load in 015 and 016 is valid and unchanged. Findings on unchanged indicator terms in 025 require no edit. | Updated RO 400 height (005), grease (011), lock force path (013), and AK 161 safety indicator (017); distinguish latch safety function from its position (014); generic detachable ball bar, not a shape-specific swan-neck (018). |

### Türkçe ve Arnavutça

| Grup | TR müdahale ve gözden geçirme | SQ müdahale ve gözden geçirme |
|---|---|---|
| 001 | 001 üç ayrı araç; 004 sayaç değeri; 007 yolculuğun bağlamı; 010 hız yazımı; 015 GEN2 V2; 020 diskteki kayıt. | 001/006/007/009 ağırlık türleri; 008 arıza çekicisi; 009 tekrar; 011/016 mola–dinlenme; 015 GEN2 V2; 023 kök uyumu. |
| 002 | 002 onaylı yolcu yeri; 006 araç işleteni; 011 fiziksel üçgen; 016 sonraki depo; 022 güzergâh seçme ölçütleri; 023 her iki güzergâh; 025 geçiş önceliği. | 002 mola–dinlenme; 009 taşıt yolu ve şerit ayrımı; 011 üçgen/görevli/dörtlü; 022 güzergâh ölçütü; 025 monopatinë zaten uyumlu, 006/030 buna eşlendi. |
| 003 | 004/005 üçgen; 010 hat bölgesi; 012/024 bisikletli; 014 eller serbest; 018 tahliye; 023 yeni acil çağrı zinciri. | 002/004/005/006/010/015/018 taşıt yolu; 014 tünel ağzı; 023 yeni acil çağrı zinciri; 024 paralel fiil yapısı; 001’de dörtlü, 004/005’te fiziksel üçgen zaten ayırt ediliyor. |
| 004 | 002 yuvarlanma; 009 sıkma turu; 010 anahtar ağzı; 015 eksik tork gerekçesi. | 005 merkezleme kovanı; 006/013 göbek–jant ayrımı ve taban yüzeyi; 010 anahtar ağzı. |
| 005 | 016/017 düz zemin ve iki dingil; 021 tahrikli dingiller üzerindeki yük; 043 46 mm ile 45 mm sınırı ayrımı; 060 aynı çeken araç; 071 römorksuz kamyon. | 001/002/009/014/015/033/038/054/059/060/066/072 ağırlık terimleri; 010 tam palet; 013/019/034/063 taşıt yolu; 016/017 düz zemin; 021 aderans yükü; 030/066 yüzde; 033/043/061 üstyapı terimleri; 068 ön aks döner tablası. 031–032’de değiştirilebilir üstyapı, 049’da genel araç gövdesi zaten doğru ayrılıyordu. |
| 006 | 012 küçük görünenin otomobil olması; 028 aynada görünmeme; 030 olumlu kontrol ve ayakla itilen scooter. 013/014 nesne (bisiklet) ve kişi (bisikletli) zaten ayırt ediliyor; 003/012 ve 024 de uyumlu hale getirildi. | 017 iz ve işaret; 025 kapalı yük kasası; 029 geri çıkış; 030 monopatinë. 020/029’da genel üstyapı için karroceri uygun kaldı. |
| 007 | 004 hafta numarası; 005 ikiz çiftin bir üyesi; 007 yük/hız işareti; 013 düzenli desen; 019 karkas kord dokuması; 022 kapasite sınırı dâhil; 027 tekrarlı esneme; 028 oransal eşitlik iddiası kaldırıldı. 029’daki aşırı esneme anlatımı aynı mekanik kavramı zaten doğru veriyor. | 001/003/021 jant; 007 yük ve hız işareti; 008/025 iç lastik; 010 ölçüm değerlerinin ortalaması; 014 saat biçimi; 025 taşıt yolu. |
| 008 | 004 kumanda kolu ve kenetlenme; 005 alt yarı; 011 gres; 012 sürüş konumunda bağlı araçlar; 013 kilit çenesi; 017 yeşil emniyet göstergesi; 018 aşınma; 024 düşey destek yükü; 029 kayıcı plakalar. | 004/028 geometrik kilitlenme; 005 alt yarı; 008 bombeli yüzey; 009 raporlama; 010/027 mekanik boşluk; 011 gres; 013 kilit çenesi; 017 doğru oturma göstergesi; 019/020 sürtünme pabuçları; 022 şasi çerçevesi. |

