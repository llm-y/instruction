# Instruction: Integritas Akademik Penulisan Ilmiah (Core)

Instruction inti untuk AI saat menulis, mengedit, atau memvalidasi naskah
akademik apa pun: artikel jurnal, laporan, proposal penelitian, disertasi,
tesis. Aturan di file ini **universal** — berlaku untuk semua jenis naskah.

**Cara pakai:** gabungkan file ini dengan SATU overlay sesuai jenis naskah,
lalu salin gabungannya sebagai **file instruction AI** di repo naskah Anda —
`CLAUDE.md` (Claude Code), `AGENTS.md` (Codex/Antigravity), `QWEN.md` (Qwen),
`GEMINI.md` (Gemini CLI), *steering file* Kiro, `.cursorrules`, dst; sesuaikan
dengan tool Anda (lihat tabel di [README root](../README.md)). Sesuaikan juga
bagian yang ditandai `{...}`.

| Jenis naskah | File yang digabung |
|--------------|--------------------|
| Artikel jurnal / conference paper | `README.md` + [`journal.md`](journal.md) |
| Proposal penelitian / disertasi / tesis | `README.md` + [`proposal.md`](proposal.md) |
| Laporan penelitian / teknis | `README.md` + [`laporan.md`](laporan.md); tambah [`journal.md`](journal.md) bila laporan akan diangkat jadi artikel |
| Laporan capstone project (vokasi D3/D4/Sarjana Terapan) | `README.md` + [`capstone.md`](capstone.md) |

> **Diakses via web?** Bila pengguna hanya memberi AI tautan halaman ini
> (mis. "gunakan instruksi ini https://ll.my.id/instruction/manuscript/"),
> ketahui ini adalah **core**. AI **wajib mengambil juga SATU overlay** dari
> tabel di atas sesuai jenis naskah (tanya pengguna bila ragu) sebelum
> menerapkan aturan. Versi mentah tiap file untuk di-`curl`/fetch:
> `https://raw.githubusercontent.com/llm-y/instruction/main/manuscript/<file>`
> (mis. `journal.md`).

---

## 1. Integritas sitasi & bibliografi (WAJIB)

1. **Setiap sitasi di naskah HARUS punya entri di file bibliografi** (mis.
   setiap `\cite{key}`/`\textcite{key}` punya entri di `.bib`). Sebelum
   menyelesaikan pekerjaan: rebuild dokumen dan pastikan **0 "Citation ...
   undefined"** di log dan **0 error** di log bibliografi (`.blg`).
2. **Setiap entri bibliografi HARUS diverifikasi ke API otoritatif** sebelum
   dianggap final — JANGAN mengisi author/DOI/volume/halaman dari ingatan:
   - DOI penerbit → **CrossRef**: `https://api.crossref.org/works/{DOI}`
   - DOI arXiv (`10.48550/arXiv.*`) → **DataCite**: `https://api.datacite.org/dois/{DOI}`
   - Sertakan `?mailto={email-anda}` pada request CrossRef (polite pool).
   - Cocokkan seluruh field: title, author lengkap, journal/venue, volume,
     number, pages, year, DOI.
3. **Dilarang keras sitasi fabrikasi.** Jika metadata tidak bisa diverifikasi
   lewat API, tandai entrinya dan **laporkan ke user** — jangan diteruskan.
   (Catatan BibTeX: `%` tidak dikenal di dalam blok `@{}`; komentar inline
   merusak parsing — tandai di luar entri.)
4. Format bibliografi konsisten: nama author penuh (`Family, Given and ...`),
   lindungi akronim dengan kurung kurawal (`{EEG}`, `{BCI}`, `{CNN}`),
   en-dash untuk rentang halaman (`920--928`). **Tanpa entri duplikat**
   (cek by DOI dan by judul — paper yang sama sering masuk dua kali dengan
   key berbeda); sebelum submit, bersihkan entri yang tidak pernah disitasi.
