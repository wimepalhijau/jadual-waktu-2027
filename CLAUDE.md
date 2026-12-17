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
- `lessons[]` = `[guru_idx, hari 0–4 (Isnin–Jumaat), waktu 0–11, kod_subjek, [kelas_idx…]]`. Waktu k = 07:40 + 30k minit. `PER` (perhimpunan Isnin waktu 0) bukan mengajar. Bacaan Yasin (`BY`) sudah dibuang; Jumaat waktu 0 (7:40) ialah waktu mengajar biasa (disahkan 2026-12-18).
- `kur[tahun][subjek]` waktu seminggu; `pola[tahun][subjek]` susunan blok (cth `3+3+2+2+2`).
- `rehat[tahun]` = indeks waktu rehat; `rehatEx` minit tambahan Prasekolah.
- `pairSubs` subjek dua guru serentak (ADM, TAS, PI(q2)); `groups` kumpulan serentak.

## Peraturan sekolah (dari pengguna)

Kelas & kurikulum
- Kelas 2027: Tahun 1 AMBER/CRYSTAL/DIAMOND/EMERALD/OPAL/PEARL/RUBY; Tahun 2 AMBER–EMERALD; Tahun 3 AMBER–PEARL (6); Tahun 4, 5 dan 6 AMBER/CRYSTAL/DIAMOND/EMERALD/OPAL — 32 kelas + 2 Prasekolah.
- BM: Tahun 1 **10** (susunan 2+2+2+2+2; pengguna 2026-12-09, dulu 12 = 3+3+2+2+2). Rumus baharu: sekolah boleh pilih BM Tahun 1 10 atau 12 waktu; kini pilih 10. Untuk kembali ke 12, pulihkan 14 pelajaran dalam nota 2026-12-09 (malam), Tahun 2–3 11 (2+2+2+3+2), Tahun 4–6 9 (2+2+2+2+1).
- **Sains Tahun 4–6: 2+2** (dua blok 2 waktu; pengguna 2026-12-05, `pola[4..6].SN`).
- Tahun 1: BI 8 (2+2+2+2), MT 7 (2+2+3), ADM 4 (dua guru serentak), PJ1 3. Tahun 2–6: MT 2+2+2, BI 2+2+2+3, PJ 1+1 hari berselang.
- Tahun 1 tiada PK, DMZ, PSV, SN, SEJ, RBT. ADM untuk Tahun 1 sahaja. SEJ dan RBT Tahun 4–6.
- PI(q) 3 waktu = PI(q1) 1 waktu (guru PI(j)/PI(u) kelas itu) + PI(q2) 2 waktu berpasangan.
- PJ1–PJ6 mesti tamat selewat-lewatnya **11:10 pagi** (10:40–11:10 di bawah bumbung; pengguna 2026-11-20, dulu 10:40); Tahun 1 juga 11:10 (sejak 2026-12-10).
- **Tiada PJ pada hari Isnin.**
- **Tahun 2–6: guru PK (Pendidikan Kesihatan) sama dengan guru PJ kelas itu** (pengguna 2026-11-20). Hamparan Guru PJ 2027: https://claude.ai/artifact/5pF63Gcn3qzG8bMVK5f1q8 (lajur Guru PJ = pilihan; bila pengguna kata siap, masukkan PJ+PK ke `borang`).
- TAS kelas yang ada Pendidikan Moral diletak di waktu terakhir sesi.
- Tahun 1–3: tidak lebih 4 subjek berbeza sehari.
- **Pembentukan Karakter (PKR) Tahun 1**: setiap hari 09:10–09:25, diajar oleh **guru subjek waktu sebelumnya** (waktu 3, 08:40–09:10) kelas itu pada hari itu (tiada pelajaran PKR dalam data; aplikasi kira sendiri `pkList()`, tindihan guru PKR dilapor dalam Semak; Jana (`janaAdd/janaConf` melalui `J.pkA`, `genBorang` melalui `tY`) dan isi slot (`bilDo`) mengelaknya). `PK.on=true, guru:false`. Rehat Tahun 1 jadi 09:25–09:55 dan semua waktu Tahun 1 selepas rehat anjak 15 minit lewat (pilihan pengguna 2026-11-17). PJ Tahun 1 boleh tamat paling lewat **11:10** (pengguna 2026-12-10; dulu 10:55).
- **Waktu balik** (pengguna 2026-12-16): Tahun 1–3 Isnin 1:40, Selasa–Khamis 1:10, Jumaat 12:10; Tahun 4–6 Isnin/Selasa/Khamis 1:40, Rabu 1:10, Jumaat 12:10. `TAMAT={1-3:[11,10,10,10,8],4-6:[11,11,10,11,8]}`. Tahun 1 kini tepat 47 slot = 47 waktu (penuh). Aplikasi: `TAMAT`/`endP(c,d)` (Semak 'Waktu balik', isi slot, Jana dari borang). Jangan ubah guru kelas/pembantu bila mengalih pelajaran.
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
- **2026-12-09:** Butang "Eksport aSc XML" dalam aplikasi dibetulkan (sama logik gen4): "Mana-mana hari", waktu berturut jadi kad berkembar (BM/PBM 2+2+2 = 3 kad x 2), kad REHAT & PKR, warna subjek. Fungsi lama dinamakan `ascXmlLama`.
- Dalam aSc: Bells 2 = Tahun 1 (4: 9:10–9:25, rehat cetak 9:25–9:55, 5: 9:55 … 12: 13:25–13:55); Bells 3 = Prasekolah (5: 9:40–10:00, 6: 10:00–10:40). Kekangan: PJ masa off (Isnin; PJ2–6 waktu 8–12; PJ1 waktu 7–12), Kad Perhubungan PJ tidak sehari 2 kali & rehat tidak pecah blok BM/BI/MT/SN, guru max 7/hari, Parameter kelelahan 3 berturut.
- **Cadangan rehat baharu (pengguna 2026-12-05, DITANGGUH):** Tahun 1 9:25–9:55 (kekal), Tahun 2 9:10–9:40 (dulu 9:40), Tahun 3 & 4 9:40–10:10 (Tahun 4 dulu 9:10), Tahun 5 & 6 10:10–10:40. Perlu susun semula hampir semua jadual Tahun 2 & 4 (cubaan carian: 22/45 hari-kelas tak boleh dibaiki dalam hari sama). Buat bila jana semula nanti; `rehat[2]=3`, `rehat[4]=4`.
- Dalam aSc, JANGAN tekan **Periksa** (ia keluarkan semua kad tak berkunci untuk uji jana) — guna **Pengesahan**.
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

