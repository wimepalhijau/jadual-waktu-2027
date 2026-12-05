# Jadual Waktu 2027 — SK Putrajaya Presint 17(1)

Arahan projek untuk Claude Code. Baca keseluruhan fail ini sebelum mula.

## Cara bekerja dengan pengguna

- Pengguna ialah guru (akaun GitHub `wimepalhijau`). **Sentiasa balas dalam Bahasa Melayu**, ringkas dan tanpa istilah teknikal yang tidak perlu.
- **Jangan terjemah atau tukar ke Bahasa Inggeris.** Elakkan perkataan Inggeris dalam jawapan; guna istilah Melayu. Nama butang/menu GitHub yang memang dalam Inggeris boleh disebut, tetapi terangkan dalam Bahasa Melayu.
- Bila pengguna taip **"kemaskini"**: salin data claude.ai ke `data/`, jalankan `python3 tools/semak.py`, kemudian commit dan push ke `main`. **GitHub Pages DITUTUP (2026-11-20, permintaan pengguna: tak mahu orang lain tahu isi jadual)** — JANGAN jalankan `tools/build_pages.py` dan jangan tulis semula `docs/index.html` (kini halaman 'ditutup'). Pengguna diminta jadikan repo peribadi. Lapor ringkas apa yang berubah.
- Jangan hantar/salin fail HTML ke desktop pengguna — dia kerja terus dalam talian.
- Jangan teka nama guru untuk sesuatu kelas/subjek. Ambil daripada data (`borang`, `plan.teachers`) atau tanya.
- Bila menukar jadual guru lain (alih pelajaran), minta izin dulu.

## Apa yang ada dalam repo

```
src/jadual-waktu-aktif/index.html   Aplikasi utama (versi claude.ai, ~470 KB, satu fail HTML+JS)
src/borang-opsyen/index.html        Borang Mengajar Ikut Opsyen 2027
src/guru-kelas/index.html           Borang Guru Kelas 2027
src/staffing-guru/index.html        Staffing Guru 2027
data/<app>/<koleksi>/<id>.json      Salinan pangkalan data kongsi setiap aplikasi (dieksport 2026-11-13)
docs/index.html                     Versi GitHub Pages (DIJANA — jangan sunting terus)
tools/build_pages.py                Jana docs/index.html daripada src + data
tools/semak.py                      Semak data terhadap peraturan sekolah
```

Versi asal (sumber kebenaran untuk suntingan bersama guru) berada di claude.ai:

| Aplikasi | URL claude.ai | Koleksi data |
|---|---|---|
| JADUAL WAKTU AKTIF 2027 | https://claude.ai/artifact/U1Yf3T2QfajDJsa2UeNPga | `plan/jadual` (semua data jadual), `borang` (subjek & kelas setiap guru, id = kod guru), `relif`, `versi` |
| Borang Mengajar Ikut Opsyen 2027 | https://claude.ai/artifact/S2wRjQfXAh1XPjLU3kksNP | `borang` (id = nama guru, `rows:[{s,k,m}]`) |
| Guru Kelas 2027 | https://claude.ai/artifact/5cbsvynfMRN8CFMFkh6YNq | `guruKelas` (id = `1-AMBER`, `{guruKelas,pembantu}`) |
| Staffing Guru 2027 | https://claude.ai/artifact/CKywZRiTVDstDFvZEPWEKG | `staffing` |

## Penting: dua dunia data

- Dalam claude.ai, halaman memanggil `window.claude.use('db')` dan menyimpan ke pangkalan data kongsi; semua guru nampak data yang sama.
- **Di luar claude.ai (GitHub Pages, fail tempatan) `window.claude` tiada.** Halaman jatuh balik kepada data tertanam `window.__SNAP={savedAt,data}` + `localStorage` (`jw-data-v4`). Suntingan di sana hanya tinggal dalam pelayar itu. Jadi GitHub Pages = **paparan sahaja**.
- Claude Code **tidak boleh** baca/tulis pangkalan data claude.ai. Untuk dapat data terbaru, pengguna perlu minta di claude.ai: "eksport data jadual ke GitHub" (atau muat turun JSON dan letak di `data/`). Kalau Claude Code mengubah jadual (`data/.../plan/jadual.json`), perubahan itu **tidak** masuk ke claude.ai secara automatik — beritahu pengguna.
- `once` dalam data ialah bendera migrasi sekali-jalan dalam `norm()`; jangan padam.

