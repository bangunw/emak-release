# e-Mak

![e-Mak](emaksplash.jpeg)

e-Mak (Elektronik Manajemen Administrasi Kantor) adalah aplikasi asisten untuk pekerjaan surat di kantor. Aplikasi membaca surat masuk, memilahnya ke folder, dan membantu menindaklanjuti surat yang sama berulang.

e-Mak dibuat dari Jan untuk keperluan kampus. Ini bukan produk resmi Jan dan tidak didukung oleh Menlo Research.

## Unduh

[![Unduh rilis terbaru disini ](https://img.shields.io/badge/Unduh%20rilis%20terbaru-0284c7?style=for-the-badge)](https://github.com/bangunw/emak-release/releases/latest)

### Windows

Unduh berkas yang namanya berakhiran `_x64-setup.exe`, misalnya `e-Mak_0.8.13_x64-setup.exe`, lalu jalankan untuk memasang atau memperbarui e-Mak.

### Ubuntu desktop

Unduh berkas yang namanya berakhiran `_amd64.deb`, misalnya `e-Mak_0.8.13_amd64.deb`. Di folder unduhan:

```bash
sudo dpkg -i e-Mak_0.8.13_amd64.deb
sudo apt-get -f install
```

Perintah kedua memasang pustaka yang belum ada, seperti WebKit. Setelah itu e-Mak muncul di menu aplikasi. Ini aplikasi desktop berjendela, sama seperti di Windows. Pembaruan dari dalam aplikasi memakai berkas AppImage pada rilis yang sama.



## Perbandingan Agent

| Kebutuhan | e-Mak | Hermes | OpenClaw |
| --- | --- | --- | --- |
| Memilah dan menindak surat kampus sesuai jadwal, lalu ada jejak | Pekerjaan utamanya | Harus ditulis ulang sebagai skill | Harus ditulis ulang sebagai skill |
| Agen makin pintar setelah tugas yang sama berulang | Aturan tetap teks yang ditulis petugas | Kekuatan utamanya: skill dan ingatan dari pemakaian | Ada, lebih lemah dari Hermes |
| Perintah lewat WhatsApp atau Telegram | Lewat aplikasi desktop | Ada | Kekuatan utamanya: banyak saluran chat |
| Surat gagal tidak hilang dan tidak bercampur | Folder Gagal dan rekap satu baris per surat | Tergantung aturan yang ditulis sendiri | Tergantung aturan yang ditulis sendiri |
| Apa yang boleh dijalankan di komputer | Tool Google yang dibatasi | Shell di mesin, dengan persetujuan | Shell di mesin, sandbox mati secara bawaan |

