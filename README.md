# SIMONAS — Sistem Penomoran Surat (v2.0)

Sekretariat Bakorwil III Malang · Google Sheets + Apps Script + halaman form HP (GitHub Pages)

## Isi paket

| Berkas | Letak | Tindakan saat memperbarui dari v1.9 |
|---|---|---|
| `Code.gs` | Apps Script | **Ganti seluruh isi** |
| `QR.gs` | Apps Script | **Berkas baru** (Script) — pembuat kode QR untuk tanda bukti |
| `Form.html` | Apps Script | **Ganti seluruh isi** |
| `Klasifikasi.gs`, `Tombol.gs`, `Banner.html` | Apps Script | Tidak berubah (biarkan) |
| `index.html` | GitHub (repo `nomor-surat`) | **Ganti** — halaman form HP |

## Yang baru di v2.0

- **Nama aplikasi SIMONAS** (menu `📨 SIMONAS`, judul form, BERANDA, email).
- **Nomor Sertifikat**: jenis `SERT – Sertifikat` (tab `SERTIFIKAT`, folder `Sertifikat`).
- **Daftar Peserta (SPT) / Penerima (Sertifikat)**: diisi satu nama per baris, tersimpan di kolom `PESERTA / PENERIMA`, ikut tercetak di tanda bukti.
- **Tanda bukti permintaan nomor (PDF)**: dibuat otomatis setiap permintaan, disimpan di Drive, link-nya di kolom `TANDA BUKTI`. Di form ada tombol *Unduh tanda bukti* dan *Buka link tanda bukti*. QR di dalamnya membuka halaman unggah scan untuk nomor tersebut.
- **Tanpa perkiraan nomor**: form tidak lagi menampilkan nomor sebelum permintaan dikirim (fungsi pratinjau dihapus dari server).
- **Nomor batal terkunci**: tidak bisa diunggahi scan, status BATAL tidak bisa diubah kembali (dikembalikan otomatis), tanda bukti diberi cap *DIBATALKAN*, dan nomor yang pernah terbit tidak pernah diberikan lagi walaupun barisnya terhapus (dipulihkan otomatis dari LOG).
- **Folder Drive**: `SIMONAS › tahun › jenis surat` (mis. `SIMONAS › 2026 › Surat Keluar`) berisi scan unggahan dan tanda bukti. Menu `📁 Rapikan folder Drive ke struktur SIMONAS` memindahkan berkas versi lama.
- **Lebih cepat**: data MASTER (± 3.000 kode klasifikasi, jenis, bidang, setelan) disimpan di cache 10 menit dan dibersihkan otomatis saat MASTER diubah.

## Langkah singkat

1. Apps Script: ganti `Code.gs` dan `Form.html`, tambah `QR.gs`, simpan.
2. (Disarankan) Apps Script › **Layanan +** › **Drive API** › Tambahkan — agar link tanda bukti tetap sama saat nomor dibatalkan.
3. Muat ulang spreadsheet › menu `📨 SIMONAS` › `🔄 Perbarui struktur & beranda`.
4. Menu `📨 SIMONAS` › `📁 Rapikan folder Drive ke struktur SIMONAS`.
5. Deploy › Manage deployments › Edit › Version: **New version** › Deploy (link tetap).
6. Ganti `index.html` di GitHub.
7. Pastikan MASTER › `LINK_FORM_HP` berisi alamat halaman GitHub (dipakai QR tanda bukti).

Panduan lengkap: `Panduan-Pemasangan-SIMONAS-v2.0.docx`.