## 2026-12-08
- DHA: PSV 4 AMBER & 5 CRYSTAL dibuang (borang & jadual); DHA ajar PM 4 AMBER 6 waktu serentak semua slot PI (v637). PSV 4A & 5C kini tiada guru.
- Pemulihan dalam DB telah hilang (sebelum v632). v638: LIZ 2D (PBM Sel w9-10, Rab w1-2, Kha w2-3; PMT Isn w9-10, Sel w5-6) & 2E (PBM Isn w1-2, Rab w5-6, Jum w1-2; PMT Isn w5-6, Jum w5-6), kelas [11]/[12].
- 3A+3E gabung BELUM: BM/MT 3A & 3E tiada slot sama. Carian (scratchpad /home/claude/fix/c638.py, beam, ~20 min/aras) dihentikan atas permintaan pengguna; separa: BM Rab w5-6, BM Sel w9-10. Tangguh.
- Aplikasi: tulisan sel panjang dikecilkan (.lc/.lt b.md/.ln); BY dipaparkan dalam jadual kelas tanpa nama guru (slotInfo, gaya aSc).
- Fail aSc belum dikemas kini dengan perubahan hari ini.
- **Ketetapan Jana (pengguna 2026-12-08):** semasa menjana jadual, set DAHULU pemulihan (PBM/PMT), PJ, Tasmik (TAS), Pendidikan Moral (serentak PAI) dan semua subjek berpasangan; baru subjek lain. Dalam aplikasi: `genBorang` kini guna `prioOf` (pemulihan 40000 > PJ 30000 > PM/TAS/berpasangan 20000). NOTA: `genBorang` belum menjana PBM/PMT (pemulihan tiada dalam `kur`, dan pelajaran kelas Tahun 1–6 dibuang semasa jana) — itulah sebab pemulihan hilang. Selepas jana, masukkan semula pemulihan dahulu.
- Carian CP-SAT (scratchpad /home/claude/fix/cp638.py) 3A+3E gabung dengan susun semula 2 kelas: tidak muat tanpa langgar peraturan LIZ (beban harian/berturut/tukar kelas) jika 2D/2E juga perlu. Perlu jana semula Tahun 2–3 dengan pemulihan diset dahulu.
- **2026-12-09: Kumpulan guru khas.** Menu Kumpulan kini ada medan `guru`, `ikut` (subjek kelas serentak), `bil` (bilangan waktu), `pecahan`. `genBorang` gabungkan blok `ikut` kelas-kelas kumpulan menjadi satu blok (`b.cs`, `khas:true`) + pelajaran guru khas `[guru,d,p,sub,cls]`, disusun paling awal. `janaSetup` sedia menyatukan unit yang berkongsi kelas. DB v644 `groups`: Pemulihan BM/MT 3A+3E (gabung), 2D, 2E (LIZ, 6=2+2+2 / 4=2+2). Diuji dengan jsdom (/tmp/t2.js): 30 waktu LIZ, semua serentak BM/MT.
- **2026-12-09 (v650): 5 pertindihan guru dibetulkan** (NISA Sel w7, AISY Sel w7, DMW Rab w2, FNF Rab w9, ILA Kha w7) dengan alih 18 blok dalam kelas 2A, 2C, 4A, 4D, 3E, 1A, 2E (carian CP-SAT, scratchpad /home/claude/fix5/cp3.py; had 3 berturut, 7 sehari, PKR Tahun 1). Dibuat melalui migrasi sekali-jalan `once.fixTindih1209` dalam `norm()` + `window.__pushOnce` (simpan ke DB sekali). Fail aSc baharu: `C:\TimeTables\JW VERSI 4 - 9 DIS TIADA TINDIH.roz` (dari `jadual-waktu-2027-aSc-9dis.xml`), loceng belum diset.

