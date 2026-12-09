# Brand Guideline & Design System: iPhone Duo, Flip, dan Fold

> Usulan sistem visual untuk website lini ponsel lipat. Ini bukan panduan resmi Apple.
> Mockup: https://claude.ai/artifact/K693Xcv5xhK5TN9jaGKBiC

## 1. Referensi iPhone Duo

Berdasarkan situs dan siaran pers Apple (September 2026):

| Item | Spesifikasi |
|---|---|
| Layar dalam | 7.6″ Super Retina XDR, lipat |
| Layar luar | 5.4″ Super Retina XDR |
| Chip | A20 Pro |
| Kamera | 48MP Dual Fusion |
| Bahan | Rangka dan penutup engsel titanium grade 5 |
| Ketahanan | IP68 |
| Warna | Star White, Night Sky |
| Software | iOS 27 |

Untuk aplikasi native, rujuk Apple Human Interface Guidelines dan SDK terbaru. Tidak ditemukan design system khusus Duo di luar iOS 27, jadi sistem di bawah ini dibuat untuk kebutuhan website.

## 2. Prinsip merek

1. **Satu kanvas, dua layar.** Tata letak harus terasa utuh saat terbuka maupun tertutup.
2. **Engsel adalah elemen desain.** Jangan menaruh teks atau tombol utama di atasnya.
3. **Tenang dan presisi.** Banyak ruang kosong, sedikit warna, tipografi tegas.

## 3. Warna

| Token | Hex | Penggunaan |
|---|---|---|
| `--night-sky` | `#14161C` | Latar gelap, teks pada latar terang |
| `--ink` | `#0B0C10` | Latar halaman mode gelap |
| `--star-white` | `#EDEBE6` | Latar terang, kartu |
| `--titanium` | `#8A8D93` | Garis, border, elemen sekunder |
| `--hinge-blue` | `#1F55E0` | Aksen pada latar terang |
| `--hinge-blue-light` | `#7DA6FF` | Aksen dan tombol pada latar gelap |

Aturan kontras: teks minimal 4.5:1 (24 px ke atas minimal 3:1).

## 4. Tipografi

Font: **Inter** (fallback: `system-ui, sans-serif`).

| Gaya | Ukuran / tinggi baris | Berat |
|---|---|---|
| Display | 64 / 68 | 600 |
| H2 | 40 / 44 | 600 |
| H3 | 26 / 30 | 600 |
| Body | 18 / 28 | 400 |
| Caption | 13 / 18 | 400 |

## 5. Aturan per form factor

### Book fold: iPhone Duo
- Layar dalam 7.6″, layar luar 5.4″.
- Zona engsel 24 px bebas teks dan tombol.
- Terbuka: dua panel. Tertutup: satu kolom.
- Foto produk: pose terbuka sudut siku, setengah terbuka seperti buku, dan berdiri sendiri.

### Clamshell: Flip
- Bagi layar secara horizontal: konten di setengah atas, kontrol di setengah bawah (flex mode).
- Engsel horizontal 24 px.
- Tombol minimal 48 px.
- Foto produk: sudut 45–110°.

### Tablet fold: Fold
- Tata letak master-detail dengan engsel vertikal, panel kiri 40% dan kanan 60%.
- Hindari tombol utama di atas engsel.
- Foto produk: pose tegak seperti buku dan mode tenda.

## 6. Komponen

| Komponen | Aturan |
|---|---|
| Tombol utama | Tinggi 48 px, radius penuh, latar `--hinge-blue-light` pada mode gelap |
| Tombol sekunder | Tinggi 48 px, border 1 px `--titanium`, latar transparan |
| Kartu | Radius 20–24 px, padding 24–28 px |
| Target sentuh | Minimal 44 px |
| Jarak antar blok | Kelipatan 8 px |

## 7. Breakpoint

Perangkat lipat berpindah lebar secara tiba-tiba, jadi gabungkan breakpoint lebar dengan deteksi engsel. Lebar pasti di perangkat bisa berbeda, jadi uji di perangkat atau emulator.

| Nama | Lebar min. | Konteks |
|---|---|---|
| `cover` | 360 px | Layar luar Duo (5.4″), Flip tertutup |
| `flip` | 412 px | Flip terbuka |
| `fold` | 600 px | Fold terbuka, Duo terbuka |
| `duo` | 840 px | Dua panel lebar |
| `lg` | 1024 px | Laptop |
| `xl` | 1280 px | Desktop |

### CSS murni

```css
/* Cover hingga Flip */
@media (max-width: 599px) { .layout { grid-template-columns: 1fr; } }

/* Fold / Duo terbuka */
@media (min-width: 600px) and (max-width: 1023px) {
  .layout { grid-template-columns: 2fr 3fr; }
}

/* Desktop */
@media (min-width: 1024px) { .layout { max-width: 1280px; } }

/* Engsel vertikal (book) */
@media (horizontal-viewport-segments: 2) {
  .layout {
    grid-template-columns:
      env(viewport-segment-width 0 0)
      env(viewport-segment-width 1 0);
  }
}

/* Engsel horizontal (flip) */
@media (vertical-viewport-segments: 2) {
  .top { height: env(viewport-segment-height 0 0); }
}
```

Catatan: dukungan `viewport-segments` masih terbatas di beberapa browser. Selalu siapkan fallback berbasis lebar.

### Tailwind CSS (`tailwind.config.js`)

```js
module.exports = {
  theme: {
    screens: {
      cover: '360px',
      flip: '412px',
      fold: '600px',
      duo: '840px',
      lg: '1024px',
      xl: '1280px',
    },
  },
};
```

Pemakaian: `class="grid grid-cols-1 fold:grid-cols-[2fr_3fr]"`.

### Bootstrap 5 (SCSS)

```scss
$grid-breakpoints: (
  xs: 0,
  cover: 360px,
  fold: 600px,
  duo: 840px,
  lg: 1024px,
  xl: 1280px
);
```

### React (hook sederhana)

```jsx
import { useEffect, useState } from "react";

export function useSegments() {
  const [dual, setDual] = useState(false);
  useEffect(() => {
    const mq = window.matchMedia("(horizontal-viewport-segments: 2)");
    const on = () => setDual(mq.matches);
    on();
    mq.addEventListener("change", on);
    return () => mq.removeEventListener("change", on);
  }, []);
  return dual;
}
```

## 8. Daftar periksa implementasi

- [ ] Uji di lebar 360, 412, 600, 840, 1024, dan 1280 px.
- [ ] Tidak ada teks atau tombol utama di zona engsel.
- [ ] Tata letak tidak patah saat perangkat dilipat atau dibuka (resize dinamis).
- [ ] Target sentuh minimal 44 px, kontras teks minimal 4.5:1.
- [ ] Fallback tersedia bila `viewport-segments` tidak didukung.
