PUBLISH DENGAN GITHUB PAGES

File yang wajib diunggah ke root repository:
1. index.html
2. accurate_journal_voucher_openapi.yaml

Langkah:
1. Buat repository GitHub baru bernama accurate-journal-voucher-docs.
2. Atur repository menjadi Public.
3. Upload kedua file di atas ke root (folder utama) repository.
4. Buka Settings > Pages.
5. Pada Build and deployment, pilih Deploy from a branch.
6. Pilih Branch: main dan Folder: /(root), lalu Save.
7. Setelah proses deployment selesai, buka URL:
   https://USERNAME.github.io/accurate-journal-voucher-docs/
   Ganti USERNAME dengan username GitHub pemilik repository.

CATATAN:
- Karena repository bersifat public, file YAML juga bisa dibaca dan diunduh siapa saja.
- Jangan unggah API key, access token, session ID aktif, password, atau data pelanggan.
- Bila nama repository diubah, URL GitHub Pages juga akan berubah.