## 2026-12-09 (malam)
- **BM Tahun 1 jadi 10 waktu (2+2+2+2+2)** atas permintaan pengguna. Migrasi `once.bmT1x10` dalam `norm()` buang 14 pelajaran BM (waktu ke-3 blok 3 waktu): 1A Isn w6, Sel w6; 1C Rab w6, Kha w6; 1D Sel w6, Rab w6; 1E Sel w6, Kha w0; 1O Isn w6, Jum w7; 1P Isn w6, Sel w0; 1R Isn w7, Jum w6. `kur[1].BM=10`, `pola[1].BM='2+2+2+2+2'`. Slot kosong kelas belum diisi.

## 2026-12-10: Tasmik + PKR Tahun 1
- Pengguna: Tahun 1 setiap hari **Tasmik 15 minit (09:10–09:25) + PKR 15 minit (09:25–09:40)** sebelum rehat; rehat Tahun 1 jadi 09:40–10:10; waktu selepas rehat anjak 30 minit (Tahun 1 waktu 12 = 13:40–14:10). Waktu 1 sekolah kekal 7:40 (7:30–7:40 sebelum kelas).
- Aplikasi v1796873500: `PK={code:'TAS/PKR',name:'Tasmik & Pembentukan Karakter',min:30}`; nota "15 minit lewat" jadi 30. Andaian (pengguna tidak jawab): guru waktu sebelumnya (waktu 3, 08:40–09:10) ambil Tasmik + PKR.
- Migrasi `once.tasPkr1210` (DB v654): buang TAS 2 waktu seminggu Tahun 1 + `kur[1].TAS`. Untuk pulihkan (v653): 1A Isn w1–2 (ZIZ, MIZ, YAT); 1C Jum w1–2 (ZIZ, TIM, CHE); 1D Kha w0–1 (ZIZ, WAA, NSA); 1E Isn w4–5 (ZIZ, YAT, YANI); 1O Rab w6–7 (ZAW, NISA, IRA); 1P Kha w4–5 (TIM, WAA, IRA); 1R Sel w4–5 (MIZ, IRA, SAL).
- Kesan: PJ1 1O Rab w5 (ASY) kini 10:40–11:10. **Had PJ Tahun 1 kini 11:10 (pengguna 2026-12-10; `PJ_END_T1=670`, dulu 10:55)** — jadi 1O Rab w5 OK. PJ1 lewat yang tinggal: 1A Sel w11, 1E Kha w9, 1P Isn w11. Fail aSc Bells 2 perlu dikemas kini.

## 2026-12-16: 1 AMBER diimport dari aSc
- Pengguna susun 1 AMBER dalam aSc (`C:\TimeTables\jw versi#1 (4 januari 2027).roz`; fail itu hanya ada 1A & 3A). Eksport XML: `C:\TimeTables\eksport-4jan2027-16dis.xml` (Fail → Ekspot → aSc Timetables 2012 XML).
- Migrasi `once.asc1A1216` (DB v677): ganti semua pelajaran kelas [2]. TAS 2 waktu dalam aSc dibuang (Tasmik kini slot PKR). 9 blok dialih untuk elak 4 tindihan (MIZ Isn w2–3, RR Kha w6, RAN Sel w8, YAT PKR Isn). Baki: BM dua kali Isnin; Isnin tamat w11; beberapa guru >3 berturut.
- 3 AMBER dari aSc TIDAK diimport: kad REHAT di tempat salah (pelajaran jatuh pada rehat Tahun 3) & pemulihan 3E tidak sepadan. Tunggu pengguna betulkan di aSc.

