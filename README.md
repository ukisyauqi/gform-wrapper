# gform-wrapper

Wrapper ujian digital (SMPN 2 Majalengka).

- `index.html` — generator link ujian khusus guru (dibuka di `/`)
- `ujian.html` — halaman ujian siswa (dibuka di `/ujian?k=...`, baca soal/token dari 1 queryparam terenkripsi)

Passphrase di kedua file harus sama (`SMPN2-RAHASIA-2026`).

## Pakai

1. Buka `https://ujian-smpn2.vercel.app/`, isi soal/token, generate link `https://ujian-smpn2.vercel.app/ujian?k=...`
2. Bagikan link ke siswa.
