# AlpenTheorie Lastwagen C: merkezi veri bütünlüğü kontrolü

Kontrol tarihi: 6 Aralık 2026 (UTC). Kontrol, aşağıdaki sabit Git commit’leri üzerinden salt okunur yürütüldü. Bu dal yalnızca raporu ekler. Task 016 ve Task 018, içerik doğruluğu, telif ve görsel kalite incelemesi kapsam dışıdır.

## Sonuç

- **600 Almanca soru, 14 müfredat kategorisi, 15 üretim dalı.** 015 rezerv dalıdır; ayrı sınav kategorisi değildir.
- **600 benzersiz soru ID’si; A/B/C: 200/200/200.** 487 görselli soru (%81,2), 113 görselsiz soru. 600 kayıt da taslak ve uzman incelemesi bekliyor.
- **Görsel:** 487 soru bağlantısı çözüldü; eksik görsel, sahipsiz WebP veya farklı içeriğe işaret eden görsel ID’si yok. 252 dosya konumu, 244 benzersiz içerik, rezervde 8 kasıtlı kopya.
- **Kaynak:** 1.896 soru atfının tamamı kendi dalındaki kayıt listesinde çözülüyor. 222 kaynak kaydı, 201 farklı kod; tekrar eden 21 kodda URL, madde/kapsam veya sürüm çakışması yok.
- **Çeviri:** 001–008’de dört dilde 32 dosya ve 1.032 kayıt; 258 Almanca sorunun her biri için dört karşılık mevcut.

## 1. Üretim envanteri ve rezerv dağılımı

| Kategori | Ana banka | Rezerv ek | Toplam | Görselli | A/B/C |
|---|---:|---:|---:|---:|---|
| 2.1 Arbeits- und Ruhezeit | 24 | 4 | 28 | 23 | 10/9/9 |
| 2.2 Transportvorschriften | 30 | 7 | 37 | 29 | 13/12/12 |
| 2.3 Unfallverhalten | 24 | 5 | 29 | 27 | 9/10/10 |
| 2.4 Radwechsel | 15 | 0 | 15 | 12 | 5/5/5 |
| 2.5 Gewichte und Abmessungen | 75 | 3 | 78 | 63 | 26/26/26 |
| 2.6 Sichtbehinderungen | 30 | 1 | 31 | 25 | 10/10/11 |
| 2.7 Reifen | 30 | 0 | 30 | 24 | 10/10/10 |
| 2.8 Anhängerkupplungen | 30 | 0 | 30 | 24 | 10/10/10 |
| 2.9 Störungssuche | 30 | 0 | 30 | 24 | 10/10/10 |
| 2.10 Fahrzeugwartung | 30 | 0 | 30 | 24 | 10/10/10 |
| 2.11 Aggregate und Systeme | 75 | 4 | 79 | 64 | 26/26/27 |
| 2.12 Bremsanlagen | 75 | 0 | 75 | 60 | 25/25/25 |
| 2.13 Verkehrsregeln und Signale | 45 | 2 | 47 | 39 | 16/16/15 |
| 2.14 Ladungssicherung | 60 | 1 | 61 | 49 | 20/21/20 |
| **Toplam** | **573** | **27** | **600** | **487** | **200/200/200** |

Rezervin 27 kaydı, sekiz mevcut kategoriye `category_code` ve `category_path` ile doğru bağlanıyor. 22’si görselli. Rezerv cevap dağılımı 9/9/9; rezerv öncesi dağılım 191/191/191.

| Kategori | Ek sorular | Görselli ek | Kimlikler |
|---|---:|---:|---|
| 2.1 | 4 | 3 | `C-ARZ-025`, `C-ARZ-026`, `C-ARZ-027`, `C-ARZ-028` |
| 2.2 | 7 | 5 | `C-TRV-031`, `C-TRV-032`, `C-TRV-033`, `C-TRV-034`, `C-TRV-035`, `C-TRV-036`, `C-TRV-037` |
| 2.3 | 5 | 3 | `C-UV-025`, `C-UV-026`, `C-UV-027`, `C-UV-028`, `C-UV-029` |
| 2.5 | 3 | 3 | `C-GAM-076`, `C-GAM-077`, `C-GAM-078` |
| 2.6 | 1 | 1 | `C-SBH-031` |
| 2.11 | 4 | 4 | `C-AGS-076`, `C-AGS-077`, `C-AGS-078`, `C-AGS-079` |
| 2.13 | 2 | 2 | `C-VS-046`, `C-VS-047` |
| 2.14 | 1 | 1 | `C-LS14-061` |

## 2. JSON şeması ve eksik alanlar