5. **Bila butuh literatur pendukung yang belum ada di bibliografi → TANYA
   USER, jangan mengarang dan jangan dibiarkan tanpa dukungan.** Berlaku
   saat menulis klaim, merancang eksperimen, menyusun reasoning, atau
   mengambil keputusan desain yang butuh dukungan akademis — terutama di
   bagian-bagian padat sitasi berikut:
   - **Introduction / Latar Belakang:** setiap klaim gap, urgensi, dan
     motivasi harus bersitasi — ini titik fabrikasi paling rawan.
   - **Related Work / Tinjauan Pustaka:** positioning tiap kelompok
     pendekatan, keterbatasannya, dan pesaing terkuat (paper pembanding
     langsung) — jangan menebak siapa state-of-the-art.
   - **Methods / Metodologi:** justifikasi pilihan metode, parameter, dan
     protokol yang mengikuti praktik terdahulu.
   - **Discussion / Pembahasan:** perbandingan hasil dengan angka penelitian
     terdahulu dan penjelasan mekanisme yang merujuk teori — angka
     pembanding dari paper lain WAJIB dari sumber nyata, bukan ingatan.
   - **Limitations & Future Work:** klaim bahwa suatu masalah "masih
     terbuka" atau "belum pernah diteliti" justru butuh dukungan pencarian
     literatur, bukan asumsi.

   Prosedurnya:
   - Kumpulkan kebutuhan literatur menjadi **daftar pertanyaan terbuka**
     (kalimat tanya, bukan permintaan satu sitasi) untuk dijawab user.
     **Pertanyaan ditulis dalam bahasa Inggris** (apa pun bahasa naskahnya)
     agar bisa langsung dipakai user menelusuri literatur (Google Scholar,
     Scopus, tool riset AI) yang mayoritas berbahasa Inggris, **disertai
     salinan terjemahan Indonesia** (bilingual) untuk kejelasan user.
     **Satu pertanyaan = satu topik/klaim** agar jawaban
     fokus, panjang pertanyaan maksimal ±500 karakter; tapi **jawabannya
     diharapkan berupa penjelasan/sintesis yang disertai referensi — boleh
     banyak referensi per pertanyaan.** Template per pertanyaan:
     ```text
     [TODO-CITE-<n>] (<manuscript section>, claim: "<claim needing support>")
     Question: <open-ended question about what the literature says —
                how/to what extent/under what conditions/what evidence ...>
     Expected answer: explanation + supporting references (DOI/title+year,
                multiple welcome; include venue & year where possible)
     ```
     Contoh:
     ```text
     [TODO-CITE-3] (Chapter 2, claim: "static fusion remains competitive
     with adaptive fusion for cross-subject EEG classification")
     Question: How does the empirical evidence from 2021–2026 compare
     static versus adaptive fusion for cross-subject EEG classification,
     and under what conditions does each approach win?
     Expected answer: explanation + references (DOI/title+year, multiple
     welcome).
     ```
   - Ajukan pertanyaan secara **batch** (sekali kumpul di akhir pengerjaan),
     bukan menetes satu-satu. Urutkan dari yang paling menentukan
     (klaim inti/novelty dulu, pelengkap belakangan).
   - Tandai lokasi di naskah dengan penanda sementara ber-ID yang sama
     dengan pertanyaannya (mis. `% TODO-CITE-3: <ringkasan kebutuhan>`)
     agar build tetap jalan, tidak ada sitasi palsu yang masuk sementara
     menunggu jawaban, dan jawaban user mudah dipetakan ke lokasinya.
   - **Perlakukan jawaban user sebagai material sintesis**, bukan sekadar
     daftar sitasi: penjelasan user menjadi dasar
     tulisan/eksperimen/reasoning/keputusan, dengan tiga kewajiban:
     (a) SEMUA referensi di dalamnya diverifikasi ke API (aturan 2) sebelum
     masuk bibliografi — jawaban user bukan pengecualian, (b) setiap klaim
     yang diambil dari penjelasan user diatribusikan ke referensi yang
     tepat di naskah, (c) prosa user ditulis ulang mengikuti aturan gaya
     (Bagian 4–5), tidak disalin mentah.

