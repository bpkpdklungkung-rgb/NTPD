PANDUAN PERBAIKAN HAK AKSES SISTEM REKAM PERMOHONAN UPDATE NTPD

ISI PAKET
- Sistem_Rekam_Update_NTPD_index.html : tampilan aplikasi
- Sistem_Rekam_Update_NTPD_code.gs    : backend Google Apps Script

PERBAIKAN
1. Role diverifikasi oleh Google Apps Script melalui token sesi.
2. Role tidak lagi dipercaya dari localStorage/browser.
3. Admin dapat menggunakan menu Kelola, mengubah status/catatan, dan upload dokumen.
4. Operator dapat melihat dashboard serta menggunakan Cetak dan Unduh, tetapi tidak dapat melakukan perubahan.
5. Backend menolak updateStatus, updateNote, dan uploadFile jika token bukan milik admin.
6. Kolom akun dideteksi dari judul kolom (Username, Password, Role/Hak Akses/Level). Susunan A/B/C tetap didukung sebagai fallback.

FORMAT SHEET "Admin"
Baris pertama wajib judul kolom, contoh:
A1 Username | B1 Password | C1 Role
A2 admin     | B2 [password] | C2 admin
A3 operator  | B3 [password] | C3 operator

Nilai Role harus tepat admin atau operator (huruf kecil). Jangan tertukar.
Jika judul kolom berbeda, gunakan judul Username, Password, Role atau Hak Akses.

CARA PEMASANGAN
1. Buka project Google Apps Script yang dipakai aplikasi.
2. Ganti seluruh isi file Code.gs dengan isi Sistem_Rekam_Update_NTPD_code.gs.
3. Pastikan SHEET_ID, SHEET_DATA, SHEET_ADMIN, dan DRIVE_FOLDER_ID sesuai konfigurasi Anda.
4. Simpan project.
5. Deploy > Manage deployments > Edit (ikon pensil) > pilih New version > Deploy.
6. Pertahankan URL Web App yang sama jika deployment diperbarui. Jika URL berubah, ganti API_URL pada file HTML.
7. Perbarui file HTML pada hosting/lokasi aplikasi yang digunakan.
8. Logout, lalu login ulang dengan akun admin dan operator agar token sesi baru dibuat.

PENTING
- Hak akses admin/operator berlaku di backend; menyembunyikan tombol saja tidak dianggap sebagai keamanan.
- Token sesi berlaku 6 jam. Setelah perubahan role, logout dan login kembali.
- Pastikan akses folder Drive dan file dokumen sesuai kebijakan perlindungan data instansi.
- Jangan membagikan password akun melalui dokumen publik.
