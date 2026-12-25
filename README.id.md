[English](README.md) · **Bahasa Indonesia**

# Chatbot Harbor Dental

![Halaman chatbot dengan penjelasan empat langkah](docs/cover.jpg)

Chatbot layanan pelanggan yang hanya menjawab dari informasi milik bisnis itu sendiri dan menampilkan sumber setiap jawaban. Bisa bahasa Inggris dan Indonesia. Harbor Dental Care adalah klinik fiktif untuk demo ini.

**[Coba demonya](https://harislabs.site/chatbot/)**

> **Hanya pratinjau.** Ini proyek pribadi, jadi kode sumbernya tidak dibagikan.

## Contoh

![Dua pertanyaan, satu bahasa Inggris dan satu bahasa Indonesia, dijawab beserta sumbernya](docs/conversation.jpg)

## Cara kerja

1. Pengunjung bertanya di halaman.
2. Server mencari bagian informasi klinik yang cocok.
3. Llama 3.3 70B di Cloudflare Workers AI menulis jawaban singkat hanya dari bagian itu.
4. Jawaban dikirim bersama judul bagian yang dipakai.

## Batas dan privasi

- Setiap pengunjung bisa mengirim 12 pesan per 10 menit.
- Pemakaian AI dibatasi per hari. Kalau batasnya habis atau AI gagal, bot membalas dengan informasi klinik yang paling dekat.
- Pesan tidak pernah dicatat atau disimpan. Yang disimpan hanya hitungan harian.
- Bot tidak meminta data pribadi, dan booking hanya simulasi.

**Dibuat dengan** Python (hanya pustaka bawaan), JavaScript, nginx, dan Cloudflare Workers AI
