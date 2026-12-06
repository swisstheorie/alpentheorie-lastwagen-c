# Task 019 · Görsel ve çeviri yeniden eşleme listesi

Almanca dayanak: `adce353`, `quality/IMAGE_UPDATE_REQUIRED.json`. Task 004 görsel oluşturmuyor veya değişiklik yapmıyor. Yerelleştirilmiş açıklamalar, ilgili kategori klasöründeki `IMAGE_DESCRIPTIONS.<locale>.json` dosyalarında mevcut görsel kimliğine göre saklanır. Üretim talimatları öğrenci metnine aktarılmaz.

Task 019 sonrası onaylı görselleri mevcut `image_id`, kategori ve yol ile karşılaştırın. Bir görsel birden çok soruyu taşıyorsa, yeni sahne/etiketleri tüm bağlı sorular ve açıklamalarla birlikte kontrol edin. Bir bölünme veya kimlik değişikliği olursa `image_id` eşlemesini ve dört dildeki açıklama anahtarlarını aynı değişiklikte güncelleyin. Sayı, birim, yön, harf veya erişilebilir betimleme değiştiyse yalnız etkilenen soruların kök/seçenek/gerekçelerini yeniden inceleyin.

| Soru | Kategori ve görsel | Aynı görseli kullanan diğer sorular | Yeniden doğrulanacak alanlar |
|---|---|---|---|
| `C-LS14-016` | `ladungssicherung/images/ls14-04.webp` | C-LS14-013, C-LS14-014, C-LS14-015 | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-AGS-030` | `aggregate-und-systeme/images/c-ags-010.webp` | C-AGS-028, C-AGS-029 | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-UV-023` | `unfallverhalten/images/c-uv-zufahrt.webp` | C-UV-022 | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-BRA-034` | `bremsanlagen/images/c-bra-s12.webp` | C-BRA-035, C-BRA-036 | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-AGS-049` | `aggregate-und-systeme/images/c-ags-017.webp` | C-AGS-050, C-AGS-051 | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-AGS-010` | `aggregate-und-systeme/images/c-ags-004.webp` | C-AGS-011, C-AGS-012, C-AGS-076 | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-AK-001` | `anhaengerkupplungen/images/c-ak-pairs.webp` | C-AK-002 | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-AK-002` | `anhaengerkupplungen/images/c-ak-pairs.webp` | C-AK-001 | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-ARZ-011` | `arbeits-und-ruhezeit/images/c-arz-011.webp` | — | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-SBH-007` | `sichtbehinderungen/images/c-sbh-004.webp` | C-SBH-008 | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-SBH-019` | `sichtbehinderungen/images/c-sbh-010.webp` | C-SBH-020 | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-SBH-023` | `sichtbehinderungen/images/c-sbh-012.webp` | C-SBH-024 | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-FZW-001` | `fahrzeugwartung/images/c-fzw-oil.webp` | C-FZW-002 | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-FZW-003` | `fahrzeugwartung/images/c-fzw-cool.webp` | C-FZW-004 | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-LS14-005` | `ladungssicherung/images/ls14-02.webp` | C-LS14-006, C-LS14-007, C-LS14-008 | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-LS14-021` | `ladungssicherung/images/ls14-06.webp` | C-LS14-022, C-LS14-023, C-LS14-024 | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-TRV-032` | `transportvorschriften/images/c-res-gebiet.webp` | — | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-ARZ-015` | `arbeits-und-ruhezeit/images/c-arz-015.webp` | — | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-AK-005` | `anhaengerkupplungen/images/c-ak-height.webp` | — | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-STO-005` | `stoerungssuche/images/c-sto-003.webp` | C-STO-006 | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-STO-006` | `stoerungssuche/images/c-sto-003.webp` | C-STO-005 | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-LS14-029` | `ladungssicherung/images/ls14-08.webp` | C-LS14-030, C-LS14-031, C-LS14-032 | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-LS14-030` | `ladungssicherung/images/ls14-08.webp` | C-LS14-029, C-LS14-031, C-LS14-032 | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-LS14-031` | `ladungssicherung/images/ls14-08.webp` | C-LS14-029, C-LS14-030, C-LS14-032 | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-LS14-035` | `ladungssicherung/images/ls14-09.webp` | C-LS14-033, C-LS14-034, C-LS14-036 | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-VS-046` | `verkehrsregeln-und-signale/images/c-vs-tempo.webp` | C-VS-026 | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |
| `C-SBH-031` | `sichtbehinderungen/images/c-res-spiegel.webp` | — | `image_id`, dört dilde görsel açıklaması; değişen görsel ipucu varsa kök/seçenek/gerekçe |

Mevcut 001–008 WebP etiketlerinin bir bölümü hâlâ Almancadır. Bu liste Task 017’nin hedefli işaretlerini kapsar; Task 019 başka bir varlığı değiştirirse aynı karşılaştırma o varlık ve bağlı sorular için de yapılmalıdır. Yeni görseller görülmeden uygunluk veya uzman onayı verilmez.

Aynı kimlik iki kategoride yer alabilir: `c-res-holz` (002/005) ve `c-rad-002` (004/013). Açıklama ve yol eşleştirmesinde global `image_id` yerine `(kategori, image_id)` çifti kullanılmalıdır.