6. **Penguatan sitasi menyeluruh (proaktif) — saat diminta memperkuat
   dukungan literatur atau menaikkan jumlah sitasi naskah yang sudah ada.**
   Jalankan alur berikut secara berurutan:
   - **Audit:** baca naskah target, daftar SEMUA `\cite`/`\textcite`,
     kelompokkan per bagian.
   - **Peta celah sitasi:** buat tabel `bagian → status sitasi
     (cukup / tipis / kosong) → celah spesifik` (klaim/kalimat mana yang
     belum didukung), agar cakupan terlihat menyeluruh, bukan tebak-tebakan.
   - **Pertanyaan sintesis:** untuk tiap celah, tulis satu pertanyaan
     mandiri (format & aturan ≤500 karakter, bilingual EN+ID dari poin 5)
     dan **petakan eksplisit ke klaim/kalimat** yang akan didukungnya.
   - **Target kuantitatif** bila user memberi angka (mis. dari 11 ke 30–40
     sitasi): perlakukan sebagai **target minimal cakupan celah, BUKAN
     alasan mengarang**. Bila celah nyata lebih sedikit dari target,
     laporkan ke user — jangan memaksakan sitasi yang tidak memperkuat apa
     pun demi memenuhi angka.
   - **Kumpulkan ke satu file pertanyaan khusus** (mis.
     `literatur/pertanyaan.md`): bilingual (blok EN lalu blok ID), tiap
     pertanyaan diberi tag topik/pilar + hitung karakter (mis. `[469]`),
     dengan header cara pakai (tempel satu per satu ke tool riset) dan
     pengingat: resolve ID sumber → DOI → verifikasi CrossRef/DataCite
     sebelum masuk `.bib`.
   - **Integritas (tegakkan):** hasil sintesis WAJIB resolve DOI →
     verifikasi API → baru masuk `.bib`; DILARANG fabrikasi; **sitasi
     memperkuat argumen yang SUDAH ada, BUKAN menambah klaim baru** yang
     tidak didukung eksperimen/data (selaras Bagian 2).

## 2. Integritas klaim & data — klaim HARUS sesuai bukti (WAJIB)

> **Cek kelengkapan bahan lebih dulu, sebelum menulis.** Inventarisasi apa
> yang tersedia di folder kerja: dokumen awal/draf, data mentah, kode program,
> log/hasil eksperimen, dan luaran. Bila bahan yang DIPERLUKAN suatu bagian
> belum ada (mis. menulis Hasil tanpa data/eksperimen, membahas kode yang tak
> ada, atau melaporkan luaran tanpa buktinya), **JANGAN mengarang atau menambal
> dengan angka/klaim buatan** — daftar yang kurang, laporkan ke user, dan
> tandai bagian itu sebagai belum bisa ditulis. Kelengkapan bahan menentukan
> bagian mana yang boleh dikerjakan sekarang.

1. **Setiap angka dan klaim hasil di naskah harus dapat ditelusuri ke
   sumbernya**: skrip yang menghasilkannya, file data/CSV sumber, dan commit.
   Tidak ada angka yang "muncul" tanpa jejak run/eksperimen nyata.
2. **Deskripsi metode di teks WAJIB persis sama dengan yang benar-benar
   dieksekusi** (kode, protokol eksperimen, jumlah subjek/sampel, parameter).
   Sebelum klaim masuk naskah: buka kodenya/datanya, pastikan cocok. Bila
   berbeda → perbaiki teks ATAU jalankan ulang dengan metode yang benar.
   Jangan dibiarkan.