77 JSON dosyası ayrıştırıldı (15 banka, 15 görsel manifesti, 15 kaynak listesi, 32 çeviri). Hiçbir JSON nesnesinde aynı anahtar iki kez tanımlanmamış. Almanca banka kayıtlarının **15 ortak çekirdek alanı** eksiksiz: `id`, `category`, `objective_id`, `topic`, `type`, `difficulty`, `question`, `options`, `correct_index`, `explanation`, `option_explanations`, `image_id`, `source_refs`, `review_status`, `version`. Her soruda üç ayrı, boş olmayan seçenek, üç dolu seçenek gerekçesi ve 0–2 aralığında bir tam sayı cevap indeksi var. `C-LS14-*` gibi sayı içeren geçerli kategori önekleri de ID kontrolüne dahil edildi. Bu kontrol, doğru işaretlenen seçeneğin teknik içeriğinin doğruluğunu onaylamaz.

| Sunum biçimi | Kayıt |
|---|---:|
| 15 ortak alan | 408 |
| Çekirdek + `locale`, `academy_ref` | 30 |
| Önceki biçim + `reuse_tags` | 135 |
| Önceki biçim + rezerv bağlantısı (`category_code`, `category_path`) | 27 |

**Birleştirme notu:** `locale` 408 kayıtta belirtilmemiş; bunlar `bank.de.json` dosyalarından geliyor. `academy_ref` 408 kayıtta yok, diğer 192 kayıtta `null`. `reuse_tags` 438 kayıtta yok. `category_code` ve `category_path` 573 ana banka kaydında yok; kategori dal ve dosya yolundan belirlenebiliyor. Bunlar boş soru alanı değil, ortak içe aktarma şemasında açıkça ele alınması gereken biçim farklarıdır. 113 `null` görsel ID’si, görseli olmayan sorulardır.

## 3. Görseller ve aynı içerik

Her `image_id`, aynı anlık görüntüdeki `IMAGE_MANIFEST.json` üzerinden bir WebP yoluna bağlandı; dosya varlığı ve byte boyutu Git ağaç kayıtlarıyla kontrol edildi. 252 manifest girdisinin tamamının dosya boyutu eşleşiyor; kullanılmayan manifest girdisi veya manifest dışında kalan WebP yok. Dosya içeriği eşitliği için Git blob SHA kullanıldı; görsel benzerlik, görüntü kod çözücü testi ve görsel içerik doğruluğu bu kontrolün parçası değildir. `quality` meta alanı 80 manifest girdisinde yok; bu, WebP’nin eksik veya okunamaz olduğu anlamına gelmez.

Rezerv manifestinde `byte_identical` işaretli 8 kopyanın tamamı orijinal dosyasıyla aynı Git blob’una işaret ediyor. Birleştirme veya dışa aktarma sırasında, soru bağlantıları korunarak bunlar tek varlık olarak ele alınabilir.

| Ortak görsel kimliği | Orijinal dal | Git blob SHA |
|---|---|---|
| `c-arz-004` | `work-task-001-bank` | `3449e3592ce83f108e285e959cdfd623899af0f6` |
| `c-trv-014` | `work-task-002-transportvorschriften` | `b0d31c32733d1bbb380272a785c7f92bc30342e4` |
| `c-rad-002` | `work-task-004-radwechsel` | `09457a4eaae838d538a5e04aaf34df047a380546` |
| `c-gam-005` | `work-task-005-gewichte-und-abmessungen` | `af1dd7e01483259b2d6c0b1d9fcf8effb435d6cb` |
| `c-ags-002` | `work-task-011-aggregate-und-systeme` | `843729f52b4f89f2824c3bc41bb0571fbedec72e` |
| `c-ags-004` | `work-task-011-aggregate-und-systeme` | `17df3d2a518ba67d5239d2198ee6b6cf79bf00eb` |
| `c-ags-016` | `work-task-011-aggregate-und-systeme` | `4493179351c27e358c8ec93a363cae03cef82b37` |
| `c-vs-tempo` | `work-task-013-verkehrsregeln-und-signale` | `a9dd74d51dfa5e4904f0cc46fe302f44f8a7ef67` |

## 4. Kaynak kodları ve meta veri

Her kaynak kodu kendi bankasının kaynak listesinde arandı; 001’in listesi kategori klasörü yerine `sources/SOURCE_REGISTER.json` dosyasında. Tekrarlı kodlar URL, `provision` ve `version` alanlarıyla karşılaştırıldı. 21 tekrarın tamamı rezervdeki aynı kaynak referansları; bir kodun farklı belgelere veya bölümlere çözüldüğü örnek yok. Kayıt URL’lerine yeniden erişim veya mevzuatın içerik doğrulaması yapılmadı.

