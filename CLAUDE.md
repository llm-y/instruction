# CLAUDE.md — Aturan kerja repo instruction

## Tujuan repo
Kumpulan file *instruction* untuk task tertentu. Satu folder = satu task.
Isi folder siap disalin/digabung menjadi `CLAUDE.md` (atau file instruction
AI lain) di project pengguna. Konsepnya dijelaskan di `README.md` root.

Repo ini juga dipublikasikan sebagai situs via **GitHub Pages** di
**https://ll.my.id/instruction/**. Di sana `README.md` tiap folder menjadi
halaman indeks direktori itu (dibuka seperti `index.html`), jadi jaga agar
`README.md` bisa berdiri sebagai halaman depan yang wajar.

## Struktur & konvensi
1. **Satu folder per task.** `README.md` di dalam folder = instruction inti
   (core) yang universal untuk task itu. Variasi per sub-jenis ditulis
   sebagai **overlay** terpisah di folder yang sama (mis.
   `manuscript/journal.md`, `manuscript/proposal.md`) — cara pakai:
   core + SATU overlay.
2. **Jangan duplikasi aturan antara core dan overlay.** Aturan universal
   naik ke core; overlay hanya berisi yang spesifik sub-jenis, dan merujuk
   core dengan nomor bagiannya (mis. "core Bagian 3"). Bila mengubah nomor
   bagian di core, perbarui semua rujukan di overlay.
2b. **Komposisi lintas-folder (bila dua task ortogonal).** Bila satu naskah
   memerlukan dua folder pada sumbu berbeda (mis. `buku/` = produksi/format
   buku, `manuscript/` = integritas isi ilmiah), folder yang lebih spesifik
   **merujuk** folder lain via path relatif (`../manuscript/README.md
   Bagian N`) alih-alih menyalin aturannya. Ini komposisi sah, bukan
   pengecualian — tetap berlaku aturan "jangan duplikasi". Batasi hanya untuk
   task yang benar-benar ortogonal (satu tak menggantikan yang lain).
3. **Instruction harus generik & portabel:** dilarang path absolut mesin
   lokal, kredensial, email, atau nama project pribadi. Nilai yang harus
   diisi pengguna ditulis sebagai placeholder `{...}` (mis. `{email-anda}`).
4. **Gaya penulisan:** bahasa Indonesia; aturan bernomor; penanda **WAJIB**
   pada judul bagian yang mengikat; tebalkan kalimat inti tiap aturan;
   setiap file instruction diakhiri checklist yang bisa dicek AI sebelum
   menyatakan selesai.
5. **Sumber saripati dicatat** di footer file (dari CLAUDE.md repo mana
   aturan didistilasi), tanpa menyalin detail spesifik project sumber.
6. **Link antar-file pakai path relatif ke `.md`, bukan `.html` atau URL
   absolut** (kecuali rujukan ke repo lain, mis. skill di `ll.my.id/skill`). Repo dibaca di dua tempat — GitHub (tampilan repo) DAN GitHub
   Pages (`ll.my.id/instruction`). GitHub Pages (Jekyll: `jekyll-relative-links`
   + `jekyll-readme-index`) otomatis me-rewrite link relatif `.md`: mis.
   `manuscript/README.md` → `/instruction/manuscript/`, `journal.md` →
   `journal.html`, `../README.md` → `/instruction/`. Satu bentuk link `.md`
   yang sama sudah benar di KEDUA konteks (terverifikasi di situs Pages) —
   jangan hardcode `.html` atau URL absolut, dan pastikan file target
   memang ada agar rewrite tidak gagal.
7. **Pengguna diasumsikan awam & akses via web, bukan Git.** Banyak pengguna
   hanya menempel tautan Pages ke prompt AI-nya (mis. "gunakan instruksi ini
   https://ll.my.id/instruction/manuscript/"). Karena itu: (a) `README.md`
   root punya bagian **"Cara Memakai"** (tempel tautan ke AI / `curl` raw /
   unduh ZIP), dan (b) tiap **core** punya blok kutipan **"Diakses via web?"**
   yang menyuruh AI mengambil overlay yang sesuai. Selain itu, kasus tersering:
   pengguna hanya memberi tautan **root** dan menaruh dokumen di folder —
   maka `README.md` root punya bagian **"Untuk AI — pilih otomatis"** berisi
   tabel rute (ciri dokumen → core+overlay) agar AI memilih sendiri, atau
   bertanya bila ambigu. Tabel rute ini WAJIB diperbarui tiap ada folder/
   overlay baru. Base URL mentah:
   `https://raw.githubusercontent.com/llm-y/instruction/main/{folder}/{file}`.
   Bila repo/branch/domain berubah, perbarui SEMUA rujukan ini.

## Saat menambah/mengubah instruction
- Folder baru → tambahkan barisnya di tabel "Daftar Instruction" di
  `README.md` root.
- Perubahan aturan → cek konsistensi silang: core ↔ overlay ↔ checklist
  (aturan baru idealnya muncul juga sebagai butir checklist).
- Instruction ini di-inject ke setiap sesi AI pengguna → jaga ringkas:
  **target tiap core < 8.000 byte** (`wc -c`; llmy memotong instruksi proyek
  di 8.000 byte, model kecil punya context terbatas; Desember 2026: `agentic/`
  11,9 KB dan `buku/` 10,8 KB masih di atas target). Rincian prosedur
  (cara pasang alat, format, langkah panjang) dipindah ke skill
  `llm-y/skill` (`https://ll.my.id/skill/`) dan dirujuk namanya; aturan
  yang mengikat tetap di instruction. Jangan menyalin isi skill ke sini.
- `llms.txt` (daftar untuk agent) diperbarui tiap ada folder/overlay baru.
- **Setiap file di repo ini juga tersedia sebagai skill** (`manuscript-*`, `book-*`, `agentic-*` di `llm-y/skill`), dibangkitkan oleh
  `skill/scripts/dari-instruction.py`. Sesudah push perubahan di sini: `cd ../skill && python3 scripts/dari-instruction.py &&
  python3 scripts/bangun.py`, commit, push. Folder/overlay baru: tambahkan petanya (nama skill + description Inggris) di skrip itu.

## Workflow (WAJIB tiap selesai perubahan)
`git add -A` -> `commit` (pesan deskriptif) -> `git push origin main`. Remote memakai SSH (`git@github-awangga:llm-y/instruction.git`):
tidak ada token di URL, konfigurasi remote, atau keluaran. Jangan menyalin token ke perintah, dan jangan mencetak isi `.env`.
Sesudah push, cek halaman yang berubah di `https://ll.my.id/instruction/` (Pages butuh 1-2 menit).