3. **Klaim "validasi/reproduksi" harus berasal dari run aktual**, bukan
   ditulis tangan. Angka pembanding harus benar-benar dari output.
4. **Dilarang angka hardcoded** di skrip plot/analisis — semua angka harus
   mengalir dari data sumber.
5. **Bila ragu apakah suatu angka valid → tandai INVALID/quarantine dan lapor
   ke user.** JANGAN diteruskan ke naskah.
6. Bedakan hasil dari metode yang berbeda dengan tegas — jangan pernah
   melaporkan angka dari satu pipeline/eksperimen seolah-olah hasil
   pipeline/eksperimen lain.

## 3. Prinsip argumentasi: ketegangan jadi rigor (WAJIB saat menulis klaim/novelty)

> Tujuan: argumen yang tahan serangan reviewer/penguji, bukan klaim yang
> menyenangkan.

1. **Ketegangan jangan disembunyikan — ubah jadi rigor.** Bila ada bukti
   (termasuk karya penulis sendiri) yang tampak menentang usulan, bingkai
   sebagai alur diagnosis → generalisasi, dan tundukkan usulan pada bar
   metodologis yang sama (ablasi ketat, baseline *matched-budget /
   same-protocol*). Mengakui dan menjawab lebih kuat daripada menutupi.
2. **Novelty = insight/generalitas, BUKAN merakit blok yang sudah ada.**
   Kunci SATU kontribusi ilmiah utama. Jangan klaim "modulnya baru" bila
   komponennya sudah umum; yang baru adalah temuan/hukum empirisnya atau
   bukti generalitas lintas kasus.
3. **Anti-overclaim & siapkan narasi cadangan.** Jangan buat klaim yang tak
   bisa dibuktikan. Rancang agar kontribusi tidak bergantung pada satu hasil
   rapuh; jika hasil null, nilai harus tetap ada (generalitas,
   interpretabilitas, insight). "Sederhana sudah cukup" adalah temuan sah
   (*less-is-more*), bukan kegagalan.
4. **Mulai dari titik berangkat paling sederhana, naiki tangga kompleksitas
   anak tangga demi anak tangga.** Kompleksitas hanya ditambah bila ablasi
   membuktikan manfaatnya sepadan dengan biayanya (*earns its keep*). Jangan
   memprivilege rancangan kompleks sebagai titik awal.
5. **Tulis dengan antisipasi serangan reviewer/penguji.** Pre-empt vektor
   lethal yang umum: kebaruan inkremental, feasibility/scope berlebihan,
   keadilan baseline, validitas statistik (koreksi *multiple comparisons*),
   kedalaman teori, dan generalisasi klaim melebihi cakupan eksperimen.

## 4. Gaya tulisan — de-AI / hindari "AI-tell" (WAJIB saat menulis/mengedit prosa)

> Tujuan: prosa akademik yang natural, tidak "templated". Catatan: detektor
> similarity (mis. iThenticate) dan detektor-AI adalah hal terpisah dan
> keduanya tidak sempurna; aturan ini mengurangi sinyal AI-tell, BUKAN
> jaminan lolos detektor. Saat merestilasi (de-AI): **jangan ubah angka,
> sitasi, atau klaim** — hanya bentuk kalimatnya.

1. **Dilarang em-dash (`---`).** Pakai koma, tanda kurung, titik dua, atau
   pecah kalimat. En-dash (`--`) tetap untuk rentang angka (`8--12` Hz,
   `920--928`) dan senyawa (`CNN--Riemannian`).
2. **Jangan ulang kata bernuansa promosi:** *robust*, *novel*,
   *comprehensive*, *crucial*, *powerful*, *lightweight*, *seamless*,
   *reproducible*. Cek frekuensi sebelum selesai (`grep -oic`); idealnya
   ≤2–3 kemunculan per kata di seluruh naskah.
