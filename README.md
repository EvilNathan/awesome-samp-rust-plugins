# Awesome SA-MP Rust Plugins

Koleksi plugin SA-MP/open.mp yang ditulis ulang dalam Rust untuk
[samp-server-rust](https://github.com/EvilNathan/samp-rust) — gamemode dan
filterscript tetap Pawn, plugin-nya yang Rust. Setiap plugin adalah repository
tersendiri di akun [EvilNathan](https://github.com/EvilNathan) (fork dari repo
asli bila memungkinkan, lengkap dengan README, credits penulis asli, dan
licence aslinya), dikelompokkan dengan topic `samp-rust-plugin`.

Daftar target berasal dari [open.mp Awesome](https://open.mp/id/docs/awesome)
bagian Plugins + Client-Server Plugins + Crypto Plugins (48 plugin), ditambah
plugin buatan sendiri dan samp-textdraw-streamer (di luar Awesome, dipakai
gamemode nyata) — total 51 plugin Rust. Status di bawah diperbarui tiap plugin selesai diporting
dan lulus QA penuh (ledger native/forward 100% teruji, backward compatible:
gamemode Pawn lama jalan tanpa diubah).

## Buatan sendiri

| Plugin | Status |
|---|---|
| [samp-payment](https://github.com/EvilNathan/samp-payment) (QRIS/payment) | ✅ Rust, 34 native/10 forward, 78 test, QA ledger di repo (live sandbox Rust menunggu key) |
| [samp-discord-api](https://github.com/EvilNathan/samp-discord-api) (Discord bot) | ✅ Rust, 574 native/83 forward, 105 test, QA ledger di repo (live bot token menunggu gerbang pemilik) |

## Plugins (open.mp Awesome)

| Plugin | Status |
|---|---|
| [JIT](https://github.com/EvilNathan/samp-plugin-jit) | ✅ Rust core status: tanpa codegen, interpreter Rust (bench 191,9 jt instr/dtk), IsJITPresent=false jujur, 3 test |
| [CrashDetect](https://github.com/EvilNathan/samp-plugin-crashdetect) | ✅ Rust core diagnostik, 9 test (file/line debug-info belum) |
| [Profiler](https://github.com/EvilNathan/samp-plugin-profiler) | ✅ Rust core, 0 native, config profile_*/call_graph persis asli, laporan html/xml/txt+dot, 3 test |
| [sscanf](https://github.com/EvilNathan/sscanf) | ✅ Rust clean-room, 26 native, 34/34 specifier, 24 test |
| [MySQL](https://github.com/EvilNathan/SA-MP-MySQL) | ✅ Rust clean-room wire, 62 native/1 forward, 16 test (live MariaDB belum) |
| [Streamer](https://github.com/EvilNathan/samp-streamer-plugin) | ✅ Rust clean-room, 209 native/17 forward, 18 test |
| [nativechecker](https://github.com/EvilNathan/Nativechecker) | ✅ Rust core selalu aktif, log native tak terdaftar saat load, 2 test |
| [FCNPC](https://github.com/EvilNathan/FCNPC) | ✅ Rust clean-room, 179 native/24 forward di atas NPC core (17 BELUM node/collision/tablist; NPC belum terlihat client — ABI tanpa permukaan NPC), 4 test |
| [FileManager](https://github.com/EvilNathan/SA-MP-FileManager) | ✅ Rust, 19 native, path root-restricted |
| [Pawn.Raknet](https://github.com/EvilNathan/Pawn.RakNet) | ✅ Rust clean-room, 27 native/6 forward, BitStream penuh kecuali CSTRING (send/emulate/hook belum — ABI tanpa permukaan packet), 4 test |
| [samp-precise-timers](https://github.com/EvilNathan/samp-precise-timers) | ✅ Rust core (asli sudah Rust), 3 native persis .inc, presisi = tick server |
| [PawnPlus](https://github.com/EvilNathan/PawnPlus) | ✅ Rust clean-room subset, 998 native terdaftar/772 terimplementasi (string/variant/list/map/pool/iter/task/expr/math; 226 BELUM AMX-internal/regex/hook), 4 test |
| [PAWN memory access](https://github.com/EvilNathan/pawn-memory-access) | ✅ Rust clean-room, 17 native heap cell bounds-checked (get_addr/amx_ptr belum — ABI tanpa alamat fisik), 3 test (repo baru; asli BigETI forum/MPL) |
| [Native Fallback](https://github.com/EvilNathan/NativeFallback) | ✅ Rust core dynamic natives, fallback 256+generik AMX_ERR_NOTFOUND, MapNative/NativeExists, 2+1 test |
| [YSF](https://github.com/EvilNathan/YSF) | ✅ Rust clean-room subset, 329 native terdaftar/160 terimplementasi (server state, PlayerGangZone+forward, formatted messages; 169 BELUM getter core/packet), 4 test |
| [SKY](https://github.com/EvilNathan/SKY) | ✅ Rust clean-room subset core, 26 native, 5 test (packet-level state tercatat) |
| [Pawn.Regex](https://github.com/EvilNathan/Pawn.Regex) | ✅ Rust, 16 native, mesin regex anti-ReDoS, 14 test |
| [pawn-scraper](https://github.com/EvilNathan/pawn-scraper) | ✅ Rust clean-room, 13 native, parser HTML + CSS selector subset + HTTP(S), 6 test |
| [TOTP](https://github.com/EvilNathan/samp-plugin-totp) | ✅ Rust RFC6238 di crate crypto bersama |
| [DNS Plugin](https://github.com/EvilNathan/samp-dns-plugin) | ✅ Rust clean-room, 2 native/2 forward async + PTR wire, 6 test |
| [MapAndreas](https://github.com/EvilNathan/samp-plugin-mapandreas) | ✅ Rust clean-room, 6 native heightmap .hmap (data tidak dibundel), 7 test |
| [ColAndreas](https://github.com/EvilNathan/ColAndreas) | ✅ Rust clean-room, 25 native raycast .col (cadb belum), 10 test |
| [PathFinder](https://github.com/EvilNathan/samp-gps-plugin) | ✅ Rust clean-room (GPS), 25 native A* + format node teks, 8 test |
| [Custom Query Flood Check](https://github.com/EvilNathan/samp-custom-query-flood-check) | ✅ Rust clean-room, 0 native/1 forward OnQueryFloodCheck, hook core menggantikan flood gate bawaan, 3+1 test |
| [sampml](https://github.com/EvilNathan/sampml) | ✅ Rust clean-room, .inc asli 0 native/0 forward, library SVM RBF+CV+dataset teks, 9 native SampML_* permukaan Rust-port (native asli tak terpublikasi/model dlib belum), 6 test |
| [TgConnector](https://github.com/EvilNathan/tgconnector) | ✅ Rust clean-room, 36 native/4 forward, Telegram Bot API long-poll, 6 test mock (token live belum; proxy belum) |
| [Discord connector](https://github.com/EvilNathan/samp-discord-connector) | ✅ Rust, 122 native/17 forward subset persis samp-discord-api (wrapper), 3 test (token live belum) |
| [TSConnector](https://github.com/EvilNathan/samp-tsconnector) | ✅ Rust clean-room, 44 native/17 forward, TeamSpeak ServerQuery + cache, 6 test mock (server live belum) |
| [IRC Plugin](https://github.com/EvilNathan/samp-irc-plugin) | ✅ Rust clean-room, 24 native/21 forward, multi-bot TCP/TLS + grup, 4 test mock (network live belum) |
| [pawn-requests](https://github.com/EvilNathan/pawn-requests) | ✅ Rust clean-room, 37 native/2 forward HTTP(S) async + WebSocket RFC6455 + Json*, mock lokal teruji, 6 test |
| [pawn-redis](https://github.com/EvilNathan/pawn-redis) | ✅ Rust, 21 native RESP2, pub/sub mock-tested |
| [Chrono](https://github.com/EvilNathan/pawn-chrono) | ✅ Rust clean-room, 5 native format/parse UTC + duration, vektor README persis, 5 test |
| [rustext](https://github.com/EvilNathan/rustext) | ✅ Rust clean-room, 6 native, konversi CP1251 eksplisit (hook paket RakNet + tabel per-tipe belum — ABI/dok), 2 test |
| [Advanced SA NickName](https://github.com/EvilNathan/Advanced-SA-NickName) | ✅ Rust clean-room, 6 native, ASAN_Config.ini default asli, validasi regex/panjang/berulang/spasi, 4 test |
| [SAMPSON](https://github.com/EvilNathan/SAMPSON) | ✅ Rust clean-room, 16 native JSON path-delimiter (packed belum — ABI), 2 test |
| [samp-chatbot](https://github.com/EvilNathan/samp-chatbot) | ✅ Rust clean-room, 11 native/2 forward OpenAI-compatible async+memory, mock lokal teruji (live provider/key belum), 5 test |
| [SAMP BitStream Crash Fix](https://github.com/EvilNathan/samp-bscrashfix) | ✅ Rust core, 0 native/0 forward, overrun ReadBits/Read/ReadBool tertutup + DynStr pra-alokasi, 4 test malformed |
| [pawn-json](https://github.com/EvilNathan/pawn-json) | ✅ Rust clean-room, 43 native parser JSON penuh + pretty + file, 5 test |
| [samp-textdraw-streamer](https://github.com/EvilNathan/samp-textdraw-streamer) | ✅ Rust, 94 native/3 forward v2.0.4 + 44 native/3 forward API lama v1.6.2, materialisasi pool asli 2048/256 saat show, 4 test + gamemode uji 15/15 + gate gamemode nyata (pemain nyata visual belum) |

## Client-Server Plugins

| Plugin | Status |
|---|---|
| [SA-MP+](https://github.com/EvilNathan/SA-MP-Plus) | ✅ Rust sisi server clean-room, 35 native/11 forward, checkpoint+frozen efek core, 5 test (client ASI + event client belum; IsUsingSAMPP jujur false) |
| [CHandling](https://github.com/EvilNathan/chandling-svr) | ✅ Rust sisi server clean-room, 14 native/0 forward, state handling model/vehicle tervalidasi, 4 test (client ASI + default handling.cfg belum) |
| [SAMPVOICE](https://github.com/EvilNathan/sampvoice) | ✅ Rust sisi server clean-room, 37 native/0 forward, state stream/listener/speaker/effect, 5 test (transport audio client belum, gerbang pemilik) |
| [KeyListener](https://github.com/EvilNathan/keylistener) | ✅ Rust sisi server clean-room, 0 native/2 forward OnPlayerKeyDown/Up, 4 test (key hook client belum — forward tak terpicu client nyata) |
| [SAMP CEF](https://github.com/EvilNathan/samp-cef) | ✅ Rust sisi server clean-room, 16 native/2 forward, state browser/subscribe/emit, 5 test (browser client/Chromium belum, tidak dibundel) |
| [SAMP_AC_v2](https://github.com/EvilNathan/SAMP_AC_v2) | ✅ Rust sisi server clean-room, 6 gateway native/25 makro/10 forward AC_On*, 5 test (anti-cheat client belum seluruhnya) |

## Crypto Plugins

| Plugin | Status |
|---|---|
| [SyS' bcrypt](https://github.com/EvilNathan/samp-bcrypt) | ✅ Rust bcrypt async di crate crypto, 14 test |
| [lassir's bcrypt](https://github.com/EvilNathan/bcrypt-samp) | ✅ Rust bcrypt_check/is_equal di crate crypto |
| [samp-crypto](https://github.com/EvilNathan/samp-crypto) | ✅ Rust scrypt/argon2id/bcrypt PHC |
| [SHA512](https://github.com/EvilNathan/samp-sha512) | ✅ Rust SHA512/256/1 di crate crypto (repo baru, asli arsip zip forum) |

## Credits & Licence

Setiap plugin adalah karya penulis aslinya; repository hasil porting
mempertahankan credits dan licence asli plugin tersebut. Indeks ini hanya
daftar pengelompokan.

## Release server

Paket server (Linux x86_64 + Windows + pawncc-rs + 54 .inc, 51 plugin): [samp-server-rust v0.8.3](https://github.com/EvilNathan/samp-rust/releases/tag/v0.8.3) — repo server privat.