`AGS-ASA24`, `AGS-ASA25`, `AGS-RAIL`, `AGS-VZV`, `ARV1-A14A`, `ARV1-A14B`, `ASA-6.2`, `GAM-ASA-1.5`, `LS14-ASA-ABGRENZUNG`, `LS14-VZV`, `SBH-ASA31`, `SBH-VZV26`, `TRV-ASA-15`, `TRV-VZV-22`, `UV23-ASA`, `UV23-V56`, `UV23-VZV`, `VS13-ASA`, `VS13-VZV`, `VZV-AN11-II-2.1`, `VZV-AN11-II-2.5`.

**Kaynak meta verisi:** 54 kayıt ayrı `title` alanı içermiyor. Bunların 19’unda ayrı `version` alanı da yok; tüm kayıtlarda URL, hüküm/konu tanımı ve doğrulama tarihi var. Alan yokluğu kaynak bağlantısının kayıp olduğu anlamına gelmez. Kapsam karşılaştırması için kullanılan iki kayıt yerel banka sorularından doğrudan referanslanmıyor: `001/ASA-6.1` ve `014/LS14-ASA-ABGRENZUNG`; ikincisi rezerv bankasında kullanılıyor.

| Üretim görevi | `title` yok | `version` yok | İlgili kodlar |
|---|---:|---:|---|
| 003 | 9 | 0 | `UV23-VZV`, `UV23-ASA`, `UV23-V23`, `UV23-V54`, `UV23-V55`, `UV23-V56`, `UV23-SVG`, `UV23-BR`, `UV23-TUN` |
| 007 | 12 | 12 | `RF27-MESS`, `RF27-VZV`, `RF27-ASA`, `RF27-LAW`, `RF27-MARK`, `RF27-R54`, `RF27-LI`, `RF27-GROOVE`, `RF27-PART`, `RF27-WEAR`, `RF27-PRESS`, `RF27-REPAIR` |
| 008 | 7 | 7 | `AK28-VZV`, `AK28-ASA`, `AK28-R55`, `AK28-RO`, `AK28-JSK`, `AK28-AK`, `AK28-AKS` |
| 013 | 21 | 0 | `VS13-VZV`, `VS13-ASA`, `VS13-ASTRA`, `VS13-S16`, `VS13-S17`, `VS13-S19`, `VS13-S20`, `VS13-S21`, `VS13-S22`, `VS13-S23`, `VS13-S26`, `VS13-S28`, `VS13-S29`, `VS13-S32`, `VS13-S79`, `VS13-V4`, `VS13-V5`, `VS13-V9`, `VS13-V10`, `VS13-V36`, `VS13-V38` |
| 015 | 5 | 0 | `UV23-VZV`, `UV23-ASA`, `UV23-V56`, `VS13-VZV`, `VS13-ASA` |

## 5. Çeviri envanteri

| Görev | Çeviri anlık görüntüsü | fr-CH | it-CH | tr | sq |
|---|---|---:|---:|---:|---:|
| 001 | [`cf62263`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/tree/cf62263e924ed7ac6493cb1675b18138278ed902/questions/C/arbeits-und-ruhezeit) | 24 | 24 | 24 | 24 |
| 002 | [`f5c18db`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/tree/f5c18db6b6a5cf6d0e1759a2473129dcc4424dd7/questions/C/transportvorschriften) | 30 | 30 | 30 | 30 |
| 003 | [`f5045e2`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/tree/f5045e2808117eb1ecf47b3523404b06e9b7cc62/questions/C/unfallverhalten) | 24 | 24 | 24 | 24 |
| 004 | [`e609477`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/tree/e609477e90defcdb2c4a53307a463b2f011a5236/questions/C/radwechsel) | 15 | 15 | 15 | 15 |
| 005 | [`a67a51d`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/tree/a67a51d6887bd28e3cfb9e072732500cba05125e/questions/C/gewichte-und-abmessungen) | 75 | 75 | 75 | 75 |
| 006 | [`2201a65`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/tree/2201a65ad626c77c0ec810d8cb603811801cec4c/questions/C/sichtbehinderungen) | 30 | 30 | 30 | 30 |
| 007 | [`3e26303`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/tree/3e26303d494d6a8c6e7a34f25fe34f7c474e1861/questions/C/reifen) | 30 | 30 | 30 | 30 |
| 008 | [`8ac85c0`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/tree/8ac85c0389f2e2a28e593c487751b7aa67983023/questions/C/anhaengerkupplungen) | 30 | 30 | 30 | 30 |
| **Toplam (dil başına 8 dosya)** | **32 dosya** | **258** | **258** | **258** | **258** |

