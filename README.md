# Reactions Webcam (efek reaksi ala iPhone)

Aplikasi webcam real-time yang memunculkan 8 efek reaksi (hujan, hati, laser disko,
kembang api, balon, konfeti, jempol atas/bawah). Tubuh kamu dipisahkan dari latar
(*person segmentation*), jadi laser dan kembang api tampil **di belakang badan**,
sedangkan hujan, hati, dan konfeti tampil di depan.

Efek dipicu dengan **gestur tangan** (lihat tabel di bawah) atau tombol 1–8.

## Instalasi (Windows)

MediaPipe belum mendukung Python 3.14, jadi pakai Python 3.12:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Model MediaPipe (`selfie_segmenter_landscape.tflite`, dll.) diunduh otomatis ke `models/`
saat pertama kali dijalankan.

## Menjalankan

```powershell
.\.venv\Scripts\python.exe main.py
```

Daftar kamera dicetak di terminal saat start. Secara default dipilih kamera pertama yang
bukan "OBS Virtual Camera". Opsi:

- `--camera iriun` (pilih berdasarkan sebagian nama) atau `--camera 1` (berdasarkan nomor)
- `--width 1920 --height 1080`, `--no-mirror`, `--no-seg`, `--no-gestures`, `--people 1`
- `--fps 30`: laju render. Efek tetap mulus di laju ini walaupun kamera (mis. Iriun lewat Wi-Fi)
  mengirim frame lebih lambat.
- `--mjpg` untuk webcam USB biasa (lebih cepat). Jangan dipakai untuk kamera virtual seperti
  Iriun/OBS: gambarnya jadi rusak.

## Gestur

Tahan gestur sampai progress bar di bawah layar penuh.

| Gestur | Efek | Ditahan |
| --- | --- | --- |
| 👎👎 dua jempol ke bawah | Stormy Rain | 0,5 s |
| 🫶 hati dua tangan (ujung telunjuk bertemu di atas, ujung jempol di bawah) | Love | 0,5 s |
| 🤘🤘 dua tangan rock | Laser Light Show | 0,5 s |
| 👍👍 dua jempol ke atas | Fireworks | 0,5 s |
| ✌️ satu tangan peace | Balloons | 0,75 s |
| ✌️✌️ dua tangan peace | Confetti | 0,5 s |
| 👍 satu jempol ke atas | Like (muncul di samping tangan) | 0,75 s |
| 👎 satu jempol ke bawah | Dislike | 0,75 s |

- Gestur satu tangan ditahan sedikit lebih lama, jadi saat mengangkat tangan kedua untuk
  gestur dua tangan, efek satu tangan tidak keburu muncul.
- Gestur yang terus ditahan hanya memicu sekali; turunkan tangan untuk memicu lagi.
- Tiap efek punya cooldown 2,5 detik. Atur di `trigger.py` (`hold`, `hold_single`, `cooldown`).
- Klasifikasi memakai geometri landmark yang dinormalisasi dengan ukuran telapak, jadi tidak
  tergantung jarak ke kamera. Ambang batasnya ada di `gestures.py`.

### Dua orang

Secara default sampai 4 tangan dilacak, jadi dua orang bisa bergestur bersamaan:

- Dua tangan dianggap milik satu orang kalau ukurannya mirip, jaraknya wajar, dan model tidak
  yakin keduanya tangan di sisi yang sama (`same_person` di `gestures.py`).
- Hati dan jempol muncul di dekat tangan masing-masing, dengan cooldown per orang.
- Efek layar penuh (hujan, laser, dll.) berlaku untuk seluruh layar.
- Ini perkiraan geometri, bukan pengenalan orang. Kalau berdempetan, tangan bisa salah
  dipasangkan; beri sedikit jarak.
- `--people 1` mengembalikan mode satu orang (dua tangan apa pun dianggap sepasang).

## Tombol

| Tombol | Fungsi |
| --- | --- |
| `1` | Stormy Rain |
| `2` | Love / Hearts |
| `3` | Laser Light Show |
| `4` | Fireworks |
| `5` | Balloons |
| `6` | Confetti |
| `7` | Like (jempol atas) |
| `8` | Dislike (jempol bawah) |
| `d` | Mode debug (FPS, efek aktif, thumbnail mask, kerangka tangan + nama pose) |
| `s` | Segmentasi ON/OFF |
| `r` | Mulai/berhenti merekam ke `recordings/*.mp4` (tanpa HUD) |
| `q` / `ESC` | Keluar |

## Preview tanpa webcam

Untuk menyetel tampilan efek tanpa berpose di depan kamera:

```powershell
.\.venv\Scripts\python.exe tools\preview.py
```

Hasilnya: satu gambar 2×2 per efek di `preview_out/` dan waktu render per frame di terminal.
Pakai `--only lasers` untuk satu efek, `--times 0.3,1,2,3` untuk memilih detik cuplikan.

## Struktur

```
main.py            loop webcam (thread kamera + thread segmentasi), keyboard, HUD, perekaman
gestures.py        HandLandmarker (thread sendiri) + klasifikasi pose dari geometri jari
trigger.py         state machine hold-to-trigger, cooldown, latch
compositor.py      grade -> efek belakang -> orang (mask halus + rim light) -> efek depan
segmentation.py    MediaPipe ImageSegmenter + smoothing temporal + feathering
models.py          unduh model otomatis
effects/
  core.py          siklus hidup efek, easing, bloom/glow, sprite cache, noise
  sprites.py       sprite 3D prosedural (hati, balon, gelembung jempol)
  rain.py  hearts.py  lasers.py  fireworks.py  balloons.py  confetti.py  thumbs.py
tools/preview.py   preview offline + benchmark
```

## Cara efek dibuat halus

- Semua gerakan dihitung dengan waktu nyata (`dt`), jadi kecepatan efek sama walau FPS turun.
- Tiap efek punya kurva intensitas (fade-in → tahan → fade-out); color grade ikut kurva ini.
- Laser, kembang api, kilau jempol memakai additive blending + bloom dua tingkat.
- Sprite (hati, balon, jempol) digambar sekali dengan shading 3D, lalu di-cache per ukuran/sudut.
- Mask segmentasi diproses di ¼ resolusi, dihaluskan antar-frame, lalu di-upscale (tepi lembut, tidak berkedip).
- Semua buffer full-resolution dialokasikan sekali; alokasi ulang tiap frame adalah biaya terbesar di 720p.

## Performa

- Mirror + segmentasi jalan di thread sendiri, deteksi tangan di thread lain; loop render tidak
  menunggu keduanya.
- Saat 2 atau lebih efek berat aktif bersamaan, jumlah partikelnya dikurangi
  (`EffectManager.BUDGET` di `effects/__init__.py`). Satu efek tetap tampil penuh.
- OpenCV dibatasi 4 thread; semua efek dihitung di CPU (GPU tidak dipakai).
- Baris `[perf]` di terminal: kalau `camera` jauh di bawah 25 fps, penyebabnya sumber kamera
  (mis. Iriun), bukan efeknya.

Untuk mengubah tampilan, setel konstanta di atas tiap file efek (durasi, jumlah partikel,
palet warna, kecepatan) lalu cek dengan `tools/preview.py`.