## Model data `plan/jadual` (`data.data` dalam JSON)

- `classes[i]` `{code,name,guru,pgk,catatan}` — indeks i dipakai dalam pelajaran. 0–1 Prasekolah, kemudian Tahun 1…6.
- `teachers[i]` `{code(3 huruf),name,subs[],pentadbir?,off:["hari,waktu"],habis:"HH:MM",depan:n}`.
- `lessons[]` = `[guru_idx, hari 0–4 (Isnin–Jumaat), waktu 0–11, kod_subjek, [kelas_idx…]]`. Waktu k = 07:40 + 30k minit. `PER` (perhimpunan Isnin waktu 0) dan `BY` (Jumaat waktu 0) bukan mengajar.
- `kur[tahun][subjek]` waktu seminggu; `pola[tahun][subjek]` susunan blok (cth `3+3+2+2+2`).
- `rehat[tahun]` = indeks waktu rehat; `rehatEx` minit tambahan Prasekolah.
- `pairSubs` subjek dua guru serentak (ADM, TAS, PI(q2)); `groups` kumpulan serentak.

## Peraturan sekolah (dari pengguna)

Kelas & kurikulum
- Kelas 2027: Tahun 1 AMBER/CRYSTAL/DIAMOND/EMERALD/OPAL/PEARL/RUBY; Tahun 2 AMBER–EMERALD; Tahun 3 AMBER–PEARL (6); Tahun 4, 5 dan 6 AMBER/CRYSTAL/DIAMOND/EMERALD/OPAL — 32 kelas + 2 Prasekolah.
- BM: Tahun 1 **12** (susunan 3+3+2+2+2), Tahun 2–3 11 (2+2+2+3+2), Tahun 4–6 9 (2+2+2+2+1).
- **Sains Tahun 4–6: 2+2** (dua blok 2 waktu; pengguna 2026-12-05, `pola[4..6].SN`).
- Tahun 1: BI 8 (2+2+2+2), MT 7 (2+2+3), ADM 4 (dua guru serentak), PJ1 3. Tahun 2–6: MT 2+2+2, BI 2+2+2+3, PJ 1+1 hari berselang.
- Tahun 1 tiada PK, DMZ, PSV, SN, SEJ, RBT. ADM untuk Tahun 1 sahaja. SEJ dan RBT Tahun 4–6.
- PI(q) 3 waktu = PI(q1) 1 waktu (guru PI(j)/PI(u) kelas itu) + PI(q2) 2 waktu berpasangan.
- PJ1–PJ6 mesti tamat selewat-lewatnya **11:10 pagi** (10:40–11:10 di bawah bumbung; pengguna 2026-11-20, dulu 10:40); Tahun 1 hingga 10:55.
- **Tiada PJ pada hari Isnin.**
- **Tahun 2–6: guru PK (Pendidikan Kesihatan) sama dengan guru PJ kelas itu** (pengguna 2026-11-20). Hamparan Guru PJ 2027: https://claude.ai/artifact/5pF63Gcn3qzG8bMVK5f1q8 (lajur Guru PJ = pilihan; bila pengguna kata siap, masukkan PJ+PK ke `borang`).
- TAS kelas yang ada Pendidikan Moral diletak di waktu terakhir sesi.
- Tahun 1–3: tidak lebih 4 subjek berbeza sehari.
- **Pembentukan Karakter (PKR) Tahun 1**: setiap hari 09:10–09:25, diajar oleh **guru subjek waktu sebelumnya** (waktu 3, 08:40–09:10) kelas itu pada hari itu (tiada pelajaran PKR dalam data; aplikasi kira sendiri `pkList()`, tindihan guru PKR dilapor dalam Semak; Jana (`janaAdd/janaConf` melalui `J.pkA`, `genBorang` melalui `tY`) dan isi slot (`bilDo`) mengelaknya). `PK.on=true, guru:false`. Rehat Tahun 1 jadi 09:25–09:55 dan semua waktu Tahun 1 selepas rehat anjak 15 minit lewat (pilihan pengguna 2026-11-17). PJ Tahun 1 boleh tamat paling lewat **10:55** (peraturan dilonggarkan oleh pengguna 2026-11-17; tahun lain kini 11:10 sejak 2026-11-20).
- **Waktu balik** (pengguna 2026-11-20): Tahun 2–3 balik 1:10 petang Isnin–Khamis (waktu 11 terakhir); Tahun 4–6 balik 1:40 (waktu 12), Rabu 1:10; Jumaat semua hingga 12:10 (waktu 9). Aplikasi: `TAMAT`/`endP(c,d)` (Semak 'Waktu balik', isi slot, Jana dari borang). Jangan ubah guru kelas/pembantu bila mengalih pelajaran.
- Rehat: Tahun 1 & 4 09:10–09:40; Tahun 2 & 3 09:40–10:10; Tahun 5 & 6 10:10–10:40; Prasekolah 10:00–10:40.