Dosyalar `bank.fr-CH.json`, `bank.it-CH.json`, `bank.tr.json`, `bank.sq.json`. Her çeviri dalındaki Almanca banka blob’u, ilgili üretim dalının Almanca bankasıyla eşleşiyor. Çeviri dosyalarında ID sırası, doğru cevap indeksi, görsel ID’si, kaynak kodları ve düzenleme/uzman inceleme alanları korunmuş. Lokalize metin alanları dolu. Bu yapısal karşılaştırma, çevirinin anlam doğruluğunu veya emsal seçeneklerin anlamsal sırasını onaylamaz. 009–014 ve 015 rezervindeki 342 Almanca soru bu teslim edilen çeviri envanterinde yer almıyor.

## 6. Üretim kaynakları (sabit Git anlık görüntüleri)

| Görev ve dal | Almanca banka | WebP dosya konumu |
|---|---|---:|
| `work-task-001-bank` | [`664dbbb`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/blob/664dbbbdff6057a3355a3120437893fc143f14ac/questions/C/arbeits-und-ruhezeit/bank.de.json) | 20 |
| `work-task-002-transportvorschriften` | [`4bd2a59`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/blob/4bd2a596406010d528606e506c15d881e34f8cc6/questions/C/transportvorschriften/bank.de.json) | 15 |
| `work-task-003-unfallverhalten` | [`01f8b4d`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/blob/01f8b4d40d8d5157ab3a133c61dcfeb17a9581b5/questions/C/unfallverhalten/bank.de.json) | 9 |
| `work-task-004-radwechsel` | [`e109312`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/blob/e1093127146ba5497003429d7fd3d6fe4fef3fc3/questions/C/radwechsel/bank.de.json) | 12 |
| `work-task-005-gewichte-und-abmessungen` | [`a98e84d`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/blob/a98e84da8750cd5946f40416d710e5a2e5b6e8a7/questions/C/gewichte-und-abmessungen/bank.de.json) | 20 |
| `work-task-006-sichtbehinderungen` | [`8ce38a2`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/blob/8ce38a2f2aaa56d03ca431796026897e953996fc/questions/C/sichtbehinderungen/bank.de.json) | 12 |
| `work-task-007-reifen` | [`3be7680`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/blob/3be7680d0dacdb6196c03dc0540c35730f09d124/questions/C/reifen/bank.de.json) | 21 |
| `work-task-008-anhaengerkupplungen` | [`4f05c14`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/blob/4f05c141873bd813fd791098f3ef1e036cbdbfad/questions/C/anhaengerkupplungen/bank.de.json) | 19 |
| `work-task-009-stoerungssuche` | [`1666677`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/blob/16666773781696fc82cfc9f7bd2961aa171b5f57/questions/C/stoerungssuche/bank.de.json) | 12 |
| `work-task-010-fahrzeugwartung` | [`3d04b24`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/blob/3d04b24f07eeac42c2849bf2e8d0b6a0b3c31316/questions/C/fahrzeugwartung/bank.de.json) | 12 |
| `work-task-011-aggregate-und-systeme` | [`3d3bfb5`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/blob/3d3bfb5784691a290384a966b6e632113889fa83/questions/C/aggregate-und-systeme/bank.de.json) | 20 |
| `work-task-012-bremsanlagen` | [`dc4fbc4`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/blob/dc4fbc4dc28f870d92d4692909bcd95e33502ae1/questions/C/bremsanlagen/bank.de.json) | 20 |
| `work-task-013-verkehrsregeln-und-signale` | [`fc4d708`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/blob/fc4d708e134b8de41aa47d62ddf97193bd20f6bf/questions/C/verkehrsregeln-und-signale/bank.de.json) | 30 |
| `work-task-014-ladungssicherung` | [`7ca70f9`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/blob/7ca70f9b3df7e6ad7049f2c0c5b4cf129c50a43a/questions/C/ladungssicherung/bank.de.json) | 12 |
| `work-task-015-reserve` | [`3660184`](https://github.com/swisstheorie/alpentheorie-lastwagen-c/blob/36601846787c8df00682e3f69818b46a1674004d/questions/C/reserve/bank.de.json) | 18 |

Yöntem: JSON ayrıştırma ve yinelenen anahtar taraması; alan, tür, boş içerik ve kimlik denetimi; cevap indeksi sayımı; rezerv kategori eşleştirmesi; Git ağaç/manifest ve blob karşılaştırması; dal bazında kaynak referansı çözümleme; çeviri bankalarının Almanca kaynakla yapısal karşılaştırması. Bulgular bilgi amaçlıdır; veri düzeltmesi yapılmamıştır.