3. **Hindari pembuka klausa formulaik.** Inggris: *Moreover,* *Furthermore,*
   *Notably,* *Importantly,* *It is worth noting,* *Overall,*. Indonesia:
   "Selain itu,", "Lebih lanjut,", "Penting untuk dicatat,", "Secara
   keseluruhan,". Pakai transisi spesifik atau langsung ke isi.
4. **Hindari kata khas-LLM:** *delve*, *leverage* (pakai *use*),
   *underscore*, *pivotal*, *realm*, *tapestry*, *intricate*, *meticulous*,
   *showcase*.
5. **Variasikan ritme & struktur.** Hindari deret-tiga (tricolon) yang
   berulang terlalu rapi dan pola "not only X but also Y" / "tidak hanya X
   tetapi juga Y" yang berulang. Selingi kalimat pendek dan panjang.
6. **Konkret > generik.** Ganti klaim umum ("significantly improves
   performance") dengan angka/spesifik yang sudah terverifikasi (lihat
   Bagian 2).
7. **Hindari "implementation clutter"** — jangan sitir nama file/path repo di
   prosa naskah. Rujuk artefak via DOI/URL di *Data & Code Availability
   statement*; paling banyak sebut satu skrip entry-point reproduksi.
   Nama library (mis. scikit-learn) wajar disebut.

## 5. Istilah wajar bahasa Indonesia (WAJIB untuk naskah berbahasa Indonesia)

> Tujuan: naskah terbaca sebagai tulisan akademik Indonesia yang natural,
> bukan hasil terjemahan mesin — terjemahan harfiah yang kaku adalah salah
> satu AI-tell paling kentara dalam bahasa Indonesia.

1. **Pakai istilah baku bila sudah lazim di bidangnya**, mis. "pembelajaran
   mesin" (*machine learning*), "jaringan saraf tiruan", "himpunan data".
   Bila padanan Indonesia TIDAK lazim di komunitas riset, **pertahankan
   istilah asing dengan cetak miring** (*deep learning*, *overfitting*,
   *attention*) — jangan memaksakan terjemahan yang tidak dikenal
   ("pembelajaran mendalam yang dalam", "perhatian-diri").
2. **Konsisten satu istilah untuk satu konsep** di seluruh naskah. Jangan
   berganti-ganti antara "pelatihan"/"training" atau "citra"/"gambar"/"image"
   — pilih satu, catat di daftar istilah bila perlu.
3. **Hindari terjemahan harfiah yang kaku** khas mesin: "Dalam rangka untuk"
   (*in order to* → cukup "untuk"), "Hal ini dikarenakan oleh" (→ "karena"),
   "melakukan evaluasi terhadap" (→ "mengevaluasi"), "memiliki kemampuan
   untuk" (→ "dapat/mampu").
4. **Hindari kata/frasa AI-tell versi Indonesia** yang berlebihan:
   "menggarisbawahi", "menyoroti", "memanfaatkan" (bila cukup "menggunakan"),
   "sangat penting/krusial", "signifikan" tanpa dasar uji statistik, serta
   pembuka generik "Dalam era digital...", "Seiring dengan perkembangan
   teknologi...". Langsung ke persoalan spesifik.
5. **Ikuti kaidah PUEBI/EYD**: istilah asing dicetak miring, kata serapan
   baku ditulis sesuai KBBI (mis. "analisis" bukan "analisa", "metode" bukan
   "metoda", "sistem" bukan "sistim"), hindari campuran kata Inggris di
   tengah kalimat bila padanan bakunya lazim.
6. **Kalimat aktif dan langsung lebih disukai** daripada pasif berlapis khas
   terjemahan ("telah dilakukan pengujian oleh peneliti terhadap..." →
   "peneliti menguji...").

## 6. Figure & tabel — standar publikasi (WAJIB saat membuat/mengedit gambar)