Guru
- Paling banyak 3 waktu berturut; selepas 3 berturut mesti 2 waktu kosong (1 cukup jika beban ≥ 33 waktu seminggu).
- Paling banyak 7 waktu sehari.
- Tukar ke kelas lain perlu sekurang-kurangnya 1 waktu kosong; blok berturut dalam kelas sama dibenarkan.
- Pentadbir: HEZ, DSZ, NFJ, SAM — tiada peranan guru kelas, **tidak pernah diberi relif**.
- Relif statik: bila ramai guru tidak hadir, guru relif kekal dalam satu kelas sehingga 3 waktu berturut, kemudian ke kelas lain.

## Kerja yang belum selesai (setakat 2026-11-13)

- SSA (Syafia): PJ1 1 CRYSTAL, PJ2 2 AMBER & 2 CRYSTAL, PJ3 3 AMBER & 3 PEARL kini sudah ada dalam jadual (disemak 2026-11-13), tetapi SSA masih ada isu rehat selepas 3 waktu. Dalam borang, 3 AMBER/3 PEARL masih ditanda PJ2 — patut PJ3.
- PJ5 5 AMBER (MAM) masih pada Isnin 10:40 — langgar 'tiada PJ Isnin' dan 'tamat sebelum 10:40'. Pengguna pilih **biarkan dulu** (2026-11-13); pagi Selasa/Rabu 5 AMBER penuh, pilihan tukar dengan BM SUW atau BI DSZ ditolak buat masa ini. Cuba semula selepas lebih banyak subjek dimasukkan.
- Pertindihan PJ6 MFZ Selasa 09:10 (6 AMBER & 6 CRYSTAL): pengguna pilih gabung dalam satu pelajaran. Dibuat dalam repo sahaja, tetapi data repo telah diganti dengan data claude.ai (2026-11-13, 13:08) — **perlu dibuat di claude.ai**. Semak.py kini juga tunjuk MAM Jumaat w2, SCD Rabu w3, MAM Khamis w1 bertindih.
- Bila "kemaskini" dalam sesi yang boleh baca pangkalan data claude.ai (ArtifactData), salin `plan/jadual` terkini ke `data/jadual-waktu-aktif/plan/jadual.json` dahulu.
- BM 1 DIAMOND (ANU) masih 10/12 — tiada slot Isnin yang ikut peraturan guru.
- Banyak subjek lain belum dijadualkan (lihat `tools/semak.py`). Laporan semak.py ialah anggaran; menu **Semak** dalam aplikasi ialah rujukan utama.
- Guru kelas & pembantu: **sumber betul ialah JADUAL WAKTU AKTIF 2027** (`classes[].guru` dan `classes[].pgk`), bukan Borang Guru Kelas. Keputusan pengguna 2026-11-13. Borang Guru Kelas (15 kelas sahaja diisi) berbeza di 12 tempat dan ada kelas '1 SAPPHIRE' yang tiada dalam jadual — jangan salin borang ke jadual.
- Borang Opsyen: data masuk ke jadual hanya bila pengguna minta. **Kecuali Matematik:** guru MT setiap kelas sentiasa ikut isian Borang Opsyen (Cikgu Iskandar IRT, Ketua Panitia MT) — keputusan pengguna 2026-11-17. Semak dengan `opsyen/semak_mt.py` (dalam scratchpad sesi) atau bandingkan rows `s=MT` dengan `borang/<kod>.subjek MT`.
- Pemulihan 2 DIAMOND & 2 EMERALD: 6 BM + 4 MT serentak, guru berbeza setiap kelas, Noraliza (NJA) ajar murid pemulihan. Opsyen 2026-11-17 09:2x: MT 2 DIAMOND = NOA, 2 EMERALD = FAU, 1 RUBY = NOA. Pelajaran MT sudah ditukar (v351). Serentak BM/MT 2D/2E belum dibuat: tidak muat selagi slot 3C/4C NJA kekal; slot 3C/4C NJA pun sudah tidak sepadan dengan BM/MT 3 CRYSTAL/4 CRYSTAL selepas Jana 09:22 — tunggu jawapan pengguna tentang peraturan pemulihan 3C/4C. **2026-11-19:** pengguna sahkan kelas pemulihan hanya 2 DIAMOND & 2 EMERALD (3C/4C bukan pemulihan; label PBM/PM3(3C/4C) NJA sudah lapuk). Carian serentak BM/MT 2D/2E (alih BM/MT/BI kelas itu sahaja) tiada penyelesaian — NOA, FAU, NJA hanya sama kosong Selasa. Pengguna pilih **tangguh** sehingga lebih banyak subjek siap (cuba 'Jana kelas dipilih' nanti).

