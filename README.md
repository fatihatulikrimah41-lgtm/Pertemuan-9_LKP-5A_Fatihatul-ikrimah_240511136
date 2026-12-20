# Pertemuan 9 (LKP 5A) — Aplikasi JavaFX "Halo, JavaFX!"

Proyek praktikum **Pertemuan 9: Konsep Event-Driven Programming & JavaFX (Lembar Kerja Praktikum 5A)** pada mata kuliah **Pemrograman Berbasis Platform**, Program Studi S1 Teknik Informatika, Fakultas Teknik, Universitas Muhammadiyah Cirebon.

## Identitas Mahasiswa
- **Nama:** Fatihatul Ikrimah
- **NIM:** 240511136
- **Kelas:** TI24D (Individu / Mandiri)
- **Dosen Pengampu:** Dr. Sugiyanto, M.Kom.

## Spesifikasi Proyek
- **GroupId:** `com.umc`
- **ArtifactId:** `lpk-5a-javafx`
- **Main Class:** `com.umc.MainApp`
- **Java Version:** Eclipse Temurin OpenJDK 21 (`JavaSE-21`)
- **Build System:** Apache Maven 3.9.9
- **Dependensi & Plugin:** `org.openjfx:javafx-controls:21` & `org.openjfx:javafx-maven-plugin:0.0.8`

## Struktur Proyek
```text
lpk-5a-javafx/
├── pom.xml
└── src/
    └── main/
        └── java/
            └── com/
                └── umc/
                    └── MainApp.java
```

## Cara Menjalankan
```bash
cd lpk-5a-javafx
mvn clean javafx:run
```

## Skenario Pengujian
1. **Validasi Input Kosong:** Kosongkan kolom input lalu klik tombol **Sapa!** → menampilkan pesan merah `"Nama tidak boleh kosong!"`.
2. **Input Nama Valid:** Masukkan nama (misalnya `Fatihatul ikrimah` atau `Budi`) lalu klik tombol **Sapa!** → menampilkan sapaan biru `"Halo, <nama>! Selamat datang di JavaFX."`.
