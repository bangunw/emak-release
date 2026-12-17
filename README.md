# e-Mak

![e-Mak](emaksplash.jpeg)

e-Mak (Elektronik Manajemen Administrasi Kantor) adalah aplikasi asisten untuk pekerjaan surat di kantor. Aplikasi membaca surat masuk, memilahnya ke folder, dan membantu menindaklanjuti surat yang sama berulang.

e-Mak dibuat dari Jan untuk keperluan kampus. Ini bukan produk resmi Jan dan tidak didukung oleh Menlo Research.

## Unduh

[![Unduh rilis terbaru disini ](https://img.shields.io/badge/Unduh%20rilis%20terbaru-0284c7?style=for-the-badge)](https://github.com/bangunw/emak-release/releases/latest)

### Windows

Unduh berkas yang namanya berakhiran `_x64-setup.exe`, misalnya `e-Mak_0.8.13_x64-setup.exe`, lalu jalankan untuk memasang atau memperbarui e-Mak.

### Ubuntu desktop

Unduh berkas yang namanya berakhiran `_amd64.AppImage`, misalnya `e-Mak_0.8.13_amd64.AppImage`. AppImage membawa pustaka aplikasinya sendiri, jadi tidak perlu memasang paket e-Mak. Pasang dulu satu paket tambahan, yaitu FUSE 2:

```bash
sudo apt install libfuse2t64   # Ubuntu 24.04
sudo apt install libfuse2      # Ubuntu 22.04
```

Lalu di folder unduhan:

```bash
chmod +x e-Mak_0.8.13_amd64.AppImage
./e-Mak_0.8.13_amd64.AppImage
```

Tanpa FUSE, AppImage tetap bisa dijalankan dengan `./e-Mak_0.8.13_amd64.AppImage --appimage-extract-and-run`.

Untuk model lokal di GPU, sistem perlu driver Vulkan: `sudo apt install mesa-vulkan-drivers` untuk Intel dan AMD, atau driver NVIDIA. Model lewat API tidak membutuhkannya.

Ini aplikasi desktop berjendela, sama seperti di Windows, jadi butuh layar grafis. Pembaruan berikutnya datang dari dalam aplikasi.



## Perbandingan Agent

| Kebutuhan | e-Mak | Hermes | OpenClaw |
| --- | --- | --- | --- |
| Memilah dan menindak surat kampus sesuai jadwal, lalu ada jejak | Pekerjaan utamanya | Harus ditulis ulang sebagai skill | Harus ditulis ulang sebagai skill |
| Agen makin pintar setelah tugas yang sama berulang | Aturan tetap teks yang ditulis petugas | Kekuatan utamanya: skill dan ingatan dari pemakaian | Ada, lebih lemah dari Hermes |
| Perintah lewat WhatsApp atau Telegram | Lewat aplikasi desktop | Ada | Kekuatan utamanya: banyak saluran chat |
| Surat gagal tidak hilang dan tidak bercampur | Folder Gagal dan rekap satu baris per surat | Tergantung aturan yang ditulis sendiri | Tergantung aturan yang ditulis sendiri |
| Apa yang boleh dijalankan di komputer | Tool Google yang dibatasi | Shell di mesin, dengan persetujuan | Shell di mesin, sandbox mati secara bawaan |

