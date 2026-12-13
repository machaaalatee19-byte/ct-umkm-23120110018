# 04 · Algorithm Design: Flowchart dan Pseudocode per Fitur Wajib

**Minggu:** PTS−1 · **Dinilai di:** PTS, kriteria *Algorithm (flowchart + pseudocode)* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Algorithm Design.** Setiap Fitur Wajib ditulis sebagai langkah yang cukup kaku untuk diterjemahkan ke kode, dan cukup jelas untuk dibaca pemilik UMKM. Bagian kasus tepi melatih **Evaluation**: kamu mencari di mana algoritmamu bisa salah sebelum kodenya ada.

## 1. Yang harus ada

Untuk **setiap** Fitur Wajib (FW1, FW2, dan seterusnya, sama dengan README bagian 5), ada empat bagian:

- [ ] **Input dan output**: data apa yang masuk (nama atribut dari `03`) dan apa yang keluar, termasuk pesan galat.
- [ ] **1 flowchart Mermaid** dengan node `Mulai` dan `Selesai`, dan **minimal 1 keputusan** (belah ketupat) yang punya **tepat 2 cabang berlabel** (misalnya `Ya` dan `Tidak`).
- [ ] **Pseudocode** yang memakai **nama atribut yang sama persis** dengan model data di `03`.
- [ ] **Minimal 1 kasus tepi**, dengan hasil yang diharapkan.

Ditambah satu bagian untuk seluruh file:

- [ ] **1 uji tangan** untuk FW yang paling rumit: satu contoh input yang kamu jalankan sendiri baris demi baris sampai keluar output.

## 2. Cara mengerjakan

### 2.1 Aturan pseudocode

- Kata kunci: `JIKA ... MAKA ... SELAIN ITU`, `UNTUK SETIAP ... DALAM ...`, `SELAMA`, `KEMBALIKAN`. Nama proses ditulis `NAMA_PROSES(input)`.
- Satu langkah satu baris. Isi blok ditulis menjorok.
- Tidak ada kata yang tidak bisa diprogram: "secukupnya", "segera", "biasanya", "kalau perlu".
- Angka aturan ditulis jelas, dan asalnya ada di `03` (misalnya `estimasiHari` dari pola P2).

### 2.2 Aturan flowchart

- Oval untuk mulai dan selesai: `S(["Mulai"])`. Kotak untuk langkah: `A["Hitung total"]`. Belah ketupat untuk keputusan: `D{"Stok kurang dari 5?"}`.
- Setiap keputusan punya tepat 2 cabang berlabel: `D -- "Ya" --> ...` dan `D -- "Tidak" --> ...`. Cabang tanpa label adalah tempat bug bersembunyi.
- Perulangan digambar sebagai panah yang kembali ke keputusan sebelumnya.
- Label selalu diberi tanda kutip, dan jangan memakai `end` sebagai ID node.

### 2.3 Mencari kasus tepi

Bug paling sering muncul di batas, bukan di tengah. Tanyakan untuk setiap input:

- Bagaimana kalau kosong, nol, atau negatif?
- Bagaimana kalau tepat di batas aturan, dan satu langkah di luar batas?
- Bagaimana kalau datanya sangat banyak atau sangat besar?
- Bagaimana kalau ada dua pilihan sekaligus, atau data yang sama dimasukkan dua kali?
- Bagaimana kalau hasilnya jatuh di hari libur atau jam tutup?

Kasus tepi di sini menjadi bahan kasus uji di `05-testing.md`.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini hanya menunjukkan **satu** fitur (FW2), dan FW2 juga dipilih untuk uji tangan karena paling rumit. File milikmu memuat empat bagian untuk **setiap** FW, ditambah satu uji tangan.

### FW2 · Janji ambil otomatis

