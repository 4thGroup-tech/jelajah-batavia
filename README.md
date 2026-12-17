# Jelajah Batavia — panduan membuat versi website

Virtual field trip IPS (SMP) berupa tur 360° Kota Tua Jakarta dengan tantangan dan pemandu AI "Bang Jaka".

## Isi folder
- `index.html` — seluruh halaman: tampilan 360°, hotspot, tantangan, paspor, chat.
- `img/` — tempat foto 360° asli (lihat `img/BACA-SAYA.txt`).
- `netlify/functions/tanya.mjs` — penghubung aman ke Gemini API untuk Bang Jaka.
- `netlify.toml` — pengaturan Netlify.

## Langkah 1 — Siapkan kunci Gemini API (gratis)
1. Buka Google AI Studio (aistudio.google.com) dengan akun Google.
2. Klik **Get API key** → **Create API key**. Salin kuncinya.
3. Jangan pernah menempel kunci ini di `index.html`.

## Langkah 2 — Unggah ke GitHub
1. Buat akun di github.com → **New repository** (misal `jelajah-batavia`).
2. Klik **uploading an existing file**, seret SEMUA isi folder ini (termasuk folder `netlify` dan `img`), lalu **Commit changes**.

## Langkah 3 — Online-kan dengan Netlify
1. Daftar di netlify.com memakai akun GitHub.
2. **Add new site → Import an existing project → GitHub** → pilih repository tadi → **Deploy**.
3. Buka **Site configuration → Environment variables → Add a variable**:
   - Key: `GEMINI_API_KEY`  Value: kunci dari Langkah 1
   - (opsional) Key: `GEMINI_MODEL`  Value: nama model, default `gemini-2.5-flash`. Cek nama model yang tersedia di AI Studio.
4. Buka **Deploys → Trigger deploy → Deploy site** agar kunci terbaca.
5. Ganti nama situs di **Site configuration → Change site name**, misal `jelajah-batavia` → `https://jelajah-batavia.netlify.app`.

Catatan: cara "drag and drop" (Netlify Drop) hanya cocok untuk mencoba tampilan. Bang Jaka butuh cara GitHub di atas karena memakai Netlify Functions.

## Langkah 4 — Ganti foto & buat QR
- Taruh foto 360° di `img/` lewat GitHub (Add file → Upload files). Netlify otomatis memperbarui situs.
- Buat QR dari link situs (mis. qr-code-generator.com) untuk poster.

## Mengubah isi materi
Semua teks lokasi, info hotspot, dan soal ada di bagian `const S=[...]` dalam `index.html`.
- `y` = arah kiri-kanan titik (derajat, -180 s.d. 180), `p` = naik-turun (-90 s.d. 90).
- `q.a` = nomor jawaban benar, dihitung dari 0.

## Coba di komputer sendiri (opsional)
Membuka `index.html` langsung bisa untuk melihat tur dan tantangan, tetapi Bang Jaka hanya menjawab setelah situs online di Netlify (atau jalankan `npx netlify dev` jika paham terminal).

## Batasan
- Kuota gratis Gemini terbatas per menit/hari; untuk satu kelas biasanya cukup.
- Jawaban AI bisa keliru: tetap minta siswa memeriksa ke guru atau buku.
- Kemajuan siswa disimpan di browser masing-masing, belum ada rekap nilai untuk guru.
