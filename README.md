# ValBot

WhatsApp Bot modular berbasis [@whiskeysockets/baileys](https://github.com/WhiskeySockets/Baileys), didesain untuk berjalan ringan di **Termux**. Dibangun dengan arsitektur plugin yang mudah dikembangkan, hot-reload otomatis, database JSON ringan, dan sistem AI via OpenRouter.

## ✨ Fitur Utama

- Banner startup ASCII + info status bot (versi, RAM, CPU, uptime, total plugin/command)
- Login via **Pairing Code** (tanpa scan QR), auto-reconnect, auto-restore session
- Mode **Self** (khusus owner) / **Public** (semua user)
- Sistem AI terintegrasi **OpenRouter** (model bebas diganti lewat `.env`)
- Plugin system: semua command otomatis ter-load dari folder `plugins/`, mendukung **hot-reload** tanpa restart
- Database JSON ringan (user, premium, owner, settings, group, statistik command)
- Sistem Premium dengan masa aktif otomatis kedaluwarsa
- Sistem Owner lengkap (broadcast, block/unblock, backup/restore, eval/exec, dll)
- Fitur Grup: tagall, hidetag, kick/add/promote/demote, welcome/goodbye, antilink, open/close grup
- Logging berwarna di terminal (sukses/error/warning/info + log tiap command)

## 📁 Struktur Folder

```
ValBot/
├── command/            # (reserved, alias eksekusi command tingkat rendah)
├── handler/             # messageHandler.js & commandHandler.js
├── events/              # event listener Baileys (welcome/goodbye, dst)
├── plugins/             # seluruh command bot, dikelompokkan per kategori
│   ├── main/ ai/ owner/ group/ premium/ settings/ tools/
│   └── downloader/ sticker/ games/ image/ converter/
├── lib/                 # logger, database, connection, pluginLoader, openrouter, helpers, banner
├── database/            # file JSON (auto-generated)
├── session/              # session WhatsApp (auto-generated, jangan di-share!)
├── media/                # aset menu (menu.jpg, menu.mp3) — opsional, bisa pakai URL
├── config.js
├── .env
├── package.json
└── index.js
```

## 🚀 Instalasi (Termux)

```bash
pkg update && pkg upgrade -y
pkg install nodejs-lts git -y
git clone <repo-kamu> ValBot
cd ValBot
npm install
```

> Jika `sharp` gagal build di Termux, jalankan `pkg install libvips` terlebih dahulu.

## ⚙️ Konfigurasi

Edit file `.env`:

```env
BOT_NAME=ValBot
PREFIX=.
OWNER_NUMBERS=628xxxxxxxxxx
BOT_MODE=public

OPENROUTER_API_KEY=       # isi API key OpenRouter kamu di sini
OPENROUTER_BASE_URL=https://openrouter.ai/api/v1/chat/completions
MODEL=openai/gpt-4o
SITE_URL=
SITE_NAME=ValBot

MENU_IMAGE=https://files.catbox.moe/ppyyru.png
MENU_AUDIO=https://files.catbox.moe/w86x7a.mp3
```

## ▶️ Menjalankan Bot

```bash
npm start
```

Saat pertama kali dijalankan, bot akan meminta nomor WhatsApp lalu menampilkan **Pairing Code**. Buka WhatsApp → *Perangkat Tertaut* → *Tautkan dengan nomor telepon* → masukkan kode tersebut.

Session akan otomatis tersimpan di folder `session/` sehingga tidak perlu pairing ulang setiap restart.

## 🧩 Menambahkan Command Baru

Buat file baru di dalam `plugins/<kategori>/namaCommand.js`:

```js
export default {
  command: "halo",
  alias: ["hi"],
  category: "main",     // menentukan grup command di .menu
  desc: "Contoh command sederhana",
  owner: false,          // true = khusus owner
  group: false,          // true = hanya bisa di grup
  admin: false,          // true = hanya admin grup / owner
  premium: false,        // true = khusus user premium
  execute: async ({ sock, from, msg, args, text, sender, isGroup, prefix }) => {
    await sock.sendMessage(from, { text: "Halo juga!" }, { quoted: msg });
  },
};
```

File otomatis termuat berkat **hot-reload** — tidak perlu restart bot.

## 👑 Command Owner (ringkasan)

`self` `public` `restart` `shutdown` `eval` `exec` `setppbot` `setbio` `setname` `addowner` `delowner` `block` `unblock` `broadcast` `clearchat` `backup` `restore` `reload` `addpremium` `delpremium` `addadmin` `deladmin`

## ⚠️ Catatan Keamanan

- `eval` dan `exec` memberi akses penuh ke sistem tempat bot berjalan — **hanya nomor di `OWNER_NUMBERS`** yang bisa memakainya. Jangan pernah membagikan nomor owner ke pihak tak terpercaya.
- Folder `session/` berisi kredensial WhatsApp kamu. **Jangan pernah** meng-commit atau membagikan folder ini.
- Plugin di `plugins/downloader/` masih berupa template — sambungkan ke API downloader pilihanmu sebelum dipakai produksi.

## 📌 TODO Selanjutnya

- Lengkapi plugin downloader (YouTube/TikTok/Instagram) dengan API pilihan
- Tambah lebih banyak mini-game di kategori `games/`
- Tambah command image generation AI (misal via OpenRouter image model) di kategori `image/`
