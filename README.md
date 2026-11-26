<div align="center">

# 🔬 SimulAR HPLC

**Aplikasi Augmented Reality (AR) berbasis Android untuk visualisasi interaktif dan simulasi prosedur laboratorium kimia instrumen *High Performance Liquid Chromatography* (HPLC).**

[![Unity](https://img.shields.io/badge/Unity-2022.3_LTS-000000?logo=unity&logoColor=white)](https://unity.com/)
[![Vuforia Engine](https://img.shields.io/badge/Vuforia_Engine-11.4-4285F4?logo=augmentedreality&logoColor=white)](https://developer.vuforia.com/)
[![C#](https://img.shields.io/badge/C%23-.NET_Mono-239120?logo=csharp&logoColor=white)](Assets/)
[![Blender](https://img.shields.io/badge/Blender-4.x_3D_Modeling-F5792A?logo=blender&logoColor=white)](https://www.blender.org/)
[![Android](https://img.shields.io/badge/Platform-Android_API_26%2B-3DDC84?logo=android&logoColor=white)](ProjectSettings/)
[![UNIKOM](https://img.shields.io/badge/Skripsi-Teknik_Informatika_UNIKOM-002D62)](https://unikom.ac.id/)

[Tentang](#tentang) · [Fitur Utama](#fitur-utama) · [Tangkapan Layar](#tangkapan-layar) · [Alur Simulasi](#alur-simulasi) · [Teknologi](#teknologi) · [Instalasi & Build](#instalasi--build) · [Target Marker AR](#target-marker-ar) · [Publikasi](#publikasi-akademik)

</div>

---

## Tentang

Instrumen laboratorium kimia **High Performance Liquid Chromatography (HPLC)** merupakan perangkat analisis berteknologi tinggi yang memiliki nilai pengadaan ratusan juta rupiah serta memerlukan pelarut kimia berisiko tinggi. Karena keterbatasan unit fisik dan tingginya risiko kerusakan alat, mahasiswa dan praktikan sering kali memiliki jam terbang praktik yang sangat terbatas.

**SimulAR HPLC** hadir sebagai media pembelajaran mandiri berbasis **Augmented Reality (AR)** pada platform Android. Dengan mengarahkan kamera ponsel pintar ke kartu penanda fisik (*image target*), instrumen HPLC lengkap diproyeksikan dalam bentuk 3D realistis berukuran skala nyata (*1:1 scale*). Mahasiswa dapat membedah setiap modul komponen, mengaktifkan **Mode X-Ray** untuk melihat aliran pelarut di dalam pipa internal, serta melatih tahapan prosedur operasional laboratorium secara aman tanpa risiko bahaya fisik.

---

## Fitur Utama

| Modul | Deskripsi & Kemampuan Teknis |
| :--- | :--- |
| **Marker-Based AR Tracking** | Pelacakan penanda visual berakurasi tinggi menggunakan Vuforia Engine dengan stabilitas posisi model 3D tanpa getaran (*anti-jittering*). |
| **Mode X-Ray & Alur Fluida** | Visualisasi transparan yang memperlihatkan sirkulasi eluen, fase gerak (*mobile phase*), dan pemisahan senyawa kimia di dalam kolom kromatografi. |
| **Simulasi Prosedural Interaktif** | Panduan langkah demi langkah pengoperasian HPLC: persiapan eluen, *purging* pompa tekanan tinggi, injeksi sampel via syringe, hingga deteksi puncak kromatogram. |
| **Inspeksi Komponen Mandiri** | Eksplorasi 360° komponen utama: *Solvent Reservoir*, *Degasser*, *High-Pressure Pump*, *Autosampler/Manual Injector*, *Column Oven*, dan *UV-Vis Detector*. |
| **Optimasi Model 3D Low-Poly** | Seluruh aset 3D dirancang dan ditata di Blender dengan topologi *low-poly* bersih serta *baked texture* untuk menjamin performa stabil 60 FPS pada smartphone kelas menengah (*mid-range*). |
| **Audio & HUD Interaktif** | Efek suara mekanis mesin realistis, narasi audio panduan, dan antarmuka sentuh intuitif berbasis Unity Canvas UI. |

---

## Tangkapan Layar

<div align="center">

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/hplc-ar-view.png" alt="Deteksi Marker dan Tampilan 3D HPLC"><br><sub><b>Visualisasi AR 3D</b> — Proyeksi instrumen HPLC di atas marker fisik dengan pencahayaan dinamis</sub></td>
    <td width="50%"><img src="docs/screenshots/hplc-xray.png" alt="Mode X-Ray Sirkulasi Internal"><br><sub><b>Mode X-Ray</b> — Inspeksi transparan alur sirkulasi pipa kapiler dan pompa tekanan tinggi</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/hplc-component.png" alt="Bedah Komponen Kolom Kromatografi"><br><sub><b>Inspeksi Modul</b> — Penjelasan fungsi kolom kromatografi, detektor, dan injektor sampel</sub></td>
    <td><img src="docs/screenshots/hplc-simulation.png" alt="Simulasi Prosedur Injeksi"><br><sub><b>Simulasi Operasional</b> — Tahapan pembersihan (*purge*) dan injeksi analit kimia</sub></td>
  </tr>
</table>

<sub><i>Catatan: Diuji coba secara langsung pada perangkat Android (Xiaomi, Samsung, & Google Pixel) dengan latency kamera ultra-rendah.</i></sub>

</div>

---

## Alur Simulasi

```mermaid
flowchart TD
    App["Mulai Aplikasi SimulAR HPLC"] --> Perm["Izin Kamera Smartphone"]
    Perm --> Scan["Pindai Kartu Target (Marker AR)"]
    Scan -->|"Deteksi Vuforia"| Render["Proyeksi Model 3D HPLC (Unity 60 FPS)"]
    
    Render --> ModeSelect{"Pilih Menu Interaksi"}
    
    ModeSelect -->|"Mode Eksplorasi"| PartInspect["Sentuh Komponen -> Tampilkan Detail & Fungsi"]
    ModeSelect -->|"Mode X-Ray"| Translucent["Shader Transparan + Animasi Partikel Fluida"]
    ModeSelect -->|"Mode Praktikum"| StepSim["Simulasi Prosedur 5 Tahap Operasional"]
    
    StepSim --> Step1["1. Purging Pompa & Eluen"]
    Step1 --> Step2["2. Pengaturan Laju Alir (Flow Rate)"]
    Step2 --> Step3["3. Injeksi Sampel Mikro"]
    Step3 --> Step4["4. Pemisahan Senyawa di Kolom"]
    Step4 --> Step5["5. Pembacaan Kromatogram di Detektor"]
```

---

## Teknologi

| Komponen | Pustaka / Alat | Keterangan |
| :--- | :--- | :--- |
| **Game Engine** | Unity 2022.3 LTS | Runtime grafis, logika fisika, audio, dan antarmuka aplikasi |
| **Augmented Reality** | Vuforia Engine SDK 11.4 | Target tracking citra 2D, pemetaan ruang, dan manajemen memori AR |
| **Bahasa Pemrograman** | C# (.NET Framework / Mono) | Arsitektur skrip modular (State Machine, Event Driven, Object Pooling) |
| **3D Modeling & UV** | Blender 4.x | Pemodelan presisi instrumen HPLC, *baking normal maps*, & optimasi *draw calls* |
| **Build Target** | Android SDK (min API 26 / Android 8.0 Oreo) | Format file eksekusi `.apk` dan `.aab` (ARM64 & ARMv7) |

---

## Instalasi & Build

### Membuka Proyek di Unity Editor
1. Pasang **Unity Hub** dan unduh **Unity Editor versi `2022.3.x LTS`** dengan modul **Android Build Support** (termasuk Android SDK & NDK Tools).
2. Clone repository ini:
   ```powershell
   git clone https://github.com/farrelalghani/simular-hplc.git
   ```
3. Buka **Unity Hub** $\rightarrow$ klik **Add** $\rightarrow$ pilih folder `simular-hplc`.
4. Buka scene utama di: `Assets/Scenes/MainSimulation.unity`.

### Kompilasi ke Android (.APK)
1. Pada menu bar Unity, pilih **File $\rightarrow$ Build Settings...**
2. Ubah platform ke **Android** lalu klik **Switch Platform**.
3. Pastikan lisensi Vuforia App Key telah terkonfigurasi di `Project Settings $\rightarrow$ Vuforia Configuration`.
4. Hubungkan smartphone Android Anda via kabel USB (aktifkan *USB Debugging*), lalu klik **Build and Run**.

---

## Target Marker AR

Untuk memunculkan objek 3D di dalam aplikasi, unduh dan cetak kartu target penanda AR berikut pada kertas ukuran A4 atau A5:

📄 **[Unduh Berkas Marker AR (PDF)](docs/markers/hplc-marker-target.pdf)**  
*(Atau arahkan kamera ponsel ke gambar marker yang tampil di layar monitor Anda).*

---

## Publikasi Akademik

Proyek ini merupakan karya Tugas Akhir (Skripsi) untuk meraih gelar Sarjana Komputer (S.Kom):

* **Judul Penelitian**: *Penerapan Augmented Reality Sebagai Media Simulasi Interaktif Pengoperasian Instrumen High Performance Liquid Chromatography (HPLC)*
* **Penyusun**: **Farrel Muhammad Alghani, S.Kom.** (NIM: 10120150)
* **Program Studi**: Teknik Informatika, Fakultas Teknik dan Ilmu Komputer
* **Institusi**: Universitas Komputer Indonesia (UNIKOM), Bandung
* **Tahun Sidang**: 2024 / 2025

---

<div align="center">
<sub>Dikembangkan sebagai kontribusi riset rekayasa perangkat lunak untuk digitalisasi laboratorium sains di Indonesia.</sub>
</div>
