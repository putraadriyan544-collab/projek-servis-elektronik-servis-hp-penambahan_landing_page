---
name: "HidayahService"
description: "Sistem desain bersih, modern, dan terpercaya untuk layanan perbaikan smartphone HidayahService dengan palet biru royal, aksen terakota, dan tipografi Inter."
---

## Overview

**HidayahService** adalah layanan perbaikan smartphone yang mengedepankan kepercayaan, transparansi proses, dan kejelasan informasi. Antarmuka dirancang dengan pendekatan **Corporate / Modern** yang bersih, banyak ruang kosong (whitespace), dan hierarki visual yang mudah dipindai baik pada desktop 1440px maupun perangkat mobile.

Pengguna datang untuk memastikan perangkat mereka ditangani oleh teknisi berpengalaman, melacak status servis secara cepat, serta menghubungi tim melalui WhatsApp tanpa hambatan.

## Colors

Palet warna menggunakan biru royal (`#0037B0`) sebagai warna utama yang memancarkan profesionalisme dan keandalan, dipadukan dengan biru slate (`#4D5B94`) sebagai warna sekunder serta cokelat terakota (`#7F2500`) sebagai aksen kecil pada lencana dan tombol sekunder. Permukaan utama menggunakan abu-abu sejuk yang sangat terang (`#F8FAFC`) agar kartu putih (`#FFFFFF`) tampil menonjol secara alami.

- **Primary (`#0037B0`):** Warna identitas utama untuk hero, tombol utama, ikon unggulan, dan tautan aktif.
- **Secondary (`#4D5B94`):** Warna pendukung untuk elemen sekunder, serta varian sangat gelap (`#04164D`) untuk footer.
- **Tertiary (`#7F2500`):** Aksen hangat untuk lencana kecil, highlight, dan tombol "kembali ke atas".
- **Surface (`#F8FAFC`) & Card (`#FFFFFF`):** Latar halaman bersih dengan kartu putih yang memberi kontras lembut.

```yaml
colors:
  primary: "#0037B0"
  on-primary: "#FFFFFF"
  primary-deep: "#002681"
  primary-container: "#DCE1FF"
  on-primary-container: "#001551"
  secondary: "#4D5B94"
  on-secondary: "#FFFFFF"
  secondary-dark: "#04164D"
  on-secondary-dark: "#FFFFFF"
  secondary-container: "#DDE1FF"
  on-secondary-container: "#04164D"
  tertiary: "#7F2500"
  on-tertiary: "#FFFFFF"
  tertiary-container: "#FFDBD0"
  on-tertiary-container: "#390C00"
  surface: "#F8FAFC"
  on-surface: "#181B27"
  surface-card: "#FFFFFF"
  on-surface-card: "#181B27"
  surface-variant: "#EFF1F3"
  on-surface-variant: "#444654"
  outline: "#747685"
  outline-variant: "#E0E1F2"
  whatsapp: "#006E2D"
  on-whatsapp: "#FFFFFF"
  success: "#006E2D"
  on-success: "#FFFFFF"
  success-container: "#C5FFC8"
  on-success-container: "#002109"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  error-container: "#FFDAD6"
  on-error-container: "#410002"
```

## Typography

Seluruh antarmuka menggunakan keluarga huruf **Inter** untuk keterbacaan optimal di layar desktop maupun ponsel. Judul dan label aksi menggunakan ketebalan **700** (bold) agar tegas dan mudah dipindai, sedangkan teks isi menggunakan ketebalan **400** (regular) yang nyaman dibaca.

```yaml
typography:
  display-lg:
    fontFamily: "Inter"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 56px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Inter"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Inter"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.2px
  headline-md:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.2px
  headline-sm:
    fontFamily: "Inter"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 16px
    letterSpacing: 0.3px
```

## Layout & Spacing

Tata letak menggunakan **Fixed-Max-Width Grid** pada desktop (`max-w-7xl` dalam kanvas 1440px) dan **Fluid Grid** 1 kolom pada mobile (`390px`), dengan banyak ruang kosong antar-bagian agar setiap section terasa lapang dan terstruktur. Skala jarak berbasis kelipatan 4px/8px menjaga keselarasan konsisten antara padding internal kartu dan jarak antar-elemen.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 24px
```

## Elevation & Depth

Hierarki visual dibangun melalui kontras permukaan (`#F8FAFC` vs kartu `#FFFFFF`), garis tepi halus (`outline-variant`), dan bayangan tipis yang menyebar lembut (`shadow-sm` hingga `shadow-md`) tanpa efek berat atau berlebihan. Kartu kontak menggunakan garis aksen biru di sisi kiri untuk penekanan informasi lokasi.

## Shapes

Sudut membulat yang ramah namun tetap profesional: kartu menggunakan radius `12px` (`md`) hingga `16px` (`lg`), tombol dan kolom input menggunakan `12px` (`md`), sedangkan tombol melayang WhatsApp dan lencana menggunakan bentuk kapsul penuh (`full`).

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Animasi bersifat cepat, fungsional, dan halus. Transisi hover tombol, pembukaan accordion FAQ, dan perpindahan gulir halus (smooth scroll) antar-section menjaga responsivitas tanpa gerakan dekoratif yang mengganggu.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Nada bicara:** Ramah, profesional, jelas, dan jujur. Bahasa Indonesia yang natural dan mudah dipahami pelanggan umum.
- **Kapitalisasi:** Title Case untuk judul section, nama layanan, dan tombol utama; Sentence case untuk deskripsi, jawaban FAQ, dan pesan status.
- **Label aksi:** Gunakan kata kerja yang jelas (`Cek`, `Lihat Layanan`, `Konsultasi via WhatsApp`, `Lihat FAQ Lainnya`).
- **Status Cek Servis:** Tampilkan hanya kode servis dan tahap pengerjaan, serta contoh pesan error `"Kode service tidak ditemukan"` secara jelas.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Accordion** → `@components/accordion.html` — `accordion-single`, `accordion-group`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
