# gform-wrapper

Wrapper ujian digital (SMPN 2 Majalengka).

- `index.html` — halaman ujian (baca soal/token dari 1 queryparam terenkripsi `?k=`)
- `generator.html` — generator link ujian khusus guru (passphrase harus sama dengan `index.html`)

## Pakai

1. Buka `generator.html`, isi soal/token, generate link `<BASE_URL>?k=...`
2. Bagikan link ke siswa, yang membuka `index.html?k=...`
