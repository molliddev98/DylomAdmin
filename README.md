# DylomAdmin

**Admin commands gratis untuk Roblox.** Kotak command dengan autocomplete, panel admin, efek hukuman lengkap dengan sound, ban untuk pemain offline, dan semuanya bisa diatur tanpa menyentuh script.

> DylomAdmin **gratis untuk semua** dan akan tetap gratis.

**Versi terbaru:** v2.9.4 · 91 command · PC & HP

---

## Daftar isi
- [Fitur](#fitur)
- [Cara pasang](#cara-pasang)
- [Struktur folder](#struktur-folder)
- [Pengaturan](#pengaturan)
- [Rank & admin](#rank--admin)
- [Cara memakai](#cara-memakai)
- [Daftar command](#daftar-command)
- [Panel admin](#panel-admin)
- [Membuat command sendiri (Addons)](#membuat-command-sendiri-addons)
- [Cara update](#cara-update)
- [Keamanan](#keamanan)
- [Masalah umum](#masalah-umum)
- [Kredit](#kredit)

---

## Fitur

- **Kotak command + autocomplete.** Ketik `fre` lalu muncul saran `freeze <pemain>`. Tekan **Tab** di PC atau ketuk saran di HP. Nama pemain cukup ditulis sebagian.
- **Panel admin (`;panel`)** dengan tab **Akses** (beri/cabut rank), **Banned** (daftar & unban, ban pemain offline), **Role**, **Assets**, **Detect** (anti-exploit), dan **Tema**. Bagian bawah panel menampilkan **Ping, Region, Versi, Memory, FPS, Error & Warn**.
- **Detect (anti-exploit):** server memantau **fly** dari pemain yang tidak punya rank: berjalan di udara lebih dari **20 detik** tanpa `;fly`. Jumppad dan animasi map tidak terdeteksi. Pemain mencurigakan tampil **merah** lengkap dengan score dan tombol **Kick / Ban**, dan staf online langsung mendapat notifikasi. Pemain ber-rank tidak dipantau.
- **8 tema warna gradient:** Silver, Royal Gold, Velvet Rose, Ice Blue, Emerald, Amethyst, Crimson, Sunset. Dipilih di panel dan tersimpan per akun admin.
- **Semua jendela & tombol bisa digeser**, dan ukurannya menyesuaikan HP / tablet.
- **Efek hukuman dengan sound:** freeze (balok es), jail (penjara jatuh dari langit), smite (petir), nuke, rocket, dan rope (**rantai**, termasuk tergantung saat terbang).
- **Ban lengkap:** permanen, sementara (menit), atau hanya di server ini. Bisa untuk pemain **offline**. Memakai **Ban API resmi Roblox** dan ikut mem-ban akun alt.
- **Restart server** (`;restart`): semua pemain otomatis pindah ke server baru, bersama-sama.
- **Fly & noclip** untuk PC dan HP.
- **Bring / tp rapi** dalam formasi baris, tetap tertata walau 30+ pemain dan saat admin sedang terbang.
- **Clone avatar** dari username (online maupun offline) yang berjalan mengikutimu (tembus, tidak bisa ditabrak), **spectate** dengan tombol **Keluar** di layar, dan **ESP** untuk melihat badan pemain tembus tembok dari jarak sejauh apa pun.
- **Hide overhead:** sembunyikan semua UI di atas kepala pemain dari sistem apa pun.
- **Hitung mundur (`;timer`)** untuk semua pemain, lengkap dengan sound.
- **Pesan pribadi (`;pm`)** yang tetap tampil sampai pemain menutupnya.
- **Efek seru:** api (efek baru, warna bisa diubah), cahaya, asap, neon, es, gepeng, ukuran badan & kepala besar, ForceField, plus **disco** dan **musik** satu server.
- **Voting (`;vote`)** dengan hasil berupa grafik, **terminal** untuk menjalankan command, dan **`;viewguis`** untuk melihat GUI pemain.
- **Panel FPS** (Ping, FPS, Render) yang bisa digeser.
- **Pemain biasa juga bisa** memakai `;fps`, `;rejoin`, `;help`, `;cmds`, dan `;admins`.
- **Pengaturan lewat Properties.** Tidak ada script yang perlu diubah, jadi tidak ada risiko salah ketik yang membuat admin error.
- **Addons:** tambahkan command buatanmu sendiri tanpa mengubah mesin.
- **Notifikasi versi baru** untuk Owner.

---

## Cara pasang

1. Unduh **`DylomAdmin.rbxm`** dari halaman [Releases](../../releases).
2. Buka game-mu di Roblox Studio, lalu **drag** file tersebut ke jendela Studio.
3. Pindahkan folder **`DylomAdmin`** ke **ServerScriptService**.
4. **Publish** game-mu.

Selesai. Pembuat game otomatis menjadi **Owner**.

> **Agar ban & rank permanen bisa dites di Studio:**
> Home → **Game Settings** → **Security** → aktifkan **Enable Studio Access to API Services**.

Beberapa fitur hanya berjalan di game yang sudah dipublish (tidak di Studio): `;rejoin`, `;restart`, dan Ban API Roblox.

---

## Struktur folder

```
DylomAdmin
├─ README                    ← panduan singkat di dalam Studio
├─ Config  [Configuration]   ← SEMUA yang boleh kamu ubah ada di sini
│   ├─ (Attributes)          prefix, tombol, ban, batas speed/jump, radius nuke, dll
│   ├─ Settings              daftar: urutan rank, admin, grup, tombol khusus
│   ├─ Addons                command buatanmu sendiri (lihat _ContohAddon)
│   ├─ Assets                tool milikmu untuk ;give & tab Assets (lihat catatan di bawah)
│   └─ Effects               model & sound efek (Freeze, Jail, Rocket, Fire, Sounds)
└─ Loader  [Script]          ← mesin DylomAdmin, tidak perlu diubah
    └─ Core
        ├─ Server/           Util, Settings, Network, Ranks, Data, Process, Lists, Chat, Players, Update
        ├─ Commands/         Moderasi, Teleport, Karakter, Efek, Alat, Utilitas, Hukuman, Timer, Clone, Overhead, Detect
        └─ DylomAdminGui     GUI + script client
```

**Aturannya sederhana:** semua yang ingin kamu ubah ada di **`Config`**. Saat update, cukup ganti folder **`Loader`**.

> **Tentang `Config/Assets`:** DylomAdmin tidak menyertakan tool bawaan. Taruh tool milikmu sendiri di folder ini, misalnya **Building Tools (F3X)** dari Creator Store, supaya bisa diberikan lewat `;give` atau tombol **Ambil** di `;panel`.

---

## Pengaturan

### Pengaturan sederhana (Attributes)

Klik **`DylomAdmin` → `Config`**, lalu ubah di panel **Properties → Attributes**.

| Atribut | Bawaan | Keterangan |
|---|---|---|
| `Prefix` | `;` | Awalan command (maks. 3 karakter, tanpa spasi) |
| `CommandBarKey` | `Quote` | Tombol keyboard untuk membuka kotak command (nama `KeyCode`, `Quote` = tombol `'`) |
| `ButtonMobile` | `true` | Tampilkan tombol `;` di HP / tablet |
| `ButtonPC` | `false` | Tampilkan tombol `;` di PC |
| `ButtonMobileSize` | `48` | Ukuran tombol di HP (24–120) |
| `ButtonPCSize` | `40` | Ukuran tombol di PC (24–120) |
| `ButtonMinRank` | `Mod` | Rank minimal untuk melihat tombol `;` |
| `PanelRank` | `Mod` | Rank minimal untuk membuka `;panel` * |
| `UseRobloxBanAPI` | `true` | Pakai Ban API resmi Roblox untuk `;ban` / `;tban` |
| `BanAltAccounts` | `true` | Ikut mem-ban akun alt yang terdeteksi Roblox |
| `DefaultFlySpeed` | `60` | Kecepatan `;fly` kalau angka tidak diisi (5–500) |
| `MaxWalkSpeed` | `500` | Batas `;speed` |
| `MaxJumpPower` | `500` | Batas `;jump` |
| `NukeRadius` | `60` | Radius `;nuke` dalam stud (5–500) |
| `FireScale` | `0.5` | Ukuran efek `;fire` (0.1–3) |
| `MaxLogs` | `300` | Jumlah log command yang disimpan per server |
| `CheckUpdates` | `true` | Beri tahu Owner kalau ada versi baru |
| `BanStoreName` | `DylomAdmin_Bans_v1` | Nama DataStore ban * |
| `RankStoreName` | `DylomAdmin_Ranks_v1` | Nama DataStore rank permanen * |

Perubahan saat game berjalan **langsung berlaku**, kecuali yang bertanda * (perlu restart server).
Isian yang tidak valid ditolak dengan peringatan di Output, dan admin tetap memakai nilai lama.

> ⚠️ Jangan mengganti `BanStoreName` / `RankStoreName` setelah game ramai. Data ban & rank lama tidak akan terbaca.

### Pengaturan daftar (`Config/Settings`)

Buka script **`Config/Settings`** untuk mengatur admin, grup, dan tombol khusus.

```lua
-- Rank tetap per pemain. Kunci: UserId (angka) atau Username.
Users = {
	[12345678] = "Admin",
	["NamaPemain"] = "Mod",
},

-- Rank otomatis dari grup Roblox. Id = 0 berarti tidak dipakai.
Group = {
	Id = 1234567,
	Ranks = {
		[255] = "Owner",
		[200] = "Admin",
		[100] = "Mod",
	},
},

-- Tombol ";" di layar, diatur manual per pemain
CommandButton = {
	ShowButton = { 12345678, "username" }, -- selalu tampilkan (walau tidak punya akses)
	HideButton = { "username" },           -- selalu sembunyikan (walau admin)
},
```

---

## Rank & admin

| Rank | Level | Keterangan |
|---|---|---|
| Player | 0 | Semua pemain |
| Mod | 2 | Moderasi & efek dasar |
| Admin | 3 | Ban, nuke, give, pengumuman |
| SuperAdmin | 4 | Beri rank, restart & shutdown server |
| Developer | 6 | Setara Owner (untuk developer map) |
| Owner | 6 | Pembuat game (otomatis) |

- Angka makin besar berarti rank makin tinggi. Kamu **tidak bisa** memakai command ke pemain yang rank-nya **sama atau lebih tinggi**.
- Rank bisa berasal dari: **pembuat game**, **`Config/Settings` → Users**, **grup Roblox**, **`;prank`** (permanen), atau **`;rank`** (sementara, hanya di server ini).
- **Developer** sengaja dibuat setara Owner, tapi tetap tampil dengan namanya sendiri.
- Jangan mengubah angka rank yang sudah dipakai, karena rank permanen disimpan sebagai angka.

---

## Cara memakai

### Membuka kotak command
- **PC:** tekan tombol **`'`** (bisa diubah lewat `CommandBarKey`).
- **HP:** ketuk tombol **`;`** di layar (tampil untuk rank `ButtonMinRank` ke atas).
- **Chat:** ketik langsung, misalnya `;fly me`. Pesan command tidak terlihat oleh pemain lain.

### Autocomplete
- Ketik sebagian nama command, lalu tekan **Tab** (PC) atau **ketuk saran** (HP).
- Argumen berikutnya muncul samar sebagai petunjuk, contoh: `freeze <pemain>`.
- **Panah atas/bawah** untuk memilih saran lain.

### Menulis target pemain
| Tulisan | Artinya |
|---|---|
| `me` | Dirimu sendiri |
| `all` atau `*` | Semua pemain |
| `others` | Semua kecuali kamu |
| `random` | Satu pemain acak |
| `admins` / `nonadmins` | Semua admin / semua non-admin |
| `andi` | Pemain yang username / display name-nya diawali "andi" |
| `@andi123` | Username persis |
| `andi,budi` | Beberapa pemain sekaligus |

Kalau nama sebagian cocok dengan **lebih dari satu** pemain, command ditolak dan kamu diminta mengetik lebih lengkap. Ini mencegah salah sasaran.

---

## Daftar command

`<...>` wajib diisi, `[...]` boleh dikosongkan. Rank yang lebih tinggi bisa memakai semua command di bawahnya.

### Player (semua pemain)
| Command | Keterangan |
|---|---|
| `;cmds` | Daftar command yang bisa kamu pakai (alias `commands`) |
| `;admins` | Admin yang sedang online (alias `staff`) |
| `;fps` | Panel Ping, FPS & Render, bisa digeser (alias `ping`, `stats`) |
| `;help [pesan]` | Panggil admin; admin mendapat notif dengan tombol **TELEPORT** (alias `tolong`) |
| `;rejoin` | Keluar lalu masuk lagi ke server yang sama (alias `rj`) |

### Mod
| Command | Keterangan |
|---|---|
| `;fly [pemain] [kecepatan]` / `;unfly` | Terbang. PC: **E** terbang/berhenti, **Space** naik, **Ctrl/Q** turun. HP: lompat 2x |
| `;noclip [pemain]` / `;clip` | Tembus dinding / normal lagi |
| `;speed <pemain> <angka>` | Kecepatan jalan (normal 16) (alias `ws`, `walkspeed`) |
| `;jump <pemain> <angka>` | Kekuatan lompat (normal 50) (alias `jp`, `jumppower`) |
| `;god [pemain]` / `;ungod` | Kebal / normal lagi |
| `;health <pemain> [angka]` / `;unhealth` | Tanpa angka = darah kebal, dengan angka = atur darah maksimal (1 sampai 1.000.000), contoh `;health me 500` (alias `hp`) |
| `;forcefield [pemain]` / `;unforcefield` | Pasang / lepas ForceField (alias `ff`, `unff`) |
| `;heal [pemain]` | Pulihkan darah penuh |
| `;kill <pemain>` | Bunuh karakter |
| `;invisible [pemain]` / `;visible` | Tidak terlihat / terlihat lagi (alias `invis`, `vis`) |
| `;refresh [pemain]` | Muncul ulang di posisi yang sama (alias `ref`) |
| `;respawn [pemain]` | Muncul ulang di titik spawn (alias `re`) |
| `;hat <pemain> <asset id>` / `;unhat` | Pakaikan aksesoris katalog, contoh `;hat me 48474313` (alias `acc`) |
| `;size <pemain> <angka>` / `;unsize` | Ubah ukuran karakter, 1 = normal (0.2 sampai 10), contoh `;size me 2` (alias `scale`) |
| `;bighead <pemain> [angka]` / `;unbighead` | Perbesar kepala, bawaan 2x (0.5 sampai 5), contoh `;bighead andi 3` (alias `head`) |
| `;to <pemain>` | Pindah ke posisi pemain (alias `goto`) |
| `;bring <pemain>` | Bawa pemain ke posisimu |
| `;tp <pemain> <pemain>` | Pindahkan pemain ke pemain lain, contoh `;tp all me` |
| `;clone <username> [jumlah]` / `;unclone [all/username]` | Clone avatar username (online/offline) yang mengikutimu, tembus & tanpa nama di atas kepala. Maks. 5 sekali & 20 per server, contoh `;clone Szeenva 2` |
| `;spectate <pemain>` / `;unspectate` | Tonton kamera pemain, juga yang posisinya jauh (StreamingEnabled). Keluar lewat tombol **Keluar** di layar (alias `spec`, `view`) |
| `;esp [pemain]` / `;unesp` | Garis tepi + nama & jarak pemain tembus tembok sejauh apa pun, hanya terlihat olehmu. Tanpa nama = semua pemain (alias `outline`, `highlight`) |
| `;hideoverhead [pemain]` / `;showoverhead` | Sembunyikan / tampilkan semua UI di atas kepala & nama. Tanpa nama = dirimu sendiri (alias `hideoh`, `showoh`) |
| `;timer <waktu> [judul]` / `;stoptimer` | Hitung mundur untuk semua pemain dengan sound, maks. 1 jam, contoh `;timer 60`, `;timer 5m Mulai lomba`, `;timer 1m30s` (alias `countdown`) |
| `;cleardetect [pemain]` | Reset score & catatan Detect. Tanpa nama = semua pemain |
| `;freeze <pemain>` / `;unfreeze` | Bekukan dalam balok es / pecahkan es |
| `;jail <pemain>` / `;unjail` | Penjara. Kabur atau respawn otomatis dikembalikan ke dalam |
| `;smite <pemain>` | Sambar petir (suaranya terdengar satu server) |
| `;rocket <pemain>` | Roket di punggung, meluncur, lalu meledak |
| `;rope <pemain> [pemegang]` / `;unrope` | Ikat dengan rantai. `;rope andi budi` = Budi yang memegang. Saat pemegang terbang, target tergantung di bawahnya |
| `;kick <pemain> [alasan]` | Keluarkan dari server |
| `;sban <pemain> [alasan]` / `;unsban` | Ban hanya di server ini (alias `serverban`) |
| `;mute <pemain>` / `;unmute` | Larang / izinkan chat |
| `;pm <pemain> <pesan>` | Pesan pribadi, tampil sampai ditutup (alias `dm`) |
| `;fire [pemain] [warna]` / `;unfire` | Api di badan (efek dari `Config/Effects/Fire`), contoh `;fire me biru`, `;fire me #ff00ff` |
| `;light [pemain] [warna]` / `;unlight` | Badan memancarkan cahaya |
| `;smoke [pemain] [warna]` / `;unsmoke` | Badan mengeluarkan asap |
| `;neon [pemain] [warna]` / `;unneon` | Badan jadi neon menyala |
| `;ice [pemain]` / `;unice` | Badan jadi es tapi masih bisa bergerak (untuk balok es pakai `;freeze`) |
| `;flatten [pemain] [angka]` / `;unflatten` | Badan gepeng seperti kertas, bawaan 0.1 (karakter R15) (alias `flat`, `paper`) |
| `;terminal` | Jendela untuk menjalankan command & melihat hasilnya, riwayat dengan panah atas/bawah (alias `console`) |
| `;panel` | Panel admin (alias `admin`, `dashboard`) |
| `;logs` | Log command di server ini |
| `;version` | Versi DylomAdmin & info versi baru (alias `ver`) |

> **Warna** boleh nama (`merah`, `biru`, `ungu`, `pink`, `red`, `blue`, ...), hex (`#ff8800`), atau `255,136,0`.

### Admin
| Command | Keterangan |
|---|---|
| `;ban <username/UserId> [alasan]` | Ban permanen, **bisa untuk pemain offline** (alias `pban`) |
| `;tban <username/UserId> <menit> [alasan]` | Ban sementara, bisa offline (alias `timeban`) |
| `;unban <username/UserId>` | Cabut ban permanen / sementara |
| `;nuke <pemain>` | Peringatan 2,5 detik, lalu ledakan. Pemain dalam radius dengan rank lebih rendah ikut mati. Map tidak rusak |
| `;give <pemain> <item>` | Beri tool dari `Config/Assets`, contoh `;give me Building Tools` |
| `;announce <pesan>` | Pengumuman ke semua pemain (alias `m`, `ann`) |
| `;disco` / `;undisco` | Pencahayaan satu server berganti warna seperti disko |
| `;music <asset id> [kecepatan]` / `;stopmusic` | Putar musik satu server, kecepatan 0.1 sampai 3, contoh `;music 1837849285 1.2` (alias `musik`, `play`) |
| `;vote <pemain> <pilihan,pilihan> <pertanyaan>` | Voting 30 detik, hasilnya tampil sebagai grafik. Pakai `_` untuk spasi di pilihan, contoh `;vote all ya,tidak,nanti_saja Lanjut ke map 2?` (alias `poll`) |
| `;viewguis <pemain>` / `;unviewguis` | Lihat GUI di layar pemain secara live (salinan tanpa script). `;viewguis me` untuk tes dengan layarmu sendiri |

### SuperAdmin
| Command | Keterangan |
|---|---|
| `;rank <pemain> <role>` | Rank sementara (server ini) (alias `setrank`) |
| `;prank <pemain> <role>` | Rank permanen (tersimpan) (alias `permrank`) |
| `;unrank <pemain>` | Cabut rank sementara & permanen (rank dari Settings/grup tetap) |
| `;restart [alasan]` | Restart server, semua pemain otomatis pindah ke server baru (alias `softshutdown`) |
| `;shutdown [alasan]` | Tutup server |

---

## Panel admin

Buka dengan **`;panel`**. Panel bisa digeser, punya kotak cari dan tombol **Muat**, dan di HP tab-nya otomatis pindah ke atas.
Bagian bawah panel menampilkan **Ping · Region server · Versi · Memory · FPS · Error · Warn**. Angkanya berwarna hijau, kuning, atau merah, dan Error/Warn adalah jumlah dari server ditambah perangkatmu.

| Tab | Isi |
|---|---|
| **Akses** | Pemain online & rank-nya. Tombol per role dan **Cabut**, dengan pilihan **Sementara / Permanen** (butuh SuperAdmin) |
| **Banned** | Semua ban (permanen, sementara, server) beserta alasan, pelaku & tanggal. Tombol **Unban**, dan **Ban** pemain offline lewat username / UserId |
| **Role** | Urutan role & jumlah command-nya. **Ketuk role** untuk melihat anggotanya |
| **Assets** | Isi `Config/Assets`. Tombol **Ambil** untuk mengambil tool |
| **Detect** | Semua pemain & status rank-nya. Pemain tanpa rank yang **fly** (berjalan di udara total lebih dari 20 detik tanpa `;fly`) langsung merah: score ≥ 50 + notifikasi ke staf. Waktu di udara tanpa bergerak tidak dihitung dan direset saat mendarat, jadi jumppad & animasi aman. Speed tidak dideteksi. Pemain ber-rank tidak dipantau. Tombol **Kick**, **Ban**, **Reset**. Diperbarui otomatis tiap 3 detik |
| **Tema** | 8 tema gradient (Silver, Royal Gold, Velvet Rose, Ice Blue, Emerald, Amethyst, Crimson, Sunset). Tersimpan per akun admin |

Semua tombol di panel menjalankan command biasa, jadi cek rank tetap dilakukan di server.

---

## Membuat command sendiri (Addons)

1. Buka **`Config/Addons`** dan duplikat **`_ContohAddon`**.
2. Ganti namanya **tanpa `_` di depan**, misalnya `Hadiah`. Modul yang diawali `_` tidak dimuat.
3. Ubah isinya:

```lua
return function(api)
	return {
		{
			name = "halo", aliases = { "hello" }, rank = "Mod", args = { "players" },
			desc = "Kirim sapaan ke pemain.",
			run = function(by, targets)
				for _, p in ipairs(targets) do
					api.notify(p, "Halo!", by.DisplayName .. " menyapamu.", "info")
				end
				return #targets .. " pemain disapa."
			end,
		},
	}
end
```

**Jenis argumen:** `players` (banyak pemain), `player` (satu pemain), `number`, `word` (satu kata), `text` (sisa kalimat). Tambahkan `?` untuk argumen opsional, contoh `"number?"`.
**`run`** mengembalikan pesan sukses (teks), atau `return false, "pesan gagal"`.
Nama command tidak boleh sama dengan command bawaan; kalau sama, addon dilewati dengan peringatan.

---

## Cara update

1. Unduh **`DylomAdmin.rbxm`** versi terbaru dari [Releases](../../releases).
2. Di Studio, **hapus folder `DylomAdmin/Loader`** yang lama.
3. Dari file baru, ambil **hanya folder `Loader`** dan taruh di dalam `DylomAdmin`.
4. **Jangan ganti folder `Config`.** Pengaturan, admin, addon, dan asetmu tetap aman.
5. **Matikan Sandboxed.** Item dari Toolbox/Creator Store bisa masuk dengan *Sandboxed* aktif, sedangkan `Config` lama tidak. Campuran ini membuat DylomAdmin gagal start (`cannot require 'Settings' ... sandboxed`). Buka **View → Command Bar**, tempel lalu Enter:
   ```lua
   for _, d in ipairs(game.ServerScriptService.DylomAdmin:GetDescendants()) do pcall(function() if d.Sandboxed then d.Sandboxed = false end end) end
   ```
6. Tekan Play dan pastikan Output menampilkan `[DylomAdmin] v2.x.x aktif`.
7. Publish game.

Data ban & rank permanen tetap terbaca di versi baru.
Ketik **`;version`** di game untuk mengecek versi yang sedang dipakai.

---

## Keamanan

- Semua pengecekan rank dilakukan **di server**. Client yang dimodifikasi tidak bisa menjalankan command yang bukan haknya.
- Semua input dari client diperiksa tipe & panjangnya; angka `nan` / `inf` ditolak.
- Remote memiliki **anti-spam**.
- Teks dari pemain (alasan, pesan, pengumuman, PM) **difilter sesuai aturan Roblox**.
- Ban memakai **Ban API resmi Roblox** dengan DataStore sebagai cadangan.
- Tidak memakai `require(assetId)`, `loadstring`, atau `getfenv`/`setfenv` di kode DylomAdmin. HttpService **hanya** dipakai sekali saat server menyala untuk membaca **Region** server (ip-api.com) yang tampil di panel. Kalau HTTP Requests tidak aktif, Region tampil `-` dan semua fitur lain tetap jalan.
- **Detect** dihitung di server: fly dari app/executor pihak ketiga tetap terdeteksi walaupun script di sisi client dimatikan. Pemain yang punya rank tidak dipantau dan tidak pernah memicu notifikasi.
- Data remote yang tidak valid dicatat sebagai `[KEAMANAN]` di `;logs`.

---

## Masalah umum

**Admin tidak menyala / tidak ada command.**
Pastikan folder `DylomAdmin` ada di **ServerScriptService**, lalu cek **Output** untuk tulisan `[DylomAdmin] v... aktif`.

**Ban / rank permanen tidak tersimpan di Studio.**
Aktifkan **Game Settings → Security → Enable Studio Access to API Services**, dan pastikan game sudah dipublish.

**`;rejoin` / `;restart` tidak jalan.**
Kedua command ini hanya berjalan di game yang sudah dipublish, bukan di Studio. `;restart` juga tidak bisa dipakai di private server (VIP).

**Tombol `;` tidak muncul di HP.**
Tombol hanya tampil untuk rank `ButtonMinRank` (bawaan: Mod) ke atas, dan bisa diatur per pemain lewat `ShowButton` / `HideButton`.

**Peringatan "Config.X tidak valid".**
Ada atribut di `Config` dengan isi yang salah, misalnya teks di kolom angka. Perbaiki isinya; sementara itu admin tetap memakai nilai lama.

---

## Kredit

- **DylomAdmin** dibuat oleh **starsB969**.
- Sebagian **sound efek** berasal dari Creator Store Roblox (ProSoundEffects & Roblox) dan dipakai lewat asset id.

Kalau DylomAdmin membantu game-mu, beri ⭐ pada repo ini!