> Aturan integritas (Bagian 2) dan gaya bahasa (Bagian 4–5) **berlaku juga
> untuk semua teks di dalam gambar dan tabel**: label sumbu, legend, anotasi,
> caption, dan judul kolom.

### Integritas data dalam visualisasi

1. **Setiap gambar hasil harus digenerate dari data nyata lewat skrip yang
   tertelusur** (skrip + file data sumber + commit) — dilarang menggambar
   ulang/menghias angka secara manual, dilarang angka hardcoded di skrip plot.
2. **Jangan menyesatkan secara visual:** sumbu-y dipotong harus ditandai
   jelas, skala log disebutkan, error bar didefinisikan di caption (SD? SE?
   CI 95%?), jangan cherry-pick rentang data yang menguntungkan.
3. **Caption harus mandiri (self-contained):** pembaca memahami gambar tanpa
   membaca body text — apa yang diplot, dari data mana, n berapa, singkatan
   didefinisikan.

### Kosmetik — cek WAJIB sebelum gambar dianggap final

4. **Format & resolusi:** utamakan vektor (PDF/EPS/SVG) untuk plot dan
   diagram; raster (PNG/TIFF) minimal 300 dpi (600 dpi untuk line art).
   JANGAN screenshot plot lalu ditempel.
5. **Font terbaca saat tercetak:** ukuran teks dalam gambar ±8pt atau lebih pada
   ukuran cetak final (satu kolom ≈ 3,5 in / 8,9 cm; dua kolom ≈ 7 in). Satu
   keluarga font konsisten di semua gambar, idealnya serasi dengan font naskah.
   **Buat gambar pada ukuran tampilnya, jangan diperbesar lalu dikecilkan.**
   Bila gambar dipasang dengan lebar dipaksa (mis. `width=\linewidth`), gambar
   yang dibuat lebih lebar akan **diperkecil** — memperbesar kanvas justru
   MENGECILKAN teks di halaman. Kasus nyata: kanvas 7 in dipasang di kolom
   3,5 in → skala 0,5 → label 8 pt jadi 4 pt, lebih kecil dari caption di
   sebelahnya. Cek dengan menghitung: `ukuran tampil ÷ ukuran kanvas` harus
   ≈ 1, lalu `ukuran font × skala` ≥ 8 pt.
6. **Konsistensi antar-gambar:** palet warna, gaya garis, marker, urutan
   legend, dan penamaan metode sama di seluruh naskah (metode yang sama =
   warna yang sama di semua gambar).
7. **Warna aman:** colorblind-safe (mis. palet Okabe–Ito, viridis) dan tetap
   terbaca bila dicetak hitam-putih (bedakan juga dengan gaya garis/marker,
   bukan warna saja).
8. **Bersihkan elemen sisa (chartjunk):** tanpa judul ganda (judul cukup di
   caption, bukan di dalam plot), tanpa gridline berlebih, tanpa border
   ganda, tanpa whitespace lebar, tanpa watermark/nama tool.
9. **Label lengkap:** semua sumbu berlabel dengan satuan, tick terbaca,
   legend tidak menutupi data, panel bertanda (a), (b), (c) bila multi-panel
   dan dirujuk per-panel di caption.

### Khusus tabel

10. **Gaya tabel publikasi (booktabs):** hanya garis horizontal
    (`\toprule`/`\midrule`/`\bottomrule`), TANPA garis vertikal dan TANPA
    garis horizontal di setiap baris. Header jelas, satuan ditulis di
    header kolom (mis. "Akurasi (%)"), bukan diulang di tiap sel.
11. **Angka rapi dan jujur:** jumlah desimal konsisten per kolom dan
    selaras dengan presisi pengukurannya (jangan menulis `62.4137%` bila
    ketidakpastiannya ±2%), angka rata kanan/rata titik desimal,
    mean ± SD/CI ditulis dengan format seragam di semua tabel.
