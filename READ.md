# Sabira V7 - Realism Physics (Interaktif 3D Partikel)

![Badge - Three.js](https://img.shields.io/badge/3D%20Engine-Three.js-blue?style=for-the-badge&logo=threedotjs)
![Badge - Hand Tracking](https://img.shields.io/badge/Control-MediaPipe%20Hands-brightgreen?style=for-the-badge&logo=google)
![Badge - Bahasa](https://img.shields.io/badge/Language-HTML%2FJS-yellow?style=for-the-badge&logo=javascript)

## 🌟 Tentang Proyek

**Sabira V7 - Realism Physics** adalah sebuah demonstrasi interaktif yang mengubah gerakan tangan Anda menjadi visualisasi 3D partikel yang dinamis dan fotorealistik di *browser*. Proyek ini menggunakan **MediaPipe Hands** untuk mendeteksi gestur tangan secara *real-time* dan **Three.js** untuk me-render puluhan ribu partikel dengan efek fisika (percepatan unik) dan *glow* yang realistis.

### Fitur Utama

* **Real-Time Hand Tracking:** Kontrol penuh menggunakan *webcam* Anda.
* **Fisika Realisme:** Setiap partikel memiliki kecepatan (*speed*) dan *offset* unik, menciptakan efek "seret" (drag) dan gerakan yang organik.
* **Glow Effect:** Menggunakan `THREE.AdditiveBlending` dan tekstur *glow* yang dihasilkan secara dinamis, menciptakan efek cahaya kosmik yang lembut.
* **Multiple Mode (Gestur):** Bentuk partikel berubah instan berdasarkan gestur tangan Anda.

## 🖐 Cara Menggunakan (Live Demo)

Proyek ini adalah halaman web tunggal dan **tidak memerlukan instalasi server** karena semua *library* (Three.js dan MediaPipe) dimuat dari CDN.

1.  **Clone Repository:** Unduh atau *clone* repositori ini ke komputer Anda.
2.  **Buka File:** Buka *file* `index.html` langsung di *browser* modern Anda (Chrome, Firefox, Edge).
3.  **Izinkan Kamera:** Saat diminta, izinkan akses ke *webcam* Anda.
4.  **Mulai Berinteraksi:** Letakkan tangan Anda di depan kamera dan coba gestur di bawah.

## ✋ Gestur dan Mode Interaksi

Proyek ini mengenali empat gestur utama untuk mengubah tampilan partikel:

| Gestur | Mode Partikel | Efek Visual | Status UI |
| :--- | :--- | :--- | :--- |
| 🖐 **Tangan Terbuka** (1 Tangan) | **COSMIC / REAL DUST** | Awan partikel yang tersebar dan mengikuti posisi tangan Anda dengan efek *drag* fisika yang lembut. | `✨ REAL DUST` |
| ✊ **Tinju Tertutup** (1 Tangan) | **SPHERE** | Partikel menyatu membentuk bola padat yang berotasi cepat. | `👊 BOLA PADAT` |
| 🫰 **"Saranghaeyo"** (Jempol + Telunjuk bertemu) | **LOVE_SABIRA** | Partikel bertransformasi membentuk gabungan bentuk **Hati (💖)** dan teks **SABIRA** yang berdenyut lembut. | `💖 SABIRA` |
| 👐 **Dua Tangan Terdeteksi** | **FLOWER** | Partikel menyatu membentuk struktur 3D menyerupai bunga. | `🌸 BUNGA MEKAR` |

## ⚙️ Detail Teknis

Kode ini ditulis dalam HTML dan JavaScript murni, memanfaatkan:

* **MediaPipe Hands:** Digunakan untuk mendapatkan koordinat 21 *landmark* tangan dari *webcam* dan mendeteksi gestur (misalnya, kondisi jari tertutup/terbuka untuk menentukan Tinju).
* **Three.js `Points`:** Digunakan untuk merender **20,000** partikel (didefinisikan oleh `PARTICLE_COUNT`).
* **Lerp Physics (`pos += (tx - pos) * speed`):** Mekanisme kunci untuk mencapai gerakan "realistis." Setiap partikel bergerak ke posisi target (`tx`, `ty`, `tz`) dengan kecepatan (`speed`) unik yang menciptakan efek *lag* dan *overshoot* yang terasa organik, bukan gerakan kaku.
