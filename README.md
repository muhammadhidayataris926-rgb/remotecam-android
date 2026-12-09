# RemoteCam Android

Versi awal panel uji kamera dan mikrofon berbasis browser.

## Menjalankan
1. Aktifkan GitHub Pages untuk branch utama, folder root, atau gunakan hosting HTTPS.
2. Buka alamat situs dari Android.
3. Tekan **Izinkan & mulai**, lalu setujui izin kamera dan mikrofon.
4. Tekan **Hentikan** untuk mematikan seluruh track.

## Batasan privasi dan teknis
- Browser hanya dapat mengakses kamera/mikrofon setelah interaksi pengguna dan izin eksplisit.
- Halaman ini hanya menampilkan pratinjau dan indikator suara lokal; belum mengirim audio/video ke perangkat lain.
- Akses kamera/mikrofon memerlukan secure context (HTTPS atau localhost).
- Streaming jarak jauh memerlukan WebRTC, autentikasi, signaling, dan aturan akses server yang aman. Jangan pernah menaruh kredensial privat atau service-account key di kode frontend.
