# Dosya adları nasıl okunur?

Bu klasördeki her dosyanın adı aynı sırayla yazılır, parçalar alt çizgiyle (_) ayrılır.
Klasörde ada göre sıraladığında dosyalar önce aya, sonra kaynağa göre dizilir.

```
202611 _ A _ Sinir _ Ekim2026 _ Aylik _ KTB _ ind_29.11.2026 .xls
  │      │    │        │         │       │        │
  │      │    │        │         │       │        └─ indirildiği gün
  │      │    │        │         │       └─ kurum
  │      │    │        │         └─ ne sıklıkla yayımlanır
  │      │    │        └─ verinin ait olduğu dönem
  │      │    └─ veri türü (gerekirse arkasına alt ad)
  │      └─ kaynak harfi (sitedeki bölüm harfiyle aynı)
  └─ arşiv ayı: indirildiği ay (YYYYAA). Dosya eskiyince Arsiv\<bu ay>\ klasörüne gider.
```

## Parçalar

| Parça | Değerler |
|---|---|
| Harf ve veri türü | A `Sinir` · B `GelirGider` · C `Konaklama` · D `AntalyaHavalimani` · E `Tuik` · yeni kaynaklar F, G… |
| Alt ad (aynı türde birden çok dosya varsa) | B: `Gelir`, `Gider`, `OrtHarcama` · E: `Gelir`, `Gider`, `GelisNedeni`, `HarcamaTuru`, `KisiBasi`, `ZiyaretciGeceleme`, `Gurbetci_Gelir`, `Gurbetci_Geceleme`, `Gurbetci_HarcamaTuru` |
| Dönem | Ay: `Ekim2026` · Çeyrek: `3Ceyrek2026` · Yıl: `2025` |
| Frekans | `Aylik` · `Ceyreklik` · `Yillik` |
| Kurum | `KTB` (Kültür ve Turizm Bakanlığı YİGM) · `TUIK` · `AHMIA` (Antalya Havalimanı Mülki İdare Amirliği) |
| İndirme günü | `ind_GG.AA.YYYY` |

Türkçe harf kullanılmaz (Sinir, Eylul, Subat…), böylece bağlantılarda ve GitHub'da sorun çıkmaz.

## Örnekler

| Dosya | Okunuşu |
|---|---|
| `202611_A_Sinir_Ekim2026_Aylik_KTB_ind_29.11.2026.xls` | Sınır istatistikleri, Ekim 2026 verisi, aylık, KTB; 29 Kasım'da indirildi |
| `202612_A_Sinir_Ekim2026_Aylik_KTB_ind_03.12.2026.xls` | Aynı Ekim verisinin 3 Aralık'ta yeniden inen hali (KTB dosyayı güncellemiş) |
| `202611_B_GelirGider_Gelir_3Ceyrek2026_Ceyreklik_KTB_ind_06.11.2026.xls` | Turizm geliri, III. çeyrek 2026'ya kadar, KTB |
| `202611_D_AntalyaHavalimani_Ekim2026_Aylik_AHMIA_ind_03.11.2026.pdf` | Havalimanı milliyet tablosu, Ekim 2026 |

## Bilinmesi gerekenler

- **`DonemBelirsiz`** yazan dosya: indirme betiği B ve E dosyalarının dönemini adlarından okuyamaz. Claude "güncelle" sırasında dosyayı açıp doğru dönemle yeniden adlandırır. `kontrol_raporu.txt` bunu ✗ olarak gösterir.
- **Kütüphane** (`Kutuphane\`) farklı bir düzen kullanır: dönem sayıyla ve başta (`C_aylik_2026-09_20261106.xlsx`, `D_aylik_2026-10_20261103.pdf`), çünkü orada 24 aylık seri yan yana durur ve sayıyla sıralanmalıdır.
- **Arşiv** (`Gelen\Arsiv\`) içindeki 30.11.2026'dan önceki dosyalar eski adlarıyla kalır.
- Kural 30.11.2026'da Cogito tarafından belirlendi. Kaynak: `PROJE_NOTLARI.md`, 3. bölüm.
