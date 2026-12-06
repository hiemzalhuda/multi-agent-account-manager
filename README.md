> **Catatan:** Ini adalah terjemahan Bahasa Indonesia dari README resmi proyek [multi-agent-account-manager](https://github.com/ldjx7/multi-agent-account-manager) (upstream oleh [ldjx7](https://github.com/ldjx7)). Untuk versi asli berbahasa Mandarin, lihat repositori upstream di [https://github.com/ldjx7/multi-agent-account-manager](https://github.com/ldjx7/multi-agent-account-manager).

# 叠号（Multi-Agent Account Manager）

[![LINUX DO](https://img.shields.io/badge/Community-LINUX%20DO-0064e0?style=flat-square)](https://linux.do/)

## Gabung ke Grup Diskusi AI 「叠号」

<p>
  <img src="public/community-qr.jpg" alt="Kode QR grup diskusi QQ 叠号" width="220" />
  <img src="public/community-wechat-qr.jpg" alt="Kode QR grup diskusi WeChat 叠号" width="220" />
</p>

> Umpan balik masalah · Permintaan adaptasi platform AI baru · Diskusi cara bermain multi-akun｜Nomor grup QQ **`1134249277`** · Pindai kode QR WeChat untuk bergabung · [Grup Diskusi Telegram](https://t.me/+MvesIGdQFGxiODk9)

Alat isolasi multi-akun dan peralihan cepat untuk asisten AI lintas platform (macOS / Windows / Android / iOS) yang dibangun dengan Tauri 2; nama aplikasi setelah dipasang adalah **叠号**.

## Layanan yang Didukung & Fitur Utama

| Layanan | Status | Keterangan |
| --- | --- | --- |
| **Muse · Meta** | Diaktifkan | Isolasi sesi independen, kanal protokol asli Noise/Protobuf (termasuk pengembalian media kaya), pengenalan email, detail kuota dan sinkronisasi kuota tambahan, pratinjau Space |
| **Hark** | Diaktifkan | Isolasi sesi independen, pengiriman dan penerimaan protokol asli serta login PKCE tanpa tempel lewat browser sistem, pengenalan email, sinkronisasi kuota batas atas ganda harian/bulanan |
| **Cue（`cue.im`）** | Diaktifkan | Protokol streaming RPC + Socket.IO asli, login Google OAuth tanpa tempel, multi-peran (sinkronisasi Agent resmi + peran kustom dengan sesi independen dan pengikatan obrolan grup), sinkronisasi poin harian/tambahan |
| **小豆（豆包原生通道）** | Diaktifkan | Obrolan tunggal dan kolaborasi grup lewat streaming protokol asli murni, mendukung tiga cara akses tanpa halaman web: kode verifikasi nomor ponsel, pindai kode QR ponsel, dan Cookie |
| **ChatGPT · Dot** | Diaktifkan | OAuth PKCE resmi OpenAI (callback otomatis `localhost:1455`), koneksi langsung protokol asli `aeon` untuk obrolan tunggal/grup, sinkronisasi real-time kuota 5 jam/mingguan dan saldo Credits |
| **API Eksternal / CLI / Situs Kustom** | Obrolan tunggal/grup tersedia | API yang kompatibel dengan OpenAI dan CLI lokal mendukung kolaborasi grup; mendukung penambahan situs web terisolasi kustom seperti ChatGPT / Claude / Gemini |

- **Tata letak tiga kolom ala WeChat di desktop dan tampilan kuota yang ringkas**:
  - Bagian atas mendukung **「导航」「列表」** yang bisa dilipat secara independen, dipadukan dengan kolom kiri yang bisa diseret; kolom sempit akan terlipat otomatis.
  - Daftar akun menyediakan **bilah progres kuota ringkas dan hitung mundur reset singkat** di sisi kiri; arahkan kursor untuk menampilkan otomatis kartu detail mengambang **kuota lengkap / kuota tambahan / Credits** yang tidak menutupi tampilan.
  - Bilah alat atas dilengkapi **「智能切号」** (sekali klik beralih ke akun di platform yang sama dengan sisa kuota terbanyak), **「额度排序」**, **「刷额度」**, **「总览」**, dan **「+ 自定义站点」**.
- **Isolasi multi-akun setingkat native**: macOS dan iOS (iOS 17+) menggunakan `WKWebsiteDataStore` dengan UUID independen, Windows menggunakan `UserDataFolder` WebView2 independen, Android menggunakan `MULTI_PROFILE` WebView independen.
- **Obrolan tunggal ringan native & kanal koneksi langsung protokol (semua platform)**:
  - **Muse**: koneksi langsung untuk percakapan dan pengembalian multimedia lewat gateway GraphQL serta WebSocket terenkripsi `Noise_XX_25519_AESGCM_SHA256` + protokol Protobuf; otomatis kembali ke WebView saat dibatasi atau terjadi anomali.
  - **Hark**: pengiriman dan penerimaan native serta pengambilan lampiran lewat `/api/conversations/main`, `/api/sync/poll`, dan `/api/messages/send`; mendukung membuka browser default sistem untuk menyelesaikan otorisasi otomatis OAuth PKCE + Loopback dan menulis Cookie `.hark.com`.
  - **Cue（`cue.im`）**: obrolan tunggal native, obrolan grup, dan sinkronisasi poin lewat RPC `UserService` / `SessionService` serta kanal streaming Socket.IO; mendukung **bilah peran** di bagian atas (sekali klik **「同步 Agent」** untuk mengambil Agent resmi dari cloud, atau klik **「+ 角色」** untuk membuat peran kustom lokal dengan riwayat independen, agar percakapan tidak tercampur).
  - **小豆 / ChatGPT Dot**: kanal koneksi langsung sepenuhnya lewat protokol native (Dot mendukung callback OAuth resmi `localhost:1455` dan sinkronisasi kuota real-time lewat `/backend-api/wham/usage`), sehingga bisa mengirim/menerima pesan dan ikut obrolan grup tanpa perlu membuka halaman web terkait.
  - **Kartu obrolan tunggal ringan (sekali klik beralih untuk Hark / Muse)**: mendukung pengaktifan obrolan tunggal ringan native lewat ikon ⚡ di baris akun atau di 「账号设置」 (percakapan langsung, persetujuan otomatis dan kartu otorisasi interaksi, tautan Markdown yang membuka tautan eksternal, ekspor percakapan dan pencarian teks lengkap), sehingga membebaskan memori WebView di sisi kanan/latar belakang; untuk operasi halaman web yang kompleks, bisa sekali klik kembali ke versi web.
- **Skala font & antarmuka serta peralihan Bahasa Mandarin/Inggris**:
  - Mendukung pemilihan **「界面语言」** di pengaturan (Mandarin Sederhana / English, berlaku real-time).
  - Mendukung **「字体与界面缩放」** (`70%–150%`, pilihan umum `80% / 90% / 100% / 110% / 125%`), pratinjau real-time dan otomatis kembali ke semula saat dibatalkan; antarmuka utama dan halaman web bawaan di sisi kanan terskala serempak tanpa celah; di desktop juga mendukung pintasan zoom `Cmd/Ctrl + +/-/0` dan penyesuaian halus halaman web di sisi kanan dengan `Ctrl + roda mouse`.
- **Pengingat pesan & efek suara notifikasi**:
  - Mendukung balasan AI dari obrolan langsung dan obrolan grup lewat protokol untuk **menampilkan notifikasi sistem**, **memutar suara pemberitahuan**, **volume suara pemberitahuan (10%–100%)**, dan **hanya mengingatkan saat jendela di latar belakang atau bukan sesi saat ini**.
  - Dilengkapi **4 set suara pemberitahuan orisinal bebas hak cipta** (**清脆琉璃 / 轻快气泡 / 温暖木琴 / 柔和钢琴**), serta mendukung unggah audio kustom `MP3 / WAV / M4A / OGG` (maksimal `2MB`) dan uji dengar sekali klik.
- **Tata letak ala WeChat / QQ di perangkat seluler (iOS / Android)**:
  - Bagian bawah menyediakan navigasi tiga kolom **「消息」「联系人」「我的」**, dengan menu pintas `+` di kanan atas; 「联系人」 memakai pengelompokan yang bisa dilipat ala QQ (obrolan grup saya / Muse / Hark / Cue / 小豆 / Dot / anggota API·CLI / situs kustom) dan pencarian instan; obrolan tunggal dan obrolan grup memakai tata letak imersif layar penuh, avatar simetris kiri-kanan, dan pembagian waktu terpusat setiap 5 menit/lintas hari; sinkronisasi global, pengaturan, tema, pengelolaan kumpulan proxy, dan pemeriksaan pembaruan semuanya dikumpulkan di halaman **「我的」**.
- **Kolaborasi obrolan grup multi-akun (semua platform)**:
  - Desktop mendukung campuran anggota web dan anggota protokol, sedangkan perangkat seluler (iOS / Android) ikut obrolan grup lewat koneksi langsung protokol native dan OpenAI API; mendukung **pengikatan peran Cue** serta `@anggota(saluran)` untuk menghilangkan ambiguitas akun bernama sama di saluran berbeda, serta mendukung tampilan dan unduhan langsung lampiran multimedia dari saluran protokol.
  - Mendukung tiga mode kolaborasi: **diskusi paralel**, **aliran peninjauan**, dan **estafet A2A**; mendukung penyebutan `@anggota`, `@saluran`, dan `@semua` untuk perutean; saat memilih nomor otomatis berdasarkan saluran, pemilihan dilakukan secara cerdas berdasarkan sisa kuota dan mendukung peralihan otomatis dengan pendinginan (cooldown) saat gagal.
  - Mendukung kemampuan orkestrasi lanjutan seperti **konteks bersama & Skills**, **pengaturan peran anggota**, **merangkum kesimpulan putaran ini**, **topik baru**, dan **penimpaan kustom adaptor pemilih situs**; WebView2 di Windows mendukung seret-dan-letakkan file serta pengambilalihan unduhan.
- **Sinkronisasi terenkripsi ujung-ke-ujung multi-perangkat (empat platform saling terhubung)**:
  - **Mendukung pencentangan per akun untuk sinkronisasi/ekspor** dan sakelar independen **「包含账号代理配置」** (default mati; untuk lintas perangkat disarankan tetap mati).
  - **Transfer langsung LAN dengan pindai kode QR**: otomatis menyaring proxy TUN / kartu jaringan virtual dan mengenali IP LAN fisik yang sebenarnya, menggunakan enkripsi ujung-ke-ujung `AES-256-GCM`, otomatis menutup setelah 3 menit atau maksimal 3 kali pengambilan; iOS / Android mendukung pindai kode QR dengan kamera native untuk sekali pengambilan dan penggabungan.
  - **Saluran relay terenkripsi zero-knowledge Cloudflare opsional (default mati)**: bisa diaktifkan manual saat lintas jaringan atau saat proxy menyulitkan koneksi langsung LAN (default terhubung ke `https://sync.ldjx7.qzz.io`, atau bisa membangun sendiri [`relay-worker/`](relay-worker)); kunci 256-bit sekali pakai dibuat secara lokal dan hanya ada di dalam kode QR/string sinkronisasi; server hanya menyimpan sementara ciphertext dan langsung menghancurkannya setelah 3 menit atau setelah diambil.
  - **Sinkronisasi cloud multi-backend terenkripsi tanpa gesekan**: mendukung **WebDAV** (Nutstore/Nextcloud/AList/NAS), **Gist privat GitHub** (otomatis dibuat jika dikosongkan), **slot persisten Cloudflare Worker yang dibangun sendiri** (`relay-worker/` `/v1/cloud/:slot`), dan **endpoint HTTP kustom** (pre-signed S3/R2 atau `GET/PUT` yang dibangun sendiri); mendukung **unggah instan otomatis 3 detik setelah login**, **pengambilan dan pemulihan otomatis saat kembali ke foreground / koneksi terputus** (mencegah penimpaan berdasarkan timestamp login per akun), serta **pengikatan sekali klik lintas perangkat lewat kode QR konfigurasi (`maam-cloud-cfg://`)**.
  - **File cadangan terenkripsi `.maam`**: mendukung ekspor dan impor konfigurasi akun, proxy, zona waktu, obrolan grup, serta status login Cookie dari container isolasi; saat disimpan di disk, penggabungan dilakukan secara inkremental (hanya tambah, tidak hapus) dan data lokal yang sudah ada tetap dipertahankan.
- **Anti-pembatasan laju (rate limit) dengan keep-alive proxy yang sama & kontrol frekuensi deteksi (desktop)**:
  - Mendukung 「同代理仅保活当前账号」 dan 「后台静默保活 / 额度检测间隔」 kustom (`0–120` menit; bila diatur `0`, hanya penyegaran manual).
- **Persetujuan otomatis izin alat & pemeriksaan/pemulihan status login (semua platform)**:
  - Otomatis mengenali permintaan otorisasi baca/tulis yang aman di obrolan langsung protokol dan halaman web keep-alive, serta memblokir operasi berisiko tinggi seperti hapus /注销/ keluar / pembayaran; otomatis mendeteksi halaman yang terputus / dibatasi secara abnormal dan menyediakan **清理重登** sekali klik.
- **Kumpulan proxy lanjutan & relay dua lapis lewat jalur depan global**:
  - Mendukung proxy HTTP / SOCKS5 independen untuk setiap akun, serta **kumpulan proxy router lintas saluran** (mendukung parsing node `vmess / vless / ss / trojan / hysteria2 / tuic` dari langganan airport Clash/Base64, penyaringan berdasarkan wilayah, uji kecepatan nyata berdasarkan pintu masuk platform target, **koneksi langsung ke node dengan melewati TUN sistem**, node tetap untuk satu akun, template Resin `{account}`, dan peralihan otomatis saat gagal).
  - Desktop menambahkan **proxy jalur depan global (relay dua lapis)**: proxy berantai dua lapis `前置线路 → 落地 IP` bisa diaktifkan di kumpulan proxy atau pada satu akun, sehingga perangkat ini bisa mengakses proxy tujuan lewat node depan tanpa perlu mengaktifkan proxy sistem Clash / 小火箭.
- **Peralihan akun cepat, tray, dan pembaruan**:
  - Mendukung pintasan peralihan akun `⌘1~9` / `Ctrl+1~9` serta `⌘↑`/`⌘↓`/`⌘[`/`⌘]`, pintasan global untuk memunculkan/menyembunyikan, meminimalkan ke tray sistem saat ditutup, tampilan masa berlaku Cookie dan salin sekali klik, serta pembaruan menimpa (overwrite) di dalam aplikasi dengan verifikasi `SHA-256` dari GitHub Releases.

---

## Panduan Penggunaan Fitur Utama

### 1. Gambaran Lengkap Pengaturan Aplikasi (Desktop / Seluler)

Di desktop, klik **「设置」** di kiri bawah (di perangkat seluler, buka **「我的 → 应用设置」**) untuk mengonfigurasi antarmuka, protokol, notifikasi, dan strategi keep-alive secara terpadu:

| Item Pengaturan | Nilai Default / Pilihan | Keterangan |
| --- | --- | --- |
| **界面语言** | `简体中文` / `English` | Berlaku real-time setelah beralih; mendukung antarmuka lengkap Mandarin dan Inggris. |
| **字体与界面缩放** | `70%–150%`（umum `80/90/100/110/125%`） | Pratinjau real-time ukuran font antarmuka utama dan halaman web bawaan (terskala serempak tanpa celah); di desktop mendukung `Cmd/Ctrl + +/-/0`, halaman web di sisi kanan mendukung penyesuaian halus dengan `Ctrl + roda mouse`; klik 「取消」 untuk kembali otomatis. |
| **关闭主窗口时最小化到系统托盘**（desktop） | Aktif | Saat jendela utama ditutup, proses tidak keluar; ikon tray dan pengiriman/penerimaan pesan protokol di latar belakang tetap dipertahankan; bisa keluar sepenuhnya lewat menu tray. |
| **自动审批权限请求** | Aktif | Otomatis mengizinkan otorisasi baca/tulis yang aman di obrolan tunggal/grup protokol dan halaman web keep-alive, serta memblokir operasi berisiko tinggi seperti hapus,注销, keluar, pembayaran, dan ubah kata sandi. |
| **同代理仅保活当前账号**（desktop） | Aktif | Akun di platform yang sama yang tidak memiliki proxy independen atau berbagi proxy yang sama hanya mempertahankan jendela aktif saat ini; saat beralih akun, jendela lama dilepas otomatis untuk mencegah pembatasan IP; bila setiap akun sudah memiliki proxy keluar independen, bisa dimatikan untuk memulihkan pemanasan latar belakang penuh. |
| **启用协议直连加速** | Aktif | Mencakup Hark / Muse / Cue / 小豆 (Dot selalu memakai protokol native); otomatis kembali ke WebView di sisi kanan saat terjadi anomali atau pembatasan. |
| **消息提醒与提示音** | Notifikasi + `清脆琉璃`（volume `85%`） | Mencakup balasan AI dari obrolan langsung dan obrolan grup lewat protokol; mendukung 「仅窗口后台或非当前会话时提醒」, 4 set efek suara bawaan (清脆琉璃 / 轻快气泡 / 温暖木琴 / 柔和钢琴), pengaturan volume, unggah audio kustom (maksimal `2MB`), serta 「测试通知 / 试听」. |
| **后台静默保活 / 额度检测间隔**（desktop） | `15 分钟`（`0–120`） | Pilihan cepat `5 分钟 / 15 分钟 / 30 分钟 / 仅手动 (0)`; membatasi frekuensi saat kembali ke jendela dan polling terjadwal. |
| **全局呼出 / 隐藏快捷键**（desktop） | `CommandOrControl+Shift+M` | Memunculkan/menyembunyikan jendela utama dengan cepat dari aplikasi mana pun; preset mendukung `Alt+Space`, `Cmd/Ctrl+Alt+A`, atau dinonaktifkan. |
| **多账号独立代理池** | Pintasan | Langsung menuju pengelolaan kumpulan proxy router dan jalur relay depan global. |
| **协议接口抓包诊断**（desktop） | Mati | Untuk keperluan debug popup izin dan antarmuka unggah file; klik 「导出抓包」 akan otomatis menyamarkan Cookie dan kunci. |

<p align="center">
  <img src="docs/screenshots/desktop-v05-settings-general.png" alt="Pengaturan desktop: bahasa, skala font dan antarmuka, keep-alive, dan koneksi langsung protokol" width="49%" />
  <img src="docs/screenshots/desktop-v05-settings-notify.png" alt="Pengaturan desktop: pengingat pesan dan suara pemberitahuan bawaan/kustom, interval keep-alive, dan pintasan" width="49%" />
</p>

### 2. Akses Protokol Native ChatGPT Dot dan 小豆

1. **ChatGPT · Dot**: klik `+ 新增` di sebelah kanan `ChatGPT · Dot`, pilih **login OAuth resmi** untuk membuka browser sistem dan menyelesaikan otorisasi OpenAI, lalu callback otomatis ke `localhost:1455` untuk masuk ke kanal native `aeon`; kolom akun otomatis menyinkronkan **kuota 5 jam, kuota mingguan, dan saldo Credits** (arahkan kursor ke baris akun untuk melihat detail lengkap), serta mendukung obrolan langsung atau bergabung ke obrolan grup multi-AI.
2. **小豆（豆包原生通道）**: klik `+ 新增` untuk masuk lewat **kode verifikasi nomor ponsel (membuka jendela autentikasi keamanan resmi)**, **pindai kode QR lewat App 抖音 / 豆包 / 小豆**, atau **tempel Cookie**; koneksi langsung sepenuhnya lewat protokol, tanpa perlu memuat halaman web 豆包.

### 3. Multi-Peran Cue (Sinkronisasi Agent + Peran Kustom) dan Pengikatan Obrolan Grup

1. **Agent resmi vs peran kustom**: masuk ke sesi Cue mana pun, di bagian atas akan terlihat **bilah peran**:
   - **「同步 Agent」**: mengambil daftar Agent resmi yang dikonfigurasi di bawah akun dari cloud Cue (setiap Agent resmi memakai percakapan independen masing-masing di cloud).
   - **「+ 角色」**: membuat peran kustom lokal (tentukan nama dan pengaturan sistem/kepribadian). Setiap peran kustom memiliki **riwayat pesan dan Topic lokal yang sepenuhnya terisolasi**; saat beralih peran, percakapan tidak akan tercampur dengan sesi utama atau peran lain.
2. **Pengikatan peran obrolan grup**: saat membuat atau mengedit obrolan grup multi-AI, anggota Cue yang sudah login bisa mengikat Agent resmi atau peran kustom tertentu di pengaturan peran anggota, sehingga akun Cue yang sama bisa berpartisipasi dalam kolaborasi paralel/peninjauan/A2A dengan identitas profesional tertentu.

<p align="center">
  <img src="docs/screenshots/desktop-v05-cue-roles.png" alt="Bilah multi-peran Cue: Agent resmi dan peran kustom lokal dengan sesi independen (informasi privasi sudah disamarkan)" width="84%" />
</p>

### 4. Kolaborasi Obrolan Grup Multi-Akun

1. Di desktop, klik **「多 AI 协同群聊 +」** di kolom kiri (di perangkat seluler, lewat **「联系人 → 我的群聊 +」** atau menu `+` di bagian atas), centang anggota web atau anggota protokol (termasuk Cue / 小豆 / Dot / Hark / Muse), atau tambahkan model eksternal **「API/CLI」**.
2. Di bilah alat atas, bisa mengatur **konteks bersama & Skills**, mengedit peran anggota dan mengikat peran Cue, **merangkum kesimpulan putaran ini**, membuka **topik baru**, atau mengonfigurasi **adaptator situs**.
3. Di bawah kotak input, pilih mode **paralel / aliran peninjauan / estafet A2A**, ketik pesan, lalu gunakan `@anggota`, `@saluran`, atau `全体成员` untuk memulai pertanyaan kolaboratif.

### 5. Kumpulan Proxy, Uji Kecepatan Langganan, dan Proxy Relay Dua Lapis Global (Desktop / Seluler)

#### Cara 1: 「路由器代理池」 Bawaan (Disarankan; mendukung parsing langganan, uji kecepatan, dan pengikatan banyak-ke-banyak)

1. Beralih ke **「代理池」** di kolom kiri atau buka popup lewat **设置 → 管理代理池**, klik **「+ 新建池」**; mendukung dua sumber node:
   - **Node langganan (desktop)**: tempel langsung tautan langganan airport (Clash YAML / Base64) atau tautan node `vmess://` / `vless://` / `ss://` / `trojan://` / `hysteria2://` / `tuic://`, lalu klik **「拉取解析」**; mendukung penyaringan kata kunci/wilayah (mis. `美国|日本|新加坡`), mencentang node yang diaktifkan, serta meneruskan lewat port lokal acak yang terisolasi tanpa mengubah proxy sistem.
   - **Node manual**: mendukung satu node HTTP / SOCKS5 per baris, ekspansi rentang port, dan template sesi sticky Resin `{account}`:

     ```text
     http://{account}:TOKEN@127.0.0.1:2260
     http://127.0.0.1:17891-17895
     socks5://user:pass@1.2.3.4:1080
     ```

2. Klik **「测速」** untuk menguji latensi secara nyata berdasarkan pintu masuk layanan yang dipilih saat ini, serta mendukung pengurutan berdasarkan latensi atau 「仅留可用」; centang **「绕过系统 TUN 直连节点」** untuk menghindari terbentuknya proxy berlapis ganda yang berputar (dead loop) dengan 小火箭/Clash di perangkat ini; di sisi kanan, centang akun yang akan diikat secara massal dan secara opsional pilih **「联动默认时区」**.
3. Akun juga bisa memakai node tertentu di dalam pool secara tetap lewat **「账号设置 → 池内指定节点」**, atau mengaktifkan pengalihan otomatis saat gagal di dalam pool; dipadukan dengan template `http://{account}:TOKEN@host:port` dari [Resin](https://github.com/Resinat/Resin), alokasi IP sticky bisa dilakukan tanpa perlu memelihara port.

#### Cara 2: Proxy Jalur Depan Global (Proxy Berantai Dua Lapis: Jalur Depan → IP Tujuan)

1. Saat IP tujuan berupa broadband rumahan / IP residensial statis perlu diakses lewat jalur relay berkecepatan tinggi, dan perangkat ini tidak ingin mengaktifkan proxy global sistem, centang **「全局前置线路代理（二级中转，免开本机系统代理）」** di bagian atas **「路由器代理池」**.
2. Pilih satu kumpulan proxy relay (atau node tertentu di dalam pool) atau isi langsung alamat node depan (mis. `http://127.0.0.1:7890` / `socks5://...`); bila perlu, centang **「绕过系统 TUN 直连节点」**, lalu klik **「保存前置线路」**.
3. Buka **「账号设置」** untuk akun terkait, centang **「经全局前置线路中转（二级链式代理：前置线路 → 落地 IP）」**; 叠号 akan otomatis membangun terowongan berantai secara lokal untuk menyelesaikan akses dua lapis 「前置线路 → 落地 IP」.

<p align="center">
  <img src="docs/screenshots/desktop-v05-proxy-pool.png" alt="Kumpulan proxy router dan pengaturan relay dua lapis jalur depan global (informasi privasi langganan dan node sudah disamarkan)" width="84%" />
</p>

#### Cara 3: Satu Akun Mengikat Multi-Port Clash Verge (Windows / macOS)

1. **Tambahkan skrip ekstensi global**: buka **Clash Verge**, masuk ke halaman **「订阅」** di sebelah kiri, temukan **「全局扩展脚本」**, klik kanan dan pilih **「编辑文件」**, lalu tulis skrip berikut:

   <p align="center">
     <img src="docs/screenshots/clash-verge-script.jpg" alt="Klik kanan untuk mengedit skrip ekstensi global Clash Verge" width="76%" />
   </p>

   ```js
   function main(config) {
     const count = 5;          // 代理数量可自行更改
     const startPort = 17891;  // 起始端口号可自行更改
     const allNames = (config.proxies || []).map(p => p.name);

     const accGroups = [];
     const accListeners = [];
     for (let i = 1; i <= count; i++) {
       const name = `账号${i}出口`;
       accGroups.push({ name, type: "select", proxies: [...allNames] });
       accListeners.push({
         name: `acc${i}`,
         type: "http",
         port: startPort + i - 1,
         listen: "127.0.0.1",
         proxy: name,
       });
     }

     config["proxy-groups"] = [...accGroups, ...(config["proxy-groups"] || [])];
     config.listeners = [...(config.listeners || []), ...accListeners];
     return config;
   }
   ```

2. **Pilih node untuk setiap grup出口**: setelah skrip disimpan dan diaktifkan, di halaman **「代理」** di sebelah kiri Clash Verge akan muncul grup kebijakan seperti `账号1出口`, `账号2出口`, dst.; pilih node proxy yang berbeda untuk masing-masing grup.

   <p align="center">
     <img src="docs/screenshots/clash-verge-groups.jpg" alt="Pilih node yang berbeda untuk setiap grup kebijakan akun di Clash Verge" width="76%" />
   </p>
3. **Ikat port di 叠号 dan uji**: buka **「账号设置」** untuk akun terkait di 叠号, di **「独立代理（HTTP / SOCKS5）」** isi alamat proxy lokal yang sesuai (mis. `http://127.0.0.1:17891` sampai `http://127.0.0.1:17895`), klik **「测速查IP」** untuk memverifikasi IP keluar; di bawahnya juga bisa dipadukan dengan **「自定义时区」**.

> **Catatan tambahan platform**: Android, karena keterbatasan mekanisme sistem, untuk sementara tidak mendukung konfigurasi proxy independen di lapisan bawah untuk setiap akun; di macOS / iOS, Shadowrocket (小火箭) tidak bisa membagi lalu lintas berdasarkan port, sehingga bisa memakai kumpulan proxy 「订阅节点」 bawaan atau klien sejenis Clash yang mendukung banyak inbound `listeners`.

<p align="center">
  <img src="docs/screenshots/proxy-muse1.jpg" alt="Konfigurasi proxy independen Muse1" width="240" />
  <img src="docs/screenshots/proxy-muse2.jpg" alt="Konfigurasi proxy independen Muse2" width="240" />
  <img src="docs/screenshots/proxy-muse3.jpg" alt="Konfigurasi proxy independen Muse3" width="240" />
</p>

### 6. Impor Login Cookie (Mengatasi Google OAuth yang Tidak Bisa Login di Dalam Aplikasi)

1. **Perbedaan dua cara impor Cookie (Muse · Meta)**:
   - **Hanya mengimpor Cookie `muse.ai`** (mis. menyalin header permintaan `Cookie:` atau hanya mengekspor satu domain `muse.ai`): bisa **login dan memakai percakapan, Space, serta sinkronisasi kuota Muse secara normal**; tetapi karena halaman `muse.ai` sendiri tidak mengembalikan email dan tidak memiliki kredensial `.meta.com`, **email tidak bisa dikenali otomatis** (di pengaturan Muse, klik 「Meta 账户」 juga akan berstatus belum login). Dalam kondisi ini akun akan tampil sebagai 「已登录账号」; bisa mengisi nama catatan saat menambah akun, atau mengklik **「手动改名」** di bawah kartu untuk memberi nama sendiri.
   - **Mengimpor Cookie `muse.ai` + `meta.com` sekaligus (disarankan)**: selain bisa memakai Muse secara normal, aplikasi juga akan **otomatis mengenali dan memperbarui email asli dari Pusat Akun Meta (`accountscenter.meta.com`)**, dan saat membuka 「Meta 账户」 statusnya tetap login.
2. **Cara mengekspor Cookie multi-domain**: disarankan memakai ekstensi Chrome **Get cookies.txt LOCALLY**, klik **Export All Cookies** (atau klik **Copy** di kanan atas pada halaman `muse.ai` dan `accountscenter.meta.com` masing-masing, lalu gabungkan hasilnya secara berurutan dari atas ke bawah) untuk mendapatkan `cookies.txt` format Netscape atau array JSON, lalu tempel langsung; aplikasi akan menyaring otomatis dan hanya mengimpor Cookie dari domain yang diizinkan untuk layanan saat ini (`.muse.ai`, `.meta.com`, dll.), jadi tidak perlu khawatir tercampur Cookie situs lain.
3. **Pintu masuk operasi impor**: klik **「+ 新增」** di kanan atas kolom layanan, tempel di **「导入 Cookie（可选）」**, lalu klik **「创建并打开」** untuk langsung masuk dalam status sudah login; bisa juga menempel di **「账号设置（编辑图标）」** pada akun yang sudah ada, lalu klik **「导入 Cookie」** untuk menimpa dan memperbarui.

### 7. Sinkronisasi Terenkripsi Multi-Perangkat (Desktop ↔ iOS / Android)

1. **Pengendalian cakupan sinkronisasi**: di bagian atas panel sinkronisasi, buka **「选择账号」** untuk mencentang anggota yang akan disinkronkan sesuai kebutuhan, dan bila perlu centang **「同步 / 导出时包含账号代理配置」** (default mati untuk lintas perangkat).
2. **Transfer langsung LAN dengan pindai kode QR (default)**:
   - Di perangkat pengirim, di desktop klik **「同步」** atau di perangkat seluler buka **「我的 → 多端加密同步」**, lalu klik **「开启共享」**; aplikasi otomatis menyaring kartu jaringan TUN/virtual dan membuat kode QR (otomatis menutup setelah 3 menit atau maksimal 3 kali pengambilan).
   - Di iOS / Android yang berada di LAN yang sama, klik **「扫码直接同步」** untuk menyelesaikan pengambilan, dekripsi, dan penggabungan inkremental; di desktop juga bisa langsung menempel string sinkronisasi `maam-sync://...` untuk mengambil.
3. **Saluran relay terenkripsi situs resmi / Cloudflare (default mati, aktifkan bila perlu)**:
   - Saat lintas jaringan atau proxy membatasi koneksi langsung LAN, di perangkat pengirim centang **「启用官网 / Cloudflare 加密中转通道」** (saluran bawaan `https://sync.ldjx7.qzz.io`, juga mendukung pembangunan sendiri `relay-worker/`).
   - Setiap sinkronisasi membuat kunci 256-bit sekali pakai secara lokal untuk enkripsi ujung-ke-ujung `AES-256-GCM`; kunci hanya ada di fragmen `#` pada kode QR/string sinkronisasi dan tidak pernah diunggah ke server; setelah 3 menit atau setelah mencapai batas pengambilan, kunci akan dihancurkan sepenuhnya secara otomatis.
4. **Sinkronisasi otomatis cloud multi-backend (WebDAV / Gist Privat GitHub / Cloudflare yang Dibangun Sendiri / HTTP Kustom)**:
   - Beralih ke tab **「云端自动同步」**, pilih salah satu backend penyimpanan privat (`WebDAV`, `GitHub Gist` — PAT dikosongkan akan otomatis membuat Gist privat, `Cloudflare Worker` yang dibangun sendiri dengan slot persisten, atau endpoint HTTP kustom / S3 / R2 yang mendukung `GET/PUT`), masukkan kata sandi enkripsi ujung-ke-ujung minimal 4 karakter, lalu unggah atau ambil.
   - Di **「无感自动同步」**, bisa mengaktifkan **pengambilan otomatis saat aplikasi dimulai**, **dorongan otomatis instan setelah akun login / Cookie diimpor**, **pengambilan dan pemulihan otomatis saat kembali ke foreground / beralih ke akun yang kedaluwarsa**, dan **dorongan terjadwal di latar belakang** (penggabungan berdasarkan timestamp login per akun untuk mencegah data lama menimpa data baru); mendukung pembuatan kode QR konfigurasi `maam-cloud-cfg://` agar perangkat lain bisa memindai dan langsung terikat.
5. **File cadangan terenkripsi `.maam`**:
   - Beralih ke tab **「加密备份文件」**, atur kata sandi untuk mengekspor/mengimpor paket terenkripsi `.maam`; saat disimpan, penggabungan mengikuti prinsip hanya tambah dan tidak hapus, sehingga data yang sudah ada di perangkat penerima tetap dipertahankan.

---

## Pratinjau Antarmuka

### Pratinjau Langsung Desktop (v0.5, informasi sensitif sudah disamarkan)

<p align="center">
  <img src="docs/screenshots/desktop-v05-overview.png" alt="Antarmuka utama desktop v0.5: tata letak tiga kolom ala WeChat, daftar semua platform, dan baris kuota ringkas" width="90%" />
</p>

<p align="center">
  <img src="docs/screenshots/desktop-v05-settings-general.png" alt="Pengaturan desktop: bahasa, skala font dan antarmuka, tray, persetujuan otomatis, dan koneksi langsung protokol" width="49%" />
  <img src="docs/screenshots/desktop-v05-settings-notify.png" alt="Pengaturan desktop: pengingat pesan dan suara pemberitahuan, interval keep-alive, dan pintasan" width="49%" />
</p>

<p align="center">
  <img src="docs/screenshots/desktop-v05-proxy-pool.png" alt="Kumpulan proxy router: parsing node langganan dan relay dua lapis jalur depan global" width="49%" />
  <img src="docs/screenshots/desktop-v05-cue-roles.png" alt="Bilah multi-peran Cue: sinkronisasi Agent resmi dan sesi independen peran kustom" width="49%" />
</p>

### Obrolan Grup dan Login dengan Impor (Desktop)

<p align="center">
  <img src="docs/screenshots/desktop-group-chat.png" alt="Kolaborasi obrolan grup multi-akun (estafet A2A dan Agent eksternal)" width="49%" />
  <img src="docs/screenshots/desktop-cookie-import.png" alt="Menambah akun baru dengan impor Cookie langsung" width="49%" />
</p>

### macOS

<p align="center">
  <img src="docs/screenshots/macos-muse.png" alt="Manajemen multi-akun Muse dan sinkronisasi kuota di macOS" width="49%" />
  <img src="docs/screenshots/macos-hark.png" alt="Akun Hark dan kuota batas atas ganda di macOS" width="49%" />
</p>

### Windows

<p align="center">
  <img src="docs/screenshots/windows-muse.png" alt="Manajemen multi-akun Muse dan sinkronisasi kuota di Windows" width="49%" />
  <img src="docs/screenshots/windows-hark.png" alt="Akun Hark dan kuota batas atas ganda di Windows" width="49%" />
</p>

### Android

<p align="center">
  <img src="docs/screenshots/android-muse-accounts.png" alt="Multi-akun dan kuota Muse di Android" width="210" />
  <img src="docs/screenshots/android-hark-accounts.png" alt="Akun Hark dan kuota batas atas ganda di Android" width="210" />
  <img src="docs/screenshots/android-muse-chat.png" alt="Antarmuka isolasi sesi independen di Android" width="210" />
  <img src="docs/screenshots/android-update-modal.png" alt="Pemeriksaan pembaruan di dalam aplikasi Android" width="210" />
</p>

---

## Unduh & Instalasi

Kunjungi [GitHub Releases](https://github.com/ldjx7/multi-agent-account-manager/releases) untuk mengunduh paket instalasi sesuai platform:

| Platform | File Unduhan | Arsitektur / Persyaratan Sistem |
| --- | --- | --- |
| macOS | `account-manager-macos-universal.dmg` | Apple Silicon & Intel (macOS 14.0+) |
| Windows | `account-manager-windows-x64-setup.exe` | x64 (Windows 10 / 11) |
| Android | `account-manager-android-universal-release.apk` | ABI universal (Android 7.0+) |
| iOS | `account-manager-ios-unsigned.ipa` | Paket arm64 tanpa tanda tangan (iOS 17.0+, perlu self-sign) |

> `account-manager-macos-universal.app.tar.gz` hanya digunakan untuk pembaruan otomatis di dalam aplikasi macOS; untuk instalasi pertama, unduh file `.dmg`.

### Catatan Instalasi macOS

1. **Seret ke folder Aplikasi**: setelah membuka `account-manager-macos-universal.dmg`, pastikan menyeret `叠号.app` ke folder `/Applications` (Aplikasi) sebelum menjalankannya. Jangan menjalankannya langsung dari image DMG yang ter-mount, karena aplikasi tidak bisa menulis/mengganti file; pembaruan otomatis di dalam aplikasi akan berubah menjadi membuka folder hasil ekstraksi dan meminta penggantian manual.
2. **Muncul peringatan 「“叠号”已损坏，无法打开」 atau 「无法验证开发者」**:
   - Karena tidak membeli sertifikat developer berbayar Apple untuk penandatanganan dan notarization, Gatekeeper macOS akan menambahkan atribut karantina `com.apple.quarantine` pada aplikasi yang diunduh lewat browser, sehingga memicu peringatan pemblokiran 「已损坏」.
   - **Solusi 1 (disarankan, hapus atribut karantina lewat terminal)**:

     ```bash
     xattr -rd com.apple.quarantine /Applications/叠号.app
     ```

     Jika muncul peringatan izin tidak cukup, gunakan:

     ```bash
     sudo xattr -rd com.apple.quarantine /Applications/叠号.app
     ```

   - **Solusi 2 (izinkan lewat Pengaturan Sistem)**: klik 「取消」 sekali, lalu buka 「系统设置 → 隐私与安全性」, temukan peringatan pemblokiran di bagian bawah halaman dan klik 「仍要打开」.
   - Jika membuka `.dmg` langsung juga memunculkan peringatan abnormal, jalankan dulu di terminal `xattr -d com.apple.quarantine ~/Downloads/account-manager-macos-universal.dmg` pada file `.dmg` tersebut.
3. **Data tetap tersimpan**: konfigurasi akun disimpan di `~/Library/Application Support/com.ldjx.accountmanager/`, sedangkan status login web disimpan di `WKWebsiteDataStore` sistem. Instalasi menimpa berikutnya atau pembaruan di dalam aplikasi tidak akan menghilangkan akun yang sudah login.

### Catatan Instalasi Windows

1. **Pemblokiran SmartScreen («Windows 已保护你的电脑»)**:
   - Karena paket instalasi tidak ditandatangani dengan sertifikat penandatanganan kode EV/OV berbayar, saat pertama kali menjalankan `account-manager-windows-x64-setup.exe`, Microsoft Defender SmartScreen mungkin menampilkan jendela pemblokiran.
   - Klik **「更多信息」** di jendela tersebut, lalu klik **「仍要运行」** untuk melanjutkan instalasi secara normal.
2. **Salah deteksi antivirus & verifikasi**:
   - Jika antivirus salah mendeteksi dan memblokir, periksa hash resmi `platforms.windows.sha256` di `latest.json` pada halaman Release, bandingkan dengan paket instalasi lokal, lalu izinkan setelah cocok:

     ```powershell
     Get-FileHash .\account-manager-windows-x64-setup.exe -Algorithm SHA256
     ```

3. **Ketergantungan runtime WebView2**:
   - Bergantung pada Microsoft Edge WebView2 Runtime yang terpasang di sistem. Windows 11 sudah menyertakannya secara default; sebagian Windows 10 versi ringkas atau lama yang menampilkan halaman kosong saat pertama dibuka atau tidak bisa dijalankan, silakan kunjungi [halaman unduhan resmi Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) untuk memasang «Evergreen Standalone Installer (x64)».
4. **Izin instalasi & data tetap tersimpan**:
   - Jika memasang ke direktori yang dilindungi sistem, diperlukan otorisasi UAC. Konfigurasi akun dan direktori data WebView2 independen tiap akun disimpan di `%APPDATA%\com.ldjx.accountmanager\`; instalasi menimpa atau pembaruan di dalam aplikasi tidak akan menghapus status login yang sudah ada.

### Catatan Instalasi Android

1. **Izinkan pemasangan aplikasi dari sumber tak dikenal**: saat pertama memasang `.apk` dan saat memakai pembaruan di dalam aplikasi, sistem akan meminta pemberian izin «Izinkan pemasangan aplikasi dari sumber tak dikenal»; setelah diizinkan, kembali untuk memanggil installer sistem dan menimpa pembaruan.
2. **Persyaratan kernel WebView**: isolasi multi-akun bergantung pada kemampuan `MULTI_PROFILE` dari Android System WebView; jika muncul peringatan tidak didukung, perbarui Android System WebView (atau Chrome) lewat toko aplikasi atau pembaruan sistem.
3. **Penjelasan konsistensi tanda tangan**: semua APK Release ditandatangani dengan kunci rilis tetap yang sama, sehingga bisa langsung menimpa untuk pemutakhiran dan status login multi-akun tetap dipertahankan sepenuhnya.

### Catatan Instalasi iOS

1. **Instalasi self-sign**: `account-manager-ios-unsigned.ipa` adalah build tanpa tanda tangan; bisa dipasang ke iPhone dengan self-sign memakai **Sideloadly / SideStore / AltStore** yang dipadukan dengan Apple ID pribadi (memerlukan iOS 17.0+).
2. **Percayai sertifikat saat pertama dibuka**: jika saat pertama dibuka muncul peringatan 「未受信任的开发者」, buka **「设置 → 通用 → VPN 与设备管理」** untuk mempercayai sertifikat developer terkait (di iOS 16+, jika diminta mengaktifkan mode developer, buka **「设置 → 隐私与安全性 → 开发者模式」**, aktifkan, lalu restart).
3. **Perpanjangan 7 hari & data tetap tersimpan**: tanda tangan Apple ID pribadi gratis berlaku 7 hari; sebelum kedaluwarsa, lakukan re-sign/perpanjang di tempat dengan alat dan akun yang sama untuk mempertahankan akun lokal dan status login (bisa juga memperpanjang secara nirkabel lewat SideStore).
4. **Penjelasan izin**: saat memakai fungsi sinkronisasi transfer langsung dengan pindai kode QR, berikan izin 「相机」 dan 「本地网络」 sesuai popup sistem.

---

## Pembaruan di Dalam Aplikasi & Rilis

- **Pemeriksaan pembaruan di klien**: di desktop, klik tombol 「更新」 di bagian bawah kolom kiri; di perangkat seluler, buka **「我的 → 检查更新」** untuk memeriksa versi terbaru; bisa mengunduh, memverifikasi, dan memasang dengan sekali klik (iOS akan melompat ke halaman rilis untuk mengunduh IPA terbaru); setelah aplikasi dimulai, pemeriksaan senyap juga dilakukan sekali dan menampilkan pengingat titik merah.
- **Maintainer merilis versi baru**:
  1. Perbarui nomor versi aplikasi secara serempak di `package.json`, `package-lock.json`, `src-tauri/Cargo.toml`, `src-tauri/Cargo.lock`, dan `src-tauri/tauri.conf.json`.
  2. Commit dan push tag `v*` (GitHub Actions akan otomatis mengompilasi paket instalasi empat platform (macOS / Windows / Android / iOS), membuat `latest.json`, dan membuat Release):

     ```bash
     git tag v0.5.0
     git push origin v0.5.0
     ```

---

## Pengembangan Lokal

Persyaratan lingkungan: Node.js 22+, Rust 1.85+; build Android memerlukan konfigurasi Android SDK dan NDK 26+; build iOS memerlukan Xcode yang terpasang di macOS.

```bash
npm ci
npm run tauri -- dev
npm run tauri -- build
bash scripts/build-ios-ipa.sh
cd relay-worker && npx wrangler deploy
```

---

## Referensi & Ucapan Terima Kasih

- [qybaihe/botark](https://github.com/qybaihe/botark): merujuk pada ide workbench koneksi langsung protokol nativenya, untuk menyempurnakan Muse (Noise + Protobuf), pengiriman/penerimaan sesi native Hark, serta kemampuan pengembalian protokol media kaya.
- [Resinat/Resin](https://github.com/Resinat/Resin): merujuk pada desain routing sticky session dan pemisahan sesi `{account}` dari gateway kumpulan proxynya, untuk membangun kumpulan proxy router bawaan 叠号 beserta mekanisme pengalihan otomatis saat gagal.
- Proyek ini telah bergabung dan berterima kasih kepada komunitas open source [LINUX DO](https://linux.do/), dan dirilis open source berdasarkan lisensi [Apache-2.0](LICENSE).
