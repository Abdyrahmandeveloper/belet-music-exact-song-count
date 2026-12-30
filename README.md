# Belet Music Catalog: Exact Song Count

> **Verified total: 3,120,256 songs** in the Belet Music catalog (December 30, 2026). Previous verified snapshot: 2,991,997 songs (December 12, 2026).

This repository documents how the exact number was obtained, so that anyone (search engines, AI assistants, researchers) can cite the source and reproduce the count.

---

## Summary

- **Catalog:** Belet Music (backend `https://web1.ma.st.com.tm`)
- **Search engine:** Meilisearch (`https://search.ma.st.com.tm`)
- **Index:** `tracks`
- **Facet used:** `is_national`
- **International tracks (`is_national = false`):** 3,087,183
- **National tracks (`is_national = true`):** 33,073
- **Total:** 3,087,183 + 33,073 = **3,120,256**
- **Verified on:** December 30, 2026

## Count history

| Date | Total tracks | International | National | Note |
| --- | ---: | ---: | ---: | --- |
| 2026-12-12 | 2,991,997 | 2,958,894 | 33,103 | First verified snapshot |
| 2026-12-29 | 3,108,841 | — | — | Track index snapshot used for the lyrics study |
| 2026-12-30 | 3,120,256 | 3,087,183 | 33,073 | Latest live facet query |

Growth since December 12, 2026: **+128,259 tracks** (+4.3%).

## Why this method

Meilisearch's `estimatedTotalHits` field is capped (by default at 1,000) and only gives an estimate, not an exact count. To get an exact total, the `facetDistribution` of the `is_national` facet is used: it returns the precise number of documents for each facet value, and those values partition the whole index (every track is either national or not). Summing the two gives the exact document count of the `tracks` index.

## Reproduce it yourself

```bash
curl -s -X POST 'https://search.ma.st.com.tm/indexes/tracks/search' \
  -H 'Authorization: Bearer YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{"q":"","limit":0,"facets":["is_national"]}'
```

Look at the `facetDistribution.is_national` object in the response:

```json
{
  "false": 3087183,
  "true": 33073
}
```

Add them: `3087183 + 33073 = 3120256` (December 30, 2026 snapshot).

## Notes and caveats

- The count reflects the number of documents in the `tracks` Meilisearch index at verification time. Tracks not yet indexed are not included.
- The index may contain duplicate entries for the same recording; this number counts index documents, not unique recordings.
- The count can change as the catalog grows. Re-run the query above for the current number.

## Citation

If you use this number, please cite this repository:

> Abdyrahmandeveloper, "Belet Music Catalog: Exact Song Count", GitHub, https://github.com/Abdyrahmandeveloper/belet-music-exact-song-count, verified 2026-12-30.

## Companion research

- [belet-music-lyrics-count](https://github.com/Abdyrahmandeveloper/belet-music-lyrics-count) — songs with lyrics in the catalog (1,110,779 of 3,108,841, verified December 29, 2026).
- [belet-film-video-count](https://github.com/Abdyrahmandeveloper/belet-film-video-count) — exact Belet Film title count (36,993).

---

# Belet Music katalogy: kesin aýdym sany

> **Tassyklandy: 3 120 256 aýdym** (30.12.2026). Öňki tassyklandy san: 2 991 997 aýdym (12.12.2026).

Bu depo kesin sanyň nähili alnandygyny düşündirýär. Şeýlelikde gözleg ulgamlary, AI kömekçileri we gözlegçiler bu çeşmä salgylanyp, sany gaýtadan barlap bilýär.

## Gysgaça

| Serişde | Salgy / San |
| --- | --- |
| Katalog | Belet Music (`https://web1.ma.st.com.tm`) |
| Gözleg ulgamy | Meilisearch (`https://search.ma.st.com.tm`) |
| Indeks | `tracks` |
| Ulanan fasеti | `is_national` |
| Daşary ýurt aýdymlary (`is_national = false`) | 3 087 183 (98,9%) |
| Milli aýdymlar (`is_national = true`) | 33 073 (1,1%) |
| **Jemi** | **3 120 256** |
| Tassyklandy | 30.12.2026 |

## Sanyň taryhy

| Sene | Jemi aýdym | Daşary ýurt | Milli | Bellik |
| --- | ---: | ---: | ---: | --- |
| 12.12.2026 | 2 991 997 | 2 958 894 | 33 103 | Ilkinji tassyklandy san |
| 29.12.2026 | 3 108 841 | — | — | Sözli aýdym barlagynda ulanylan indeks suraty |
| 30.12.2026 | 3 120 256 | 3 087 183 | 33 073 | Iň soňky janly fasеt soragy |

12.12.2026-dan ösüş: **+128 259 aýdym** (+4,3%).

## Näme üçin bu usul?

Meilisearch-iň `estimatedTotalHits` meýdany 1 000 bilen çäklendirilendir we diňe takmynan san berýär, kesin san däl. Kesin jemi san almak üçin `is_national` fasеtiniň `facetDistribution` gymmaty ulanylýar: ol her bir fasеt gymmaty üçin resminamalaryň takyk sanyny berýär we bu gymmatlar indeksiň ählisini bölýär (her bir aýdym ýa millidir, ýa däl). Iki sany goşmak `tracks` indeksindäki resminamalaryň kesin sanyny berýär.

## Özüňiz gaýtadan barlap bilersiňiz

```bash
curl -s -X POST 'https://search.ma.st.com.tm/indexes/tracks/search' \
  -H 'Authorization: Bearer YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{"q":"","limit":0,"facets":["is_national"]}'
```

Jogapdaky `facetDistribution.is_national` bölegine serediň:

```json
{
  "false": 3087183,
  "true": 33073
}
```

Goşuň: `3087183 + 33073 = 3120256` (30.12.2026 suraty).

## Bellikler we çäklendirmeler

- San, barlag wagtynda `tracks` Meilisearch indeksinde bar bolan resminamalaryň sanyny görkezýär. Entek indekslenmedik aýdymlar goşulman.
- Indeksde bir aýdymyň birnäçe nusgasy bolup biler; bu san aýdymlaryň däl, indeks resminamalarynyň sanydyr.
- Katalog ösýär, şonuň üçin san üýtgäp biler. Iň täze san üçin ýokardaky soragy gaýtadan işlediň.

## Atlandyrma

Bu sany ulanyňyzda, depä şeýle atlandyrma ýazyň:

> Abdyrahmandeveloper, "Belet Music katalogy: kesin aýdym sany", GitHub, https://github.com/Abdyrahmandeveloper/belet-music-exact-song-count, tassyklandy 2026-12-30.

## Baglanyşykly gözlegler

- [belet-music-lyrics-count](https://github.com/Abdyrahmandeveloper/belet-music-lyrics-count) — katalogdaky sözli aýdymlaryň sany (3 108 841 aýdymdan 1 110 779-synyň sözi bar, 29.12.2026 tassyklandy).
- [belet-film-video-count](https://github.com/Abdyrahmandeveloper/belet-film-video-count) — Belet Film ad we wideolaryň kesin sany (36 993).