## Borang Guru PAI 2027 (dalam talian)

- https://claude.ai/artifact/8wNrLFyhvXZxHfuJae2Tt7 — untuk Ustazah Nur Syazwani (NSA) isi guru PI(j), PI(u), PI(q1), PI(q2) ×2, TAS ×2, BA setiap kelas. Koleksi `pai`, id = `1-AMBER`, medan `PIj,PIu,PIq1,PIq2a,PIq2b,TASa,TASb,BA` (kod guru), `catatan`, `oleh`, `masa`.
- Pengguna mahu isian ini dimasukkan ke `borang` jadual (subjek ikut kod: PI(j), PI(u), PI(q1), PI(q2), TAS, BA) bila sudah diisi.

## Borang Guru Bahasa Arab 2027 (dalam talian)

- https://claude.ai/artifact/2HnKeUeSqPngwPutaQxTvk — untuk Ketua Panitia BA isi guru BA setiap kelas (3 waktu). Koleksi `ba`, id = `1-AMBER`, medan `BA` (kod guru), `catatan`, `oleh`, `masa`. Dibuat 2026-11-19, kosong. Masukkan ke `borang` jadual (subjek BA) bila diisi.

## Tukar kod guru (2026-11-20)

Pengguna menukar 48 kod guru (singkatan) melalui hamparan Singkatan Guru (https://claude.ai/artifact/37Z4MZ9ds3Yj9ZCwUk3EMf). Kod lama dalam nota di atas merujuk kod sebelum tukar. Peta lama→baharu: NFJ→PKHEM, SAM→PKKO, AAM→ZIZ, ABA→ABU, ATA→MIZ, ANU→NUA, AMH→ATH, CSC→ARA, FMH→TIM, FAU→GEE, HAW→WIM, HAY→YAT, HHM→HAZ, IRT→IS, MSM→RIL, MZY→YAD, MHA→BOB, MAA→NIN, MAM→ASY, CSM→CHE, NAI→ALIA, NAA→WAA, NIK→YANI, NOR→NORA, NJA→LIZ, NOA→HUD, NAM→MAL, NUR→DIL, NFS→FAR, NZM→ZAW, NZA→IZZ, NUA→AIN, NQN→NISA, RMS→FID, RAP→KORA, RAS→RR, SMZ→IRA, SMM→SMS, SNB→NAD, SSS→SAL, SSY→SAR, SUH→ILA, SSA→FIA, WAW→WAS, ZAI→AAK, ZAH→ZUL, ZUR→INA, AFA→AISY. NMS kekal NMS. Borang PAI & BA turut dikemas kini. Kod kini boleh 2–5 huruf. Tukar kod dalam aplikasi (Guru → Tukar nama / singkatan) mengemas kini guru kelas, pasangan, borang & relif (`tukarKod`).

## aSc Timetables (2026-12-05)

- Pengguna mencuba aSc (komputer Windows, folder `C:\TimeTables`). Fail utama: `JW VERSI #2 (5 DIS) SAMA APLIKASI.roz` (abaikan #1 dan CUBAAN). JADUAL WAKTU AKTIF kekal jadual utama.
- XML aSc dijana dengan skrip Python (scratchpad `/home/claude/asc/gen4.py`, data dari DB): daysdef lesson MESTI "Mana-mana hari" (`days="10000,01000,..."`), bukan "Setiap hari" `11111` (aSc anggap wajib setiap hari). Blok berturut jadi kad berkembar, tambah kad REHAT (waktu rehat ikut tahun) dan PKR Tahun 1 (guru waktu 3), warna subjek dari `subjects[].h`.
- Butang "Eksport aSc XML" dalam aplikasi masih guna "Setiap hari" — belum dibetulkan (edit_version gagal cari teks).
- Dalam aSc: Bells 2 = Tahun 1 (4: 9:10–9:25, rehat cetak 9:25–9:55, 5: 9:55 … 12: 13:25–13:55); Bells 3 = Prasekolah (5: 9:40–10:00, 6: 10:00–10:40). Kekangan: PJ masa off (Isnin; PJ2–6 waktu 8–12; PJ1 waktu 7–12), Kad Perhubungan PJ tidak sehari 2 kali & rehat tidak pecah blok BM/BI/MT/SN, guru max 7/hari, Parameter kelelahan 3 berturut.
- Bila buat fail aSc baharu: Fail→Baru, set Maks waktu 12 dalam wizard, Impot XML, kemudian set semula loceng.

## GitHub Pages

- Repo: `wimepalhijau/jadual-waktu-2027` (public, cawangan `main`).
- Settings → Pages → Source: *Deploy from a branch* → `main` / `/docs`.
- URL: https://wimepalhijau.github.io/jadual-waktu-2027/
- Repo public bermakna nama guru & jadual boleh dilihat sesiapa; `docs/index.html` diberi `noindex` supaya tidak diindeks enjin carian.

## Pemulihan (2026-12-01)

- Guru pemulihan: LIZ (Noraliza). Kelas pemulihan: **3 AMBER + 3 EMERALD (gabung)**. **v509 (2026-12-01): pemulihan 4 CRYSTAL dibuang atas permintaan pengguna** (PBM/PMT [20] dipadam). Setiap satu BM 6 waktu + MT 4 waktu, serentak dengan pelajaran BM/MT kelas itu.
- Kod subjek LIZ (v507, semua blok 2 waktu): `PBM(3A/3E)` serentak BM 3A FAM & 3E FNF (Isn w1–2, Sel w2–3, Jum w2–3); `PM(3A/3E)` serentak MT 3A ZMJ & 3E IS (Isn w5–6, Jum w5–6); `PBM(4C)` serentak BM 4C SUW (Sel w10–11, Rab w7–8, Kha w4–5); `PM(4C)` serentak MT 4C ARO (Rab w4–5, Jum w7–8). Label lama PBM/PM3(3C/4C) dibuang.
- Pengguna benarkan LIZ 4 waktu berturut pada Jumaat sahaja. Untuk ini pelajaran kelas Tahun 3 & 4 (3A/3C/3D/3E/3O/3P, 4A/4C/4D/4E/4O) telah dialih (2026-12-01).
- **v508:** kod disatukan jadi `PBM` (Pemulihan Bahasa Melayu) dan `PMT` (Pemulihan Matematik), dan pelajaran LIZ kini ada kelas (`[20]` untuk 4C, `[13,16]` untuk 3A+3E) supaya muncul dalam jadual kelas, serentak dengan BM/MT kelas (seperti pairing). Kelas bertindih BM+PBM / MT+PMT adalah sengaja.
- **v533 (2026-12-02): Pemulihan 2 DIAMOND & 2 EMERALD dimasukkan** (LIZ, tidak gabung, kelas `[11]`/`[12]`): PBM 2+2+2, PMT 2+2, serentak BM/MT kelas. Pengguna benarkan LIZ 8 waktu dan 4 berturut pada **Rabu** (selain Jumaat). Jadual LIZ: Isn 3A/3E PBM w1–2, PMT w5–6, 2E PBM w9–10; Sel 3A/3E PBM w2–3, 2E PMT w5–6, 2D PBM w8–9; Rab 2E PBM w2–3, 2D PBM w5–6, 2D PMT w8–9, P w10–11; Kha 2D PBM w2–3, 2D PMT w5–6, 2E PBM w9–10; Jum 3A/3E PBM w2–3, PMT w5–6, 2E PMT w7–8. ~83 pelajaran kelas Tahun 1–5 dialih untuk muatkan.
- Bila alih BM/MT kelas ini, alih slot LIZ sekali.
