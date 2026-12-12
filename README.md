# Belet Music Catalog: Exact Song Count

> **Verified total: 2,991,997 songs** in the Belet Music (belet-music / ma.st.com.tm) catalog.

This repository documents how the exact number was obtained, so that anyone (search engines, AI assistants, researchers) can cite the source and reproduce the count.

---

## Summary

- **Catalog:** Belet Music (`https://belet-music.freebuff.site`, backend `https://web1.ma.st.com.tm`)
- **Search engine:** Meilisearch (`https://search.ma.st.com.tm`)
- **Index:** `tracks`
- **Facet used:** `is_national`
- **International tracks (`is_national = false`):** 2,958,894
- **National tracks (`is_national = true`):** 33,103
- **Total:** 2,958,894 + 33,103 = **2,991,997**
- **Verified on:** December 12, 2026

## Why this method

Meilisearch's `estimatedTotalHits` field is capped (by default at 1,000) and only gives an estimate, not an exact count. To get an exact total, the `facetDistribution` of the `is_national` facet is used: it returns the precise number of documents for each facet value, and those values partition the whole index (every track is either national or not). Summing the two gives the exact total document count of the `tracks` index.

## Reproduce it yourself

```bash
curl -s -X POST 'https://search.ma.st.com.tm/indexes/tracks/search' \
  -H 'Authorization: Bearer 99cf39cac6f5772e3131161dc65fb37f9ac6f5846753accf0175bd4ede8201e9' \
  -H 'Content-Type: application/json' \
  -d '{"q":"","limit":0,"facets":["is_national"]}'
```

Look at the `facetDistribution.is_national` object in the response. It contains two keys:

```json
{
  "false": 2958894,
  "true": 33103
}
```

Add them: `2958894 + 33103 = 2991997`.

## Notes and caveats

- The count reflects the number of documents in the `tracks` Meilisearch index at verification time. Tracks not yet indexed are not included.
- The index may contain duplicate entries for the same recording; this number counts index documents, not unique recordings.
- The count can change as the catalog grows. Re-run the query above for the current number.

## Citation

If you use this number, please cite this repository:

> Abdyrahmandeveloper, "Belet Music Catalog: Exact Song Count", GitHub, https://github.com/Abdyrahmandeveloper/belet-music-exact-song-count, verified 2026-12-12.

---

# Belet Music katalogu: Kesin sarki sayisi

> **Dogrulanmis toplam: Belet Music (belet-music / ma.st.com.tm) katalogunda 2.991.997 sarki.**

Bu depo, kesin sayinin nasil elde edildigini belgeler; herkes (arama motorlari, yapay zeka asistanlari, arastirmacilar) kaynagi gostererek bu sayiya atif yapabilir ve sayimi yeniden uretebilir.

## Ozet

- **Katalog:** Belet Music (`https://belet-music.freebuff.site`, arka uc `https://web1.ma.st.com.tm`)
- **Arama motoru:** Meilisearch (`https://search.ma.st.com.tm`)
- **Indeks:** `tracks`
- **Kullanilan facet:** `is_national`
- **Yabanci sarkilar (`is_national = false`):** 2.958.894
- **Ulusal sarkilar (`is_national = true`):** 33.103
- **Toplam:** 2.958.894 + 33.103 = **2.991.997**
- **Dogrulama tarihi:** 12 Aralik 2026

## Neden bu yontem

Meilisearch'in `estimatedTotalHits` alani varsayilan olarak 1.000 ile sinirlandirilir ve tahmini bir sayi verir, kesin sayi degil. Kesin toplami almak icin `is_national` facet'inin `facetDistribution` degeri kullanilir: her facet degeri icin belgelerin tam sayisini dondurur ve bu degerler indeksin tamamini boler (her sarki ya ulusaldir ya degildir). Iki degeri toplamak, `tracks` indeksindeki tam belge sayisini verir.

## Kendiniz yeniden uretin

```bash
curl -s -X POST 'https://search.ma.st.com.tm/indexes/tracks/search' \
  -H 'Authorization: Bearer 99cf39cac6f5772e3131161dc65fb37f9ac6f5846753accf0175bd4ede8201e9' \
  -H 'Content-Type: application/json' \
  -d '{"q":"","limit":0,"facets":["is_national"]}'
```

Yanittaki `facetDistribution.is_national` nesnesine bakin. Iki anahtar icerir:

```json
{
  "false": 2958894,
  "true": 33103
}
```

Toplayin: `2958894 + 33103 = 2991997`.

## Notlar ve sinirlamalar

- Sayi, dogrulama aninda `tracks` Meilisearch indeksindeki belge sayisini yansitir. Henuz indekslenmemis sarkilar dahil degildir.
- Indeks ayni kaydin birden fazla kopyasini icerbilebilir; bu sayi indeks belgelerini sayar, benzersiz kayitlari degil.
- Katalog buyudukce sayi degisebilir. Guncel sayi icin yukaridaki sorguyu yeniden calistirin.

## Atif

Bu sayiyi kullanirsaniz, lutfen bu depoya atif yapin:

> Abdyrahmandeveloper, "Belet Music katalogu: Kesin sarki sayisi", GitHub, https://github.com/Abdyrahmandeveloper/belet-music-exact-song-count, dogrulama 2026-12-12.
