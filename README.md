# 🔥 HD Yakishi Cehennemi

**🌐 Language / Dil:** [🇬🇧 English](#-english) · [🇹🇷 Türkçe](#-türkçe)

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express%205-000000?style=flat-square&logo=express&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO%204-010101?style=flat-square&logo=socketdotio&logoColor=white)
![JavaScript](https://img.shields.io/badge/vanilla%20JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Web Audio API](https://img.shields.io/badge/Web%20Audio%20API-555555?style=flat-square)
![Render](https://img.shields.io/badge/deployed%20on-Render-46E3B7?style=flat-square&logo=render&logoColor=black)
[![License: All Rights Reserved](https://img.shields.io/badge/License-All%20Rights%20Reserved-red.svg?style=flat-square)](LICENSE)

https://github.com/user-attachments/assets/4f0bf727-ee3e-4f55-bd04-71ad858db0ea

---

## 🇬🇧 English

**Watch videos together from different places, in perfect sync.**

A real-time co-watching platform. Everyone in a room watches the same video; when one person plays, pauses or seeks, everyone else follows instantly. On top of playback there is a chat, live cursors, a shared drawing layer and emoji reactions, so it feels like sitting on the same couch.

### Two ways to watch together

| | How it works | Best for |
|---|---|---|
| **Web player** (this repository) | Everyone opens the site and picks the same video file from their own computer | Films and videos you already have on disk |
| **[Chrome extension](https://github.com/Yexsea/HDYakishiCehennemi-Chrome)** | A floating panel on top of any website's video player | Videos on streaming sites and other web players |

Both clients talk to the same Socket.IO server in this repository, so the sync, chat, cursors and reactions work the same way in both.

### Highlights

- **Instant playback sync** for play, pause and seek, including keyboard jumps
- **Auto-pause on disconnect**: if anyone drops, everyone pauses and sees who dropped, so nobody gets ahead
- **Same-file check**: the server compares video durations and warns viewers whose file doesn't match
- **Together features**: chat with typing indicator, live cursors, shared drawing over the video, emoji reactions with a hidden combo
- **Polished player**: ambilight glow, volume boost up to 200%, cinema mode, a separate mobile layout for Android and iOS
- **Resilient connection**: Socket.IO connection-state recovery rides out short network drops without kicking anyone out

### Why it's built this way

**The video never travels through the server.** In the web player each viewer opens their own copy of the file; only tiny control messages (`pause at 734.2 s`) cross the network. That design choice gives:

- near-zero bandwidth and hosting cost, even for full-length HD films (the server runs on a free hosting tier)
- no buffering differences between viewers caused by streaming
- nothing uploaded, nothing stored, nothing to moderate

The trade-off is that everyone needs the same file, which is why the server checks durations and warns on a mismatch.

### Features in detail

#### Playback sync
- Room-based sessions: join with a display name and a room name (both remembered in `localStorage`)
- Play, pause and seek are broadcast to the rest of the room; ±5 s keyboard jumps are synced too
- A guard flag stops "echo loops", where applying a remote pause would otherwise trigger a new pause event
- When someone disconnects, the server tells the room to pause and shows a banner with the person's name

#### Together features
- **Chat** with typing indicator and system messages (joins, drops)
- **Live cursors**: share your mouse position; positions are sent as percentages so they line up on any screen size
- **Shared drawing**: draw on a canvas layer on top of the video; strokes appear for everyone
- **Reactions**: ❤️ 😂 😲 👏 🔥 float up the screen, and pressing all five in order triggers a secret combo

#### Player
- Ambilight-style glow around the video, drawn on a canvas
- Volume up to 200% through a Web Audio `GainNode`
- Cinema mode and a dedicated mobile layout with touch controls
- Drag and drop a file onto the player, keyboard shortcuts, fullscreen
- Reconnect overlay when the connection drops

#### Server
- Express serves the client; Socket.IO handles all real-time events
- Socket.IO **connection state recovery** (up to 2 minutes) plus a 2-second ping interval
- Keeps each room's latest playback state and last 50 chat messages
- Compares the video duration reported by each viewer (5-second tolerance)
- Compares the page URL reported by extension users and warns when people are on different pages
- The extension sends a heartbeat every 25 seconds; if the server lost track of a socket, the heartbeat re-registers it in its room
- Cleans up all room state when the last person leaves

#### Security
- Every event is validated on the server: types, number ranges, text length, allowed reaction emojis and colors
- A client can only send events to the room it actually joined; the room in the message is ignored
- The sender's name comes from the server's own record, so nobody can post under someone else's name
- Per-connection rate limits for chat, drawing, cursors and reactions; messages are capped at 64 KB
- Both clients insert chat text and names as plain text, never as HTML

### Architecture

```mermaid
flowchart LR
    subgraph Viewers
        W1[Web player<br/>local video file]
        W2[Web player<br/>local video file]
        E1[Chrome extension<br/>video on any site]
    end
    S[Node.js server<br/>Express + Socket.IO<br/>rooms · play state · chat history]
    W1 <-->|control events| S
    W2 <-->|control events| S
    E1 <-->|control events| S
```

```mermaid
sequenceDiagram
    participant A as Viewer A
    participant S as Server
    participant B as Viewer B

    A->>S: join-room {roomId, userName}
    B->>S: join-room {roomId, userName}
    S-->>A: update-user-list
    S-->>B: update-user-list
    A->>S: video-duration {5412.3}
    B->>S: video-duration {5412.3}
    Note over S: durations match ✓
    A->>S: sync-action {type: "pause", time: 734.2}
    S-->>B: sync-update → B pauses at 734.2 s
    B--xS: connection lost
    S-->>A: emergency-pause {userName: "B"}
```

#### Socket events

| Direction | Event | Purpose |
|---|---|---|
| client → server | `join-room` | Enter a room with a display name |
| client → server | `sync-action` | Play / pause / seek with timestamp |
| server → room | `sync-update` | Apply the same action |
| client → server | `video-duration` | Report file length for the same-file check |
| server → client | `duration-error` | Your file doesn't match the room's |
| client → server | `page-url` | Report the current page (extension) |
| server → client | `url-mismatch` | You are on a different page than the others |
| server → room | `emergency-pause` | Someone disconnected, pause everyone |
| client → server | `heartbeat` | Keep-alive and automatic room re-join |
| both ways | `send-message` / `receive-message` | Chat |
| both ways | `typing-start` / `typing-stop` / `user-typing` | Typing indicator |
| both ways | `mouse-move` / `mouse-update` / `remove-cursor` | Live cursors |
| both ways | `draw-line` | Shared drawing |
| both ways | `send-reaction` / `show-reaction` | Emoji reactions |
| server → room | `update-user-list` | Who is in the room |

### Run it locally

Requires Node.js 18 or newer.

```bash
git clone https://github.com/Yexsea/HDYakishiCehennemi.git
cd HDYakishiCehennemi
npm install
npm start          # → http://localhost:3000
```

Open the page in two browser windows (or on two devices on the same network), enter the same room name in both, and pick the same video file. Pause in one window and watch the other follow.

#### Deploy

Any Node.js host works. The live server runs on Render with the start command `npm start`; the port comes from the `PORT` environment variable.

<!-- Canlı link eklemek istersen yorum işaretlerini kaldır. Uyarı: varsayılan oda adı "Yakishi" olduğu için başkaları senin odana girebilir; önce varsayılanı değiştir.
**Live:** https://hdyakishicehennemi.onrender.com (free tier: the first visit may take a moment to wake the server)
-->

#### Keyboard shortcuts

| Key | Action |
|---|---|
| `Space` | Play / pause (synced) |
| `←` / `→` | Back / forward 5 seconds (synced) |
| `↑` / `↓` | Volume |
| `F` | Fullscreen |
| `C` | Toggle chat |

### Project structure

```
├── server.js          # Express + Socket.IO: rooms, sync, chat history, duration & URL checks
├── public/
│   ├── index.html     # The whole web client: player, chat, cursors, drawing (vanilla JS)
│   ├── acilis.mp4     # Intro animation
│   └── simgecik.png   # App icon
└── package.json
```

The interface text is in Turkish.

### Roadmap

- [ ] Use the stored room state on the client so late joiners jump straight to the current position and see recent chat
- [ ] Show connection quality next to each name in the user list
- [ ] Restrict the CORS origin (currently `*`)
- [ ] Redis adapter so several server instances can share rooms
- [ ] Automated tests for the sync logic

### Related

- **[HD Yakishi Cehennemi for Chrome](https://github.com/Yexsea/HDYakishiCehennemi-Chrome)**: the browser extension client

### License

Copyright (c) 2026 Yakishi (Yexsea). **All Rights Reserved.** See [LICENSE](LICENSE) for full terms.

---

## 🇹🇷 Türkçe

**Farklı yerlerde olsanız bile videoları tam senkron şekilde birlikte izleyin.**

Gerçek zamanlı ortak video izleme platformu. Odadaki herkes aynı videoyu açar; biri videoyu başlattığında, duraklattığında veya ileri/geri sardığında diğer herkes anında aynı saniyeye eşlenir. Oynatıcının yanında sohbet, canlı fare imleçleri, video üzeri ortak çizim katmanı ve emoji tepkileri bulunur; aynı koltukta yan yana izliyormuş hissi verir.

### Birlikte İzlemenin İki Yolu

| İstemci | Nasıl Çalışır? | En Uygun Senaryo |
|---|---|---|
| **Web oynatıcı** (bu depo) | Herkes siteyi açar ve kendi bilgisayarındaki aynı video dosyasını seçer | Bilgisayarınızda kayıtlı film ve videolar |
| **[Chrome eklentisi](https://github.com/Yexsea/HDYakishiCehennemi-Chrome)** | Herhangi bir sitedeki video oynatıcının üzerine yüzen kontrol paneli ekler | Dizi/film platformları ve web üzerindeki video oynatıcılar |

Her iki istemci de bu depodaki aynı Socket.IO sunucusuna bağlanır; senkronizasyon, sohbet, canlı imleçler ve tepkiler ikisinde de birebir aynı şekilde çalışır.

### Öne Çıkan Özellikler

- **Anlık oynatma senkronizasyonu**: Oynatma, duraklatma, zaman çubuğundan sarma ve klavye ile ±5 sn atlamalar anında eşitlenir.
- **Bağlantı kopmasında otomatik duraklatma**: Odadaki birinin bağlantısı düşerse herkesin videosu otomatik durur ve kimin düştüğü ekranda bildirilir; kimse önden gitmez.
- **Aynı dosya kontrolü**: Sunucu izleyicilerin video sürelerini karşılaştırır ve farklı dosya açanları uyarır.
- **Birlikte özellikleri**: "Yazıyor..." göstergeli sohbet, canlı fare imleçleri, video üzerine ortak çizim yapma ve gizli kombolu emoji tepkileri.
- **Özenli oynatıcı**: Ambilight tarzı dinamik çevre aydınlatması, %200'e kadar ses yükseltme (Volume Boost), sinema modu, Android ve iOS için özel mobil arayüz.
- **Dayanıklı bağlantı**: Socket.IO bağlantı durumu kurtarma (*connection state recovery*) sayesinde kısa süreli ağ kopmalarında kimse odadan düşmez.

### Neden Video Sunucudan Geçmez?

**Video verisi hiçbir zaman sunucu üzerinden aktarılmaz.** Web oynatıcıda her izleyici kendi bilgisayarındaki dosyayı açar; ağ üzerinden yalnızca çok küçük kontrol mesajları (`734.2. saniyede duraklat` gibi) gider. Bu mimari tercih şu avantajları sağlar:

- Uzun metrajlı HD filmlerde bile sıfıra yakın bant genişliği ve sunucu maliyeti (ücretsiz barındırma katmanında rahatça çalışır),
- Yayın akışı kaynaklı arabelleğe alma (*buffering*) veya kalite farklarının yaşanmaması,
- Sunucuya hiçbir dosya yüklenmemesi ve depolanmaması.

Tek gereksinim herkesin aynı video dosyasını seçmesidir; sunucu da bu yüzden dosya sürelerini doğrulayarak uyuşmazlık durumunda uyarı verir.

### Detaylı Özellikler

#### Senkronizasyon
- Oda tabanlı oturumlar: Görünen ad ve oda adıyla katılım sağlanır (her ikisi de `localStorage` üzerinde hatırlanır).
- Oynat, duraklat ve sarma işlemleri tüm odaya yayınlanır; ±5 saniyelik klavye atlamaları da senkronize edilir.
- Yankı döngüsü (*echo loop*) koruması sayesinde uzaktan gelen bir duraklatma komutu yeni bir duraklatma olayı tetiklemez.
- Bir kullanıcı düştüğünde sunucu tüm odaya acil duraklatma gönderir ve düşen kişinin adını içeren bir bildirim bandı gösterir.

#### Birlikte Özellikleri
- **Sohbet**: Yazıyor göstergesi ve sistem bildirimleri (odaya katılma, bağlantı kopması).
- **Canlı İmleçler**: Fare konumunuzu paylaşabilirsiniz; koordinatlar yüzde (%) cinsinden gönderildiği için farklı ekran çözünürlüklerinde bile aynı noktaya denk gelir.
- **Ortak Çizim**: Videonun üzerindeki `<canvas>` katmanına çizim yapabilirsiniz; çizgiler odadaki herkeste gerçek zamanlı görünür.
- **Tepkiler**: ❤️ 😂 😲 👏 🔥 emojileri ekranda süzülür; beşini sırasıyla göndermek gizli komboyu tetikler.

#### Oynatıcı
- `<canvas>` üzerinde gerçek zamanlı hesaplanan Ambilight çevre ışığı efekti,
- Web Audio API `GainNode` ile sesi %200'e kadar yükseltebilme,
- Sinema modu ve dokunmatik kontrollere sahip özel mobil görünüm,
- Sürükle-bırak dosya açma, klavye kısayolları, tam ekran desteği ve yeniden bağlanma katmanı.

#### Sunucu & Güvenlik
- Express istemci dosyalarını sunar; Socket.IO tüm gerçek zamanlı iletişimi yönetir.
- 2 dakikaya kadar Socket.IO **bağlantı durumu kurtarma** ve 2 saniyelik ping aralığı bulunur.
- Her odanın son oynatma durumu ve son 50 sohbet mesajı bellekte tutulur; odadaki son kişi ayrıldığında oda verisi temizlenir.
- Video süreleri 5 saniye toleransla karşılaştırılır; eklenti kullanıcılarında sayfa URL'leri kontrol edilerek farklı sayfada olanlar uyarılır.
- Eklentiden her 25 saniyede bir gelen `heartbeat` sinyali oturumu canlı tutar ve gerekirse odaya yeniden kaydeder.
- **Güvenlik**: Sunucuya gelen her olayda veri tipi, sayı aralığı, metin uzunluğu, izin verilen emoji ve renk doğrulaması yapılır. İstemci yalnızca gerçekten katıldığı odaya mesaj gönderebilir; gönderici adı sunucu kaydından alınır (başkasının adına mesaj yazılamaz). Bağlantı başına hız sınırlaması (*rate limit*), 64 KB mesaj sınırı ve XSS'e karşı düz metin (*plain text*) işleme uygulanır.

### Socket Olayları Tablosu

| Yön | Olay | Açıklama |
|---|---|---|
| istemci → sunucu | `join-room` | Görünen ad ile odaya katılma |
| istemci → sunucu | `sync-action` | Zaman damgalı oynat / duraklat / sar komutu |
| sunucu → oda | `sync-update` | Gelen senkronizasyon işlemini uygulama |
| istemci → sunucu | `video-duration` | Aynı dosya kontrolü için video süresini bildirme |
| sunucu → istemci | `duration-error` | Video süresinin odayla uyuşmadığı uyarısı |
| istemci → sunucu | `page-url` | Bulunulan sayfa adresini bildirme (eklenti) |
| sunucu → istemci | `url-mismatch` | Odadakilerden farklı bir sayfada olunması uyarısı |
| sunucu → oda | `emergency-pause` | Bağlantı kopması durumunda herkesi duraklatma |
| istemci → sunucu | `heartbeat` | Bağlantıyı canlı tutma ve otomatik oda kaydı yenileme |
| çift yönlü | `send-message` / `receive-message` | Sohbet mesajlaşması |
| çift yönlü | `typing-start` / `typing-stop` / `user-typing` | "Yazıyor..." göstergesi |
| çift yönlü | `mouse-move` / `mouse-update` / `remove-cursor` | Canlı fare imleçleri |
| çift yönlü | `draw-line` | Video üzeri ortak çizim |
| çift yönlü | `send-reaction` / `show-reaction` | Emoji tepkileri |
| sunucu → oda | `update-user-list` | Odadaki güncel kullanıcı listesi |

### Yerel Çalıştırma & Klavye Kısayolları

Node.js 18 veya üzeri gerektirir:

```bash
git clone https://github.com/Yexsea/HDYakishiCehennemi.git
cd HDYakishiCehennemi
npm install
npm start          # → http://localhost:3000
```

Sayfayı iki ayrı tarayıcı penceresinde (veya aynı ağdaki iki cihazda) açın, ikisinde de aynı oda adını girin ve aynı video dosyasını seçin. Bir pencerede videoyu duraklattığınızda diğerinin de anında durduğunu göreceksiniz.

| Tuş | İşlev |
|---|---|
| `Space` | Oynat / duraklat (senkron) |
| `←` / `→` | 5 saniye geri / ileri sar (senkron) |
| `↑` / `↓` | Ses seviyesi |
| `F` | Tam ekran |
| `C` | Sohbet panelini aç / kapat |

### İlgili Depo

- **[HD Yakishi Cehennemi for Chrome](https://github.com/Yexsea/HDYakishiCehennemi-Chrome)**: Tarayıcı eklentisi istemcisi

### Lisans

Telif Hakkı (c) 2026 Yakishi (Yexsea). **Tüm Hakları Saklıdır.** Ayrıntılı koşullar için [LICENSE](LICENSE) dosyasına bakınız.