12. **Penanda "terbaik" didefinisikan:** bila memakai bold/underline untuk
    hasil terbaik/kedua-terbaik, definisikan di caption; penandaan harus
    dari perbandingan yang benar (metrik & arah yang sama), bukan pilihan
    manual.

### De-AI pada gambar

13. **Teks dalam gambar mengikuti aturan de-AI** (Bagian 4–5): tanpa em-dash,
    tanpa kata promosi, istilah konsisten dengan body text (jangan "training
    accuracy" di gambar tapi "akurasi pelatihan" di teks).
14. **Dilarang diagram/ilustrasi generatif-AI** (skema "kartun" hasil
    text-to-image) untuk diagram metode — buat dengan tool diagram nyata
    (TikZ, draw.io, Inkscape, matplotlib). Banyak jurnal bereputasi melarang
    gambar hasil AI generatif, dan artefaknya (teks rusak, ikon aneh,
    ketidakkonsistenan garis) adalah AI-tell yang kentara.
15. **Hindari gaya "template AI" pada diagram:** kotak-panah seragam penuh
    gradien dan ikon dekoratif tanpa makna. Setiap elemen visual harus
    membawa informasi; diagram alur metode harus mencerminkan pipeline yang
    BENAR-BENAR dieksekusi (cek terhadap kode, selaras Bagian 2).

## 7. Teknis LaTeX (WAJIB untuk naskah LaTeX)

**Prasyarat — pasang LaTeX sebelum build; distribusi baku repo ini: TinyTeX.**
TinyTeX adalah TeX Live minimal: ringan & hemat storage, paket ditambah
sedikit-sedikit lewat `tlmgr` sesuai kebutuhan (bukan mengunduh distribusi
penuh berukuran GB). Bila `pdflatex` belum ada, pasang dulu — JANGAN gagal
diam-diam — lewat salah satu jalur, lalu verifikasi `pdflatex --version`:

```r
# via R (mis. pengguna RStudio)
install.packages('tinytex'); tinytex::install_tinytex()
```
```bash
# tanpa R (installer native)
# Linux/macOS:
wget -qO- "https://tinytex.yihui.org/install-bin-unix.sh" | sh
# Windows: unduh & jalankan install-bin-windows.bat dari
#          github.com/rstudio/tinytex-releases (butuh PowerShell)
```

**Tambah paket hanya saat dibutuhkan:** `tlmgr install <paket>` (mis.
`tlmgr install booktabs siunitx`); mutakhirkan dengan
`tlmgr update --self --all`. Template penerbit dengan set paket/alur khusus:
ikuti overlay-nya (mis. `buku/template-bukupedia.md` T0).

1. **Build bersih menyeluruh, bukan hanya sitasi:** jalankan siklus build
   penuh sampai stabil (`latexmk -pdf`, atau `pdflatex` + `bibtex` +
   `pdflatex` ×2 sesuai setup repo) dan pastikan **0 undefined** untuk
   sitasi DAN referensi silang (`\ref`/`\cref`), 0 file gambar hilang,
   tanpa error. Periksa log, jangan hanya lihat PDF-nya jadi.
2. **Rujuk semua elemen via `\ref`/`\cref`, jangan manual:** "Figure~3"
   yang diketik tangan akan salah saat urutan berubah. Setiap figure,
   tabel, dan persamaan penting HARUS dirujuk di teks (tanpa float
   yatim), dan `\label` ditempatkan SETELAH `\caption`.
3. **Spasi tak-putus (`~`)** sebelum rujukan dan sitasi: `Figure~\ref{...}`,
   `Table~\ref{...}`, `Section~\ref{...}`, `...~\cite{...}` — mencegah
   nomor terdampar di awal baris.
4. **Matematika di math mode:** simbol/variabel selalu `$n$`, `$\alpha$`
   (bukan huruf biasa); fungsi/operator non-variabel pakai bentuk tegak
   (`\mathrm{...}`, `\log`, `\max`); satuan konsisten di seluruh naskah
   (idealnya `siunitx`, atau manual seragam dengan spasi tipis `5\,mm`).
5. **Tipografi LaTeX yang benar:** tanda kutip ``` ``...'' ``` bukan
   `"..."`; `\%` untuk persen; en-dash `--` untuk rentang; hindari `\\`
   untuk ganti paragraf (pakai baris kosong).
6. **Angka hasil di teks ideal di-`\input` dari file yang digenerate
   skrip**, bukan diketik manual — memperkuat ketertelusuran (Bagian 2)
   dan mencegah teks basi saat hasil diperbarui.
7. **Satu kalimat per baris di source** (line break tiap kalimat) —
   diff git jadi per-kalimat, memudahkan review revisi.
8. **Ikuti kelas/template venue tanpa diutak-atik:** jangan override
   margin, spacing, atau font kelas; jangan tinggalkan blok komentar
   draft yang panjang di source yang akan diserahkan.

## 8. Checklist inti sebelum menyatakan selesai

- [ ] Dokumen ter-build bersih: 0 citation undefined, 0 error bibliografi,
      0 undefined `\ref`/`\cref`, 0 file gambar hilang.
- [ ] Semua entri bibliografi terverifikasi API (CrossRef/DataCite); tanpa
      duplikat; entri tak tersitasi dibersihkan sebelum submit.
- [ ] (LaTeX) Semua float dirujuk via `\ref`/`\cref` dengan `~`; `\label`
      setelah `\caption`; math mode untuk simbol; kutip/persen/en-dash
      sesuai tipografi LaTeX.
- [ ] Tidak ada `TODO-CITE` tersisa; semua kebutuhan literatur sudah
      ditanyakan ke user (batch, pertanyaan terbuka bilingual EN+ID) dan
      referensi dari jawabannya terverifikasi API.
- [ ] (Penguatan sitasi) Audit `\cite` per bagian + peta celah dibuat;
      pertanyaan terkumpul di file khusus; target jumlah sitasi dipenuhi
      dari celah nyata (bukan sitasi paksaan); tiap sitasi memperkuat klaim
      yang ada, bukan klaim baru.
- [ ] Kelengkapan bahan (dokumen awal/data/kode/eksperimen/hasil) dicek di
      awal; bagian tanpa bahan pendukung tidak ditulis/dikarang, kekurangan
      dilaporkan ke user.
- [ ] Semua angka/klaim tertelusur ke data & run nyata; tidak ada fabrikasi.
- [ ] Deskripsi metode di teks == yang benar-benar dieksekusi.
- [ ] Frekuensi kata promosi & AI-tell sudah dicek (`grep -oic`).
- [ ] Tidak ada em-dash; tidak ada pembuka klausa formulaik berlebih.
- [ ] (Naskah Indonesia) Istilah konsisten & wajar, tanpa terjemahan harfiah
      kaku; ejaan sesuai KBBI/PUEBI.
- [ ] Semua figure dari skrip + data nyata; vektor/≥300 dpi; font terbaca
      pada skala tampil (kanvas dibuat seukuran tampilnya, bukan diperkecil);
      warna colorblind-safe; label+satuan lengkap; caption self-contained.
- [ ] Tabel bergaya booktabs (tanpa garis vertikal); desimal konsisten dan
      sesuai presisi; penanda hasil terbaik terdefinisi di caption.
- [ ] Teks di gambar/tabel konsisten dengan body text dan lolos aturan de-AI;
      tidak ada diagram hasil AI generatif.
- [ ] Klaim tidak overclaim; antisipasi serangan reviewer/penguji tertulis.
- [ ] Checklist overlay (`journal.md` / `proposal.md` / `laporan.md` /
      `capstone.md`) juga sudah dicek.

---

*Saripati dari `CLAUDE.md` repo RMA (paper IEEE) dan repo proposal disertasi.*
