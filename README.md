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

## Ringkasan Konsep & Arsitektur
Aplikasi desktop ini menerapkan paradigma **Event-Driven Programming (EDP)** dengan alur:

```text
User Action -> Event Source (Button) -> Event Object (ActionEvent) -> Event Handler (Lambda) -> Response (Label)
```

Hierarki GUI **JavaFX** yang diterapkan pada `com.umc.MainApp`:
- **Stage:** Jendela utama bertajuk `"Halo JavaFX"`.
- **Scene:** Kontainer isi jendela berukuran `400 x 320` piksel.
- **Layout:** `VBox(12)` dengan `Insets(24)` dan perataan `Pos.CENTER`.
- **Nodes (5 elemen UI):**
  1. `Label judul` (`"Aplikasi Sapaan"`, `-fx-font-size: 20px; -fx-font-weight: bold;`)
  2. `Label labelNama` (`"Masukkan nama Anda:"`)
  3. `TextField inputNama` (prompt text `"Contoh: Budi"`)
  4. `Button tombolSapa` (`"Sapa!"`)
  5. `Label hasil` (menampilkan pesan validasi merah atau sapaan biru `#0066cc`)

---

## Lingkungan Pengembangan & Prasyarat Instalasi
Perangkat lunak yang digunakan pada lingkungan praktikum lokal (Windows 11 64-bit, VS Code):
1. **Eclipse Temurin OpenJDK 21 (`JavaSE-21`)** — diinstal dari `Eclipse Temurin JDK with Hotspot 21_21.0.13.102_Machine_X64_wix_en-US.msi` ke `C:\Program Files\Eclipse Adoptium\jdk-21.0.13.10002-hotspot`.
2. **Apache Maven `3.9.9`** — diekstrak dari `apache-maven-3.9.9-bin.zip` dan ditambahkan ke environment variable `PATH`.
3. **Dependensi & Plugin Maven (`pom.xml`):**
   - `org.openjfx:javafx-controls:21`
   - `org.openjfx:javafx-maven-plugin:0.0.8` (`mainClass: com.umc.MainApp`)

*(Catatan: Berkas installer `.msi` dan `.zip` serta folder hasil kompilasi `target/` tidak diunggah ke repositori Git sesuai praktik standar manajemen kode sumber.)*

---

## Struktur Repositori
```text
Pertemuan-9_LKP-5A_Fatihatul-ikrimah_240511136/
├── .gitignore
├── README.md
└── lpk-5a-javafx/
    ├── pom.xml
    └── src/
        └── main/
            └── java/
                └── com/
                    └── umc/
                        └── MainApp.java
```

---

## Penjelasan Implementasi Kode
- **`lpk-5a-javafx/pom.xml`:** Mengatur proyek Maven `com.umc:lpk-5a-javafx`, encoding `UTF-8`, target kompilasi **Java 21**, dependensi `javafx-controls:21`, serta `javafx-maven-plugin:0.0.8` dengan `mainClass` mengarah ke `com.umc.MainApp`.
- **`lpk-5a-javafx/src/main/java/com/umc/MainApp.java`:** Mewarisi `javafx.application.Application`, membangun lima komponen UI dalam `VBox(12)` terpusat, dan menghubungkan tombol `Sapa!` dengan *Lambda Expression* `tombolSapa.setOnAction(e -> { ... })`. Validasi memakai `inputNama.getText().trim().isEmpty()` sehingga masukan kosong maupun spasi saja tetap ditolak dengan pesan merah.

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