## 2026-12-16 (tengah hari): Rehat Tahun 1 9:10 + PKR subjek biasa
- Pengguna: rehat T1 9:10–9:40, T2 & T3 9:40–10:10, T4 9:10–9:40, T5 & T6 10:10–10:40 (T6 disahkan). PKR 30 minit Isnin–Khamis sebelum rehat, **Tahun 1 sahaja**, guru = guru PJ/PI(q1)/BM/MT kelas itu. TAS 2 waktu seminggu dikembalikan (guru seperti v653).
- Aplikasi v1797395405: `PK.on=false` (tiada lagi anjak 30 minit / slot TAS/PKR); `hadRows` abaikan PKR dalam kiraan 4 subjek. Migrasi `once.pkr1216` (DB v678): ganti semua pelajaran kelas Tahun 1 [2..8] dengan susunan CP-SAT (scratchpad /home/claude/g1a/t1h.py, data v677.json), tambah subjek `PKR`, `kur[1].TAS=2`, `kur[1].PKR=4`. PKR = pelajaran biasa waktu indeks 2 (8:40–9:10) Isn–Kha.
- Baki: Isnin waktu 2 kosong untuk 1O, 1P, 1R; 12 hari-kelas tamat waktu 12 (1:40); BM dua kali sehari di 3 tempat; beberapa guru >3 berturut / tukar kelas tanpa rehat.

## 2026-12-16 (petang): Guru PKR = guru subjek sebelumnya
- Pengguna: subjek sebelum PKR (waktu indeks 1, 8:10–8:40) mesti guru yang sama dengan guru PKR. Guru PKR dibenarkan: guru PJ, PI(q1), BM, MT, BA, BI kelas itu. Isnin hanya subjek 1 waktu (PI(j)/PI(q1)/BA) muat sebelum PKR.
- Migrasi `once.pkrSama1216` (DB v679): Tahun 1 disusun semula (scratchpad /home/claude/g1a/t1s3.py, data v678s.json) + 5 tukar slot kelas lain (kebenaran pengguna): 3O Isn BA IRA w1-2↔BI ABU w5-6; 4E Isn PI(q2) WAA/ZAW w1-2↔BI DSZ w10-11; 3A Rab PJ3 FIA w2↔BI RIL w6; 2E PI(j) Sel w10↔PI(q1) Jum w3 (NSA); 2E SN ALIA Rab w10↔BA IRA Isn w3.
- Baki: 1A Rabu ADM (RR) w1 tetapi PKR MFZ. Lebih banyak isu guru >3 berturut/tukar kelas.
- aSc: fail baharu `C:\TimeTables\JW VERSI 5 - 16 DIS PKR GURU SAMA.roz` dari `jadual-waktu-2027-aSc-16dis.xml` (gen5.py: kad REHAT semua tahun termasuk Tahun 1 w4; PKR subjek biasa). Tahun 1 kini guna loceng biasa.
- **Buang MKH (pengguna 2026-12-16):** migrasi `once.buangMKH1216` (DB v680): guru indeks 25 jadi `TIADA` / "TIADA GURU" (indeks kekal, pelajaran MT 3O, PJ5+PK 5O, PJ6+PK 6D kekal di slot sama), PD/PER/BY MKH dipadam, pembantu 5 OPAL dikosongkan. `borang/MKH` dipadam, diganti `borang/TIADA`. Fail aSc VERSI 5 masih ada MKH.

## 2026-12-16 (petang 2): Waktu balik baharu + Tahun 1 penuh
- Aplikasi v1797400511: `TAMAT` dikemas kini (lihat peraturan Waktu balik). Migrasi `once.tamat1216` (DB v681): Tahun 1 disusun semula (scratchpad /home/claude/g1a/t1x.py + t1final.json; 1R BM Rab w5 dialih ke Kha w10, PJ1 ASY ke Rab w5) + 3 tukar slot kelas lain: 3D PI(q1) SAL Kha w10↔PK SCD Isn w3; 2E BA IRA Rab w10↔PK RIL Isn w8; 6C PI(q1) NISA Rab w6↔BM HAZ Jum w8.
- Baki: PKR 1A Rab (ADM RR sebelum, PKR MFZ) & 1D Rab (ADM sebelum, PKR NUA) tidak ikut 'guru sama'; BM 1R Khamis 3 berturut; banyak isu guru >3 berturut.
- aSc v681: `C:\TimeTables\JW VERSI 6 - 16 DIS WAKTU BALIK BARU.roz` (dari `jadual-waktu-2027-aSc-16dis-v6.xml`, tiada MKH, guru TIADA). Fail VERSI 5 tersimpan dengan nama `document1.rozJW VERSI 5 - 16 DIS PKR GURU SAMA.roz` (lapuk).
