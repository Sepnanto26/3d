# 3d - Sabira V7: Realism Physics (Interaktif 3D Partikel)

![Badge - Three.js](https://img.shields.io/badge/3D%20Engine-Three.js-blue?style=for-the-badge&logo=threedotjs)
![Badge - Hand Tracking](https://img.shields.io/badge/Control-MediaPipe%20Hands-brightgreen?style=for-for-the-badge&logo=google)
![Badge - Performa](https://img.shields.io/badge/Performance-60FPS%20Optimized-red?style=for-the-badge)

## 🌟 Tentang Proyek

**Sabira V7 - Realism Physics** adalah sebuah demonstrasi interaktif yang mengubah gerakan tangan Anda menjadi visualisasi **20.000 partikel 3D** yang dinamis dan organik di *browser*.

Proyek ini menggunakan **MediaPipe Hands** untuk mendeteksi berbagai gestur tangan secara *real-time* dan **Three.js** untuk me-render puluhan ribu partikel dengan efek fisika (percepatan unik) dan *glow* yang realistis.

### Fitur Utama

* **Demo Live:** [Coba Sekarang di Sini!](https://sepnanto26.github.io/3d/)
* **Real-Time Hand Tracking:** Kontrol penuh menggunakan *webcam* Anda.
* **Fisika Realisme:** Setiap partikel memiliki kecepatan (*speed*) dan *offset* unik, menciptakan efek "seret" (drag) dan gerakan yang terasa organik, bukan gerakan kaku.
* **Glow Effect:** Menggunakan `THREE.AdditiveBlending` untuk menciptakan cahaya kosmik yang lembut dan bercahaya.
* **Multiple Mode (Gestur):** Bentuk partikel berubah instan berdasarkan gestur tangan Anda.

## ✋ Cara Menggunakan (Live Demo)

Proyek ini adalah halaman web tunggal dan **tidak memerlukan instalasi server** karena semua *library* (Three.js dan MediaPipe) dimuat dari CDN.

1.  **Akses Demo:** Kunjungi tautan live demo: **[https://sepnanto26.github.io/3d/](https://sepnanto26.github.io/3d/)**
2.  **Izinkan Kamera:** Saat *browser* meminta izin, **izinkan akses ke *webcam*** Anda.
3.  **Mulai Berinteraksi:** Letakkan tangan Anda di depan kamera dan coba gestur di bawah. Partikel akan langsung merespons gerakan tangan Anda.

## 🕹️ Gestur dan Mode Interaksi

Proyek ini mengenali empat gestur utama untuk mengubah tampilan partikel:

| Gestur | Mode Partikel | Efek Visual | Status UI |
| :--- | :--- | :--- | :--- |
| 🖐 **Tangan Terbuka** (1 Tangan) | **COSMIC / REAL DUST** | Awan partikel tersebar dan mengikuti posisi tangan Anda dengan efek *drag* fisika yang lembut. | `✨ REAL DUST` |
| ✊ **Tinju Tertutup** (1 Tangan) | **SPHERE** | Partikel menyatu membentuk bola padat yang berotasi cepat. | `👊 BOLA PADAT` |
| 🫰 **"Saranghaeyo"** (Jempol + Telunjuk bertemu) | **LOVE_SABIRA** | Partikel bertransformasi membentuk gabungan bentuk **Hati (💖)** dan teks **SABIRA** yang berdenyut lembut. | `💖 SABIRA` |
| 👐 **Dua Tangan Terdeteksi** | **FLOWER** | Partikel menyatu membentuk struktur 3D menyerupai bunga. | `🌸 BUNGA MEKAR` |

---

## 👨‍💻 Penulis

Proyek ini dikembangkan oleh:

**Sepnanto Muresta Saputra**
* **GitHub:** [@Sepnanto26](https://github.com/Sepnanto26)
