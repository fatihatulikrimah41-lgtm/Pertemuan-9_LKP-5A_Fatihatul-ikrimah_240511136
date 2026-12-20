# Pertemuan 9 (LKP 5A) — Aplikasi JavaFX "Halo, JavaFX!"

Proyek praktikum **Pertemuan 9: Konsep Event-Driven Programming & JavaFX (Lembar Kerja Praktikum 5A)** pada mata kuliah **Pemrograman Berbasis Platform**, Program Studi S1 Teknik Informatika, Fakultas Teknik, Universitas Muhammadiyah Cirebon.

---

## Identitas Mahasiswa
- **Nama:** Fatihatul Ikrimah
- **NIM:** 240511136
- **Kelas / Kelompok:** Individu / Mandiri (Kelas TI24D)
- **Dosen Pengampu:** Dr. Sugiyanto, M.Kom.
- **Materi Praktikum:** Pertemuan 9 / LKP 5A (Event-Driven Programming & JavaFX)

---

## Inventarisasi & Penjelasan Lengkap Folder `Pertemuan 9`

| No | Nama Berkas / Folder | Jenis | Fungsi & Penjelasan |
| :-: | :--- | :--- | :--- |
| 1 | `Eclipse Temurin JDK with Hotspot 21_21.0.13.102_Machine_X64_wix_en-US.msi` | Installer (.msi) | Installer resmi OpenJDK 21 LTS 64-bit dari Eclipse Adoptium untuk memasang `javac` dan runtime `JavaSE-21` (`C:\Program Files\Eclipse Adoptium\jdk-21.0.13.10002-hotspot`). *(Tidak diunggah ke Git karena ukuran >100 MB melebihi batas berkas tunggal GitHub.)* |
| 2 | `apache-maven-3.9.9-bin.zip` | Arsip Biner (.zip) | Distribusi Apache Maven 3.9.9 yang diekstrak ke `PATH` untuk mengelola dependensi JavaFX 21 & menjalankan `mvn clean javafx:run`. |
| 3 | `MODUL & LKP PEMROGRAMAN BASE PLATFORM-59-65.pdf` | Modul (.pdf) | Modul ajar & LKP 5A (halaman 59–65) berisi materi EDP, JavaFX, langkah kerja, skenario uji, dan rubrik penilaian 100 poin. |
| 4 | `XML.txt` | Teks (.txt) | Salinan mentah konfigurasi Maven `pom.xml` (36 baris) sebagai referensi proyek. |
| 5 | `java package com.umc;.txt` | Teks (.txt) | Salinan mentah kode sumber `MainApp.java` (59 baris) sebagai referensi implementasi. |
| 6 | `lpk-5a-javafx/` | Proyek Maven | Direktori proyek JavaFX utama berisi `pom.xml` dan `src/main/java/com/umc/MainApp.java` (folder hasil build `target/` diabaikan via `.gitignore`). |
| 7 | `Laporan_Praktikum_Pertemuan_9_LKP_5A.pdf` | Laporan (.pdf) | Laporan praktikum final sesuai template resmi UMC (Sampul, Kata Pengantar, Daftar Isi, BAB I–V, 4 screenshot, rubrik 100 poin, Daftar Pustaka). |

---

## Ringkasan Konsep & Arsitektur
Aplikasi desktop ini menerapkan paradigma **Event-Driven Programming (EDP)** dengan alur:

```text
User Action -> Event Source (Button) -> Event Object (ActionEvent) -> Event Handler (Lambda) -> Response (Label)
```

Hierarki GUI **JavaFX** pada `com.umc.MainApp`:
- **Stage:** Jendela utama bertajuk `"Halo JavaFX"`.
- **Scene:** Kontainer isi jendela berukuran `400 x 320` piksel.
- **Layout:** `VBox(12)` dengan `Insets(24)` dan perataan `Pos.CENTER`.
- **Nodes (5 elemen UI):** `Label judul` (`"Aplikasi Sapaan"`), `Label labelNama` (`"Masukkan nama Anda:"`), `TextField inputNama` (prompt `"Contoh: Budi"`), `Button tombolSapa` (`"Sapa!"`), dan `Label hasil`.

---

## Cara Menjalankan Proyek
```bash
cd lpk-5a-javafx
mvn clean javafx:run
```

---

## Skenario Pengujian & Rubrik LKP 5A (100 Poin)

| No | Skenario Uji | Masukan | Aksi | Keluaran yang Diharapkan |
| :-: | :--- | :--- | :--- | :--- |
| 1 | **Input Nama Valid** | `Fatihatul ikrimah` / `Budi` | Klik **Sapa!** | Teks biru (`#0066cc`, 16px): `"Halo, Fatihatul ikrimah! Selamat datang di JavaFX."` |
| 2 | **Validasi Input Kosong** | *(kosong / spasi)* | Klik **Sapa!** | Teks merah (`red`, 16px): `"Nama tidak boleh kosong!"` |

| Kriteria Penilaian | Bobot | Indikator | Implementasi |
| :--- | :-: | :--- | :--- |
| **Struktur JavaFX** | 30 | Stage-Scene-Node benar | `MainApp extends Application`, `Stage`, `Scene(root, 400, 320)`, 5 Node UI |
| **Layout VBox & styling** | 20 | Rapi & terpusat | `VBox(12)`, `Insets(24)`, `Pos.CENTER`, prompt text, inline CSS |
| **Event handler** | 30 | Tombol merespons benar | `tombolSapa.setOnAction(e -> { ... })` berbasis Lambda |
| **Validasi input** | 20 | Kosong & valid ditangani | `trim()` + `isEmpty()` memisahkan error merah dan sapaan biru |