**Input:** `tglMasuk` (tanggal), `kodePekerjaan` (daftar kode), tabel `JENIS_PEKERJAAN` (`kode`, `estimasiHari`).
**Output:** `janjiAmbil` (tanggal), atau pesan galat. Kios tutup hari Minggu, jadi lama pengerjaan dihitung dalam hari kerja.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca tglMasuk dan kodePekerjaan"]
    I --> D1{"kodePekerjaan kosong?"}
    D1 -- "Ya" --> E1["Tampilkan galat: Pilih minimal satu pekerjaan"]
    E1 --> X(["Selesai"])
    D1 -- "Tidak" --> L0["lama ← 0"]
    L0 --> D2{"Masih ada kode yang belum dicek?"}
    D2 -- "Ya" --> D3{"Kode ada di JENIS_PEKERJAAN?"}
    D3 -- "Tidak" --> E2["Tampilkan galat: Pekerjaan tidak dikenal"]
    E2 --> X
    D3 -- "Ya" --> M["lama ← MAKS(lama, estimasiHari)"]
    M --> D2
    D2 -- "Tidak" --> J0["janjiAmbil ← tglMasuk; sisa ← lama"]
    J0 --> D4{"sisa > 0?"}
    D4 -- "Ya" --> J1["janjiAmbil ← janjiAmbil + 1 hari"]
    J1 --> D5{"janjiAmbil hari Minggu?"}
    D5 -- "Ya" --> D4
    D5 -- "Tidak" --> J2["sisa ← sisa - 1"]
    J2 --> D4
    D4 -- "Tidak" --> O["Tampilkan janjiAmbil"]
    O --> X
```

**Pseudocode**

```text
HITUNG_JANJI_AMBIL(tglMasuk, kodePekerjaan, JENIS_PEKERJAAN)
  JIKA kodePekerjaan kosong MAKA
    KEMBALIKAN galat "Pilih minimal satu pekerjaan"
  lama ← 0
  UNTUK SETIAP kode DALAM kodePekerjaan
    JIKA kode tidak ada di JENIS_PEKERJAAN MAKA
      KEMBALIKAN galat "Pekerjaan tidak dikenal: " + kode
    lama ← MAKS(lama, JENIS_PEKERJAAN[kode].estimasiHari)
  janjiAmbil ← tglMasuk
  sisa ← lama
  SELAMA sisa > 0
    janjiAmbil ← janjiAmbil + 1 hari
    JIKA janjiAmbil bukan hari Minggu MAKA
      sisa ← sisa - 1
  KEMBALIKAN janjiAmbil
