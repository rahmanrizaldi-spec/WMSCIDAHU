WMS CIDAHU PWA - PETUNJUK PEMASANGAN

Upload seluruh isi folder ini ke ROOT repository GitHub WMSCIDAHU (branch main).
File yang harus ada di root:
- index.html
- manifest.json
- service-worker.js
- icon-192.png
- icon-512.png

Jangan hapus atau ganti:
- desktop-cidahu.webp
- mobile-cidahu.webp

Setelah commit:
1. Pastikan GitHub Pages tetap aktif dari branch main / root.
2. Buka https://rahmanrizaldi-spec.github.io/WMSCIDAHU/
3. Android Chrome: menu ⋮ > Install app / Add to Home screen.
4. iPhone: tombol Share > Add to Home Screen.

Catatan:
- Desain landing page, gambar, posisi tombol, dan URL Google Apps Script dipertahankan.
- PWA ini memasang portal GitHub sebagai ikon aplikasi.
- Tombol WMS tetap membuka URL Google Apps Script yang sudah ada.
- Service worker hanya cache shell portal dan gambar lokal; tidak meng-cache transaksi Google Apps Script.
- Setelah file diganti, tutup portal lama dan buka ulang. Jika masih memakai versi lama, hapus data situs/cache browser atau tunggu pembaruan service worker.