```

`MAKS`, bukan jumlah: jam T11 (mesin dan kaca) selesai dalam 4 hari kerja, sama dengan lama mesin saja. Cek ke data `01`: dengan aturan ini, 20 dari 20 tiket contoh selesai paling lambat pada janji ambilnya.

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `kodePekerjaan` kosong | Galat "Pilih minimal satu pekerjaan"; tiket tidak disimpan | FW1: setiap tiket memuat pekerjaan |
| K2 | Masuk Sabtu, pekerjaan `KCA` (1 hari) | `janjiAmbil` = Senin, Minggu dilewati | Kios tutup Minggu (`01`) |
| K3 | Pekerjaan `MSN` dan `KCA` sekaligus | `lama` = 4, bukan 5 | Pola P2 dan tiket T11 |

**Uji tangan (FW2, fitur paling rumit):** masuk Rabu, `kodePekerjaan` = `["MSN", "KCA"]`

| Langkah | `lama` | `janjiAmbil` | `sisa` |
|---|---|---|---|
| Kode `MSN`: MAKS(0, 4) | 4 | | |
| Kode `KCA`: MAKS(4, 1) | 4 | | |
| Mulai hitung hari | 4 | Rabu | 4 |
| +1 hari | 4 | Kamis | 3 |
| +1 hari | 4 | Jumat | 2 |
| +1 hari | 4 | Sabtu | 1 |
| +1 hari, Minggu dilewati | 4 | Minggu | 1 |
| +1 hari | 4 | Senin | 0 |

Output: `janjiAmbil` = **Senin**.

## 4. Cek sebelum commit

- [ ] Setiap FW di README punya bagian di file ini.
- [ ] Setiap flowchart punya Mulai, Selesai, dan keputusan dengan dua cabang berlabel, serta tampil sebagai gambar di github.com.
- [ ] Nama atribut di pseudocode sama persis dengan model data di `03`.
- [ ] Setiap FW punya minimal 1 kasus tepi, dan ada 1 uji tangan untuk FW paling rumit yang sudah kujalankan sendiri.
- [ ] Langkah dan keputusan di flowchart sama dengan pseudocode-nya (cek diri, supaya kode nanti tidak bingung mengikuti yang mana).

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

Salin blok FW di bawah ini sekali untuk setiap FW. Nomori kasus tepi berurutan di seluruh file (K1, K2, dan seterusnya). Uji tangan ditulis sekali saja, di bagian paling bawah.

### FW1 · Kalkulator HPP dari bahan + tenaga + overhead

**Input:** `kodeProduk` (teks), daftar `BAHAN` produk itu (`namaBahan` teks, `biayaBahan` angka), `upahPerProduk` (angka), `overheadPerProduk` (angka).
**Output:** `hpp` (angka) beserta rincian bahan, upah, dan overhead, atau pesan galat.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca kodeProduk, upahPerProduk, overheadPerProduk, dan daftar BAHAN produk itu"]
        I --> D1{"Daftar BAHAN kosong?"}
            D1 -- "Ya" --> E1["Tampilkan galat: Tambahkan minimal satu bahan"]
                E1 --> X(["Selesai"])
                    D1 -- "Tidak" --> D2{"upahPerProduk atau overheadPerProduk kosong atau kurang dari 0?"}
                        D2 -- "Ya" --> E2["Tampilkan galat: Isi upah dan overhead dengan angka 0 atau lebih"]
                            E2 --> X
                                D2 -- "Tidak" --> T0["totalBahan ← 0"]
                                    T0 --> D3{"Masih ada BAHAN yang belum dijumlah?"}
                                        D3 -- "Ya" --> D4{"biayaBahan bukan angka atau kurang dari 0?"}
                                            D4 -- "Ya" --> E3["Tampilkan galat: Biaya bahan tidak valid"]
                                                E3 --> X
                                                    D4 -- "Tidak" --> T1["totalBahan ← totalBahan + biayaBahan"]
                                                        T1 --> D3
                                                            D3 -- "Tidak" --> H["hpp ← totalBahan + upahPerProduk + overheadPerProduk"]
                                                                H --> O["Tampilkan rincian dan hpp"]
                                                                    O --> X
                                                                    ```

                                                                    **Pseudocode**

                                                                    ```text
                                                                    HITUNG_HPP(kodeProduk, BAHAN, upahPerProduk, overheadPerProduk)
                                                                      daftar ← semua BAHAN dengan kodeProduk yang sama
                                                                        JIKA daftar kosong MAKA
                                                                            KEMBALIKAN galat "Tambahkan minimal satu bahan"
                                                                              JIKA upahPerProduk kosong ATAU upahPerProduk < 0 ATAU overheadPerProduk kosong ATAU overheadPerProduk < 0 MAKA
                                                                                  KEMBALIKAN galat "Isi upah dan overhead dengan angka 0 atau lebih"
                                                                                    totalBahan ← 0
                                                                                      UNTUK SETIAP bahan DALAM daftar
                                                                                          JIKA bahan.biayaBahan bukan angka ATAU bahan.biayaBahan < 0 MAKA
                                                                                                KEMBALIKAN galat "Biaya bahan tidak valid: " + bahan.namaBahan
                                                                                                    totalBahan ← totalBahan + bahan.biayaBahan
                                                                                                      hpp ← totalBahan + upahPerProduk + overheadPerProduk
                                                                                                        KEMBALIKAN hpp
                                                                                                        ```

                                                                                                        **Kasus tepi**

                                                                                                        | ID | Kasus | Hasil yang diharapkan | Sumber aturan |
                                                                                                        |---|---|---|---|
                                                                                                        | K1 | Produk belum punya BAHAN sama sekali | Galat "Tambahkan minimal satu bahan"; HPP tidak dihitung | Pola P1: HPP harus lengkap, bukan perkiraan |
                                                                                                        | K2 | `overheadPerProduk` dikosongkan (bukan 0) | Galat "Isi upah dan overhead dengan angka 0 atau lebih" | Pola P2: overhead sering terlewat (N1 no 4, N2 no 3) |
                                                                                                        | K3 | `biayaBahan` bernilai -500 | Galat "Biaya bahan tidak valid: " diikuti nama bahan | Aturan input FW1 |

                                                                                                        ### FW2 · Harga jual dengan margin

                                                                                                        **Input:** `hpp` (angka, hasil FW1), `marginPersen` (angka).
                                                                                                        **Output:** `hargaJual` dan `untung` per produk (angka), atau pesan galat.

                                                                                                        **Flowchart**

                                                                                                        ```mermaid
                                                                                                        flowchart TD
                                                                                                            S(["Mulai"]) --> I["Baca hpp dan marginPersen"]
                                                                                                                I --> D1{"hpp kosong atau kurang dari sama dengan 0?"}
                                                                                                                    D1 -- "Ya" --> E1["Tampilkan galat: Hitung HPP dulu"]
                                                                                                                        E1 --> X(["Selesai"])
                                                                                                                            D1 -- "Tidak" --> D2{"marginPersen kosong atau kurang dari 0?"}
                                                                                                                                D2 -- "Ya" --> E2["Tampilkan galat: Isi margin dengan angka 0 atau lebih"]
                                                                                                                                    E2 --> X
                                                                                                                                        D2 -- "Tidak" --> H["untung ← hpp × marginPersen / 100"]
                                                                                                                                            H --> J["hargaJual ← hpp + untung"]
                                                                                                                                                J --> O["Tampilkan hargaJual dan untung"]
                                                                                                                                                    O --> X
                                                                                                                                                    ```

                                                                                                                                                    **Pseudocode**

                                                                                                                                                    ```text
                                                                                                                                                    HITUNG_HARGA_JUAL(hpp, marginPersen)
                                                                                                                                                      JIKA hpp kosong ATAU hpp <= 0 MAKA
                                                                                                                                                          KEMBALIKAN galat "Hitung HPP dulu"
                                                                                                                                                            JIKA marginPersen kosong ATAU marginPersen < 0 MAKA
                                                                                                                                                                KEMBALIKAN galat "Isi margin dengan angka 0 atau lebih"
                                                                                                                                                                  untung ← hpp * marginPersen / 100
                                                                                                                                                                    hargaJual ← hpp + untung
                                                                                                                                                                      KEMBALIKAN hargaJual, untung
                                                                                                                                                                      ```

                                                                                                                                                                      **Kasus tepi**

                                                                                                                                                                      | ID | Kasus | Hasil yang diharapkan | Sumber aturan |
                                                                                                                                                                      |---|---|---|---|
                                                                                                                                                                      | K4 | `marginPersen` = 0 | `hargaJual` = `hpp`, `untung` = 0 (valid, bukan galat) | Aturan input FW2 |
                                                                                                                                                                      | K5 | FW2 dijalankan sebelum HPP dihitung (`hpp` kosong) | Galat "Hitung HPP dulu" | FW2 bergantung pada hasil FW1 (P1) |

                                                                                                                                                                      ### Uji tangan: FW1

                                                                                                                                                                      Input yang dicoba: pouch batik dengan lima bahan, `upahPerProduk` = 15000, `overheadPerProduk` = 5000.

                                                                                                                                                                      | Langkah | `totalBahan` | `hpp` |
                                                                                                                                                                      |---|---|---|
                                                                                                                                                                      | Mulai | 0 | |
                                                                                                                                                                      | Kain katun, `biayaBahan` 12500 | 12500 | |
                                                                                                                                                                      | Malam, 3000 | 15500 | |
                                                                                                                                                                      | Pewarna, 2500 | 18000 | |
                                                                                                                                                                      | Benang, 1500 | 19500 | |
                                                                                                                                                                      | Resleting, 3500 | 23000 | |
                                                                                                                                                                      | `hpp` ← 23000 + 15000 + 5000 | 23000 | 43000 |

                                                                                                                                                                      Output: `hpp` = **Rp43.000**.