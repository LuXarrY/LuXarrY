---
name: naxesite-melodify
description: "Melodify (ücretsiz herkese açık müzik botu, 2026-11-22): bots/Melodify + Lavalink, token admin Genel Ayarlar'dan, site /muzik ve /dashboard/muzik Apple Music tarzı"
metadata:
  node_type: memory
  type: project
  originSessionId: dd97924e-4186-41fd-b57d-f9734799bba2
  modified: 2026-11-26T20:09:40.682Z
---

Melodify, NaxeSoft'un Discord onaylı (✓), herkese açık ve ücretsiz müzik botu. Logosu, Discord'daki bot avatarıdır.

**Bot:** `bots/Melodify`
- Kendi `node_modules`'ı var (`--workspaces=false`); bots workspace listesinde değil, paylaşılan `node_modules`'a dokunmaz.
- discord.js 14.27 ve lavalink-client 2.11. Bütün mesajlar Components V2 ile yazılır; unicode emoji kullanılmaz.
- Komut adları Türkçe (/çal, /sıra, /7-24 ...). Komut listesi iki yerde durur: `bots/Melodify/src/commands.ts` ve `site/src/lib/musicBot.ts`. Biri değişirse diğerini de güncelle.
- Kendi veritabanı `bots/Melodify/database.sqlite`; asla silinmez, testte `BOT_DB_PATH` kullan.

**Hoş geldin + etiketle komut (2026-11-26):** Sunucuya eklenince `guildLog.ts sendWelcome` sistem kanalına (yoksa yazabildiği ilk metin kanalına) teşekkür + kısa rehber atar. `src/mention.ts`: "@Melodify çal ..." mesajları, sahte etkileşimle `handleCommand`'a gider (GuildMessages intent). Önek (m!) YOK: Message Content intent'i kapalı ve kullanıcı şimdilik açamıyor; MessageContent intent'i ekleme, bağlantı 4014 ile kopar. İzin açılırsa önek eklenebilir.

**Sunucu kaydı:** `src/guildLog.ts`, bot bir sunucuya eklenince/çıkarılınca kanal `1137714479401009243`'e V2 mesaj atar (`MUSIC_LOG_CHANNEL` ile değişir). Durum yazısı "naxesoft.com, X kullanıcı" (üye sayıları toplamı).

**7/24 modu yok:** Kullanıcı 2026-11-22'de "boşa tüketim" diyerek kaldırttı. Bot kanal boşalınca 2 dakika sonra ayrılır. 3 dakika boyunca müzik çalmazsa da ayrılır: hiç başlamadıysa, sıra bittiyse, durdurulduysa ya da duraklatılıp bırakıldıysa (`music.ts` boşta denetimi, 20 sn aralık). `guild_settings.stay` sütunu duruyor ama hep false okunur. Bu modu geri ekleme.

**Token:**
- Admin panelinde Genel Ayarlar > Melodify kartından girilir (`/api/admin/music-bot`). Discord'da doğrulanır ve `settings.music_bot_token` içinde şifreli saklanır. Ad, avatar, client id ve onay bilgisi de `music_bot_*` anahtarlarında tutulur.
- Genel ayarlar API'si `music_bot_*` anahtarlarını atlar.
- Bot token'ı site.db'den salt okunur açar ve `BOT_TOKEN_SECRET` ile çözer. Token değişirse süreç kendini kapatır, pm2 yeniden açar.

**Köprü:**
- Bot yalnızca 127.0.0.1:3320'de dinler ve `x-bot-key = sha256(token)` ister.
- Site tarafı `src/app/api/music/[...path]`; kullanıcı kimliği yalnızca oturumdan alınır.
- Panel, bot ayarlanmamışsa ya da kapalıysa örnek verilerle "önizleme" moduna düşer.

**Lavalink:**
- Ayarlar `bots/Melodify/lavalink/application.yml` dosyasında: youtube-plugin 1.18.2 ve lavasrc 4.8.3 (Spotify anonim token).
- Şifre `bots/Melodify/.env` içindeki `LAVALINK_PASSWORD`; değeri yazdırma.
- pm2 süreçleri `Melodify-Lavalink` ve `Melodify` (`ecosystem.config.js`). `kurulum.ps1` Lavalink.jar'ı indirir (yaklaşık 100 MB) ve ikisini başlatır.
- 2026-11-22'de kullanıcı onayıyla jar indirildi, iki süreç başlatıldı ve `pm2 save` yapıldı. Bot Melodify#4905 olarak çalışıyor (onaylı, 15 sunucu); köprü /health 200 döndü.
- **YouTube oynatma (2026-11-22):**
  - youtube-plugin 1.18.2 bu VDS'de her istemcide başarısız: ANDROID_VR "requires login", WEB yalnızca SABR akışı veriyor, TV OAuth ile bile 403.
  - Çalışan kurulum:
    - youtube-plugin ara sürümü `2be8e542d3f6f178e048dca565892684c2e40177` (`snapshot: true`),
    - istemciler MUSIC, TV, WEB, ANDROID_VR,
    - `remoteCipher` = genel sunucu `https://cipher.kikkia.dev/` (saniyede 10 istek, garanti yok),
    - **OAuth kapalı**.
  - Kaynak: xenodeve/narze #154.
  - OAuth refresh token'ı (yedek Google hesabı) `.env` içinde `YOUTUBE_REFRESH_TOKEN` olarak duruyor ama kullanılmıyor.
  - Genel cipher sunucusu çökerse kendimiz Deno ile 127.0.0.1'de çalıştırırız. Bunun için Deno'yu indirmek gerekir; kullanıcıya sor.
  - Test betiği: Lavalink'e websocket ile bağlan, sahte guild'de PATCH yap, TrackStart/TrackException bekle. Discord gerekmez.
  - b33460b düzeltmesini içeren resmi bir sürüm çıkınca ara sürümden ona dön.
- Spotify anonim token'ı çalışmıyor ("Something went wrong while looking up the track"). Kullanıcı developer.spotify.com'dan Client ID ve Secret alıp `.env` dosyasına `SPOTIFY_CLIENT_ID` ve `SPOTIFY_CLIENT_SECRET` olarak ekleyince `application.yml`'de `preferAnonymousToken: false` yap. Sonra yalnızca `pm2 restart Melodify-Lavalink` çalıştır; ecosystem env'i okuduğu için `--update-env` ekle.

**Ses onarımı (2026-11-23):** VDS ağı dalgalanınca (DNS ENOTFOUND, Lavalink spring.log'da "Koe encountered a voice gateway exception… Connection reset") şarkı Lavalink'te çalar ama ses kanala gitmez.
- `music.ts repairVoice` botu kanaldan çıkarıp sokar (op4 null). Kanala geri girme ve kaldığı saniyeden sürme lavalink-client'ın `onDisconnect.autoReconnect` ayarıyla olur. Onarım sırasında `repairing` seti, "kanaldan atıldı → destroy" kuralını ve trackStart kaydını atlatır.
- Tetikleyiciler: `playerSocketClosed` (4014 ve 1000 hariç), ve şarkı çalarken 15 sn boyunca `connected=false` görülmesi.
- Lavalink logu pm2'de değil: `bots/Melodify/lavalink/logs/spring.log`.

**Kanal durumu (2026-11-23):**
- Çalan şarkı, ses kanalının durumuna yazılır (`PUT /channels/:id/voice-status`, `music.ts` içindeki `updateVoiceStatus` ve `clearVoiceStatus`).
- Sıra bitince ya da bot ayrılınca yalnızca botun yazdığı durum silinir.
- Ayar `guild_settings.voice_status` sütununda, varsayılan 1 (açık). Sütun açılışta `ALTER` ile eklenir.
- Panelde "Kanal durumu" düğmesi, `/ayarlar kanal-durumu` seçeneği.
- "Ses kanalı durumunu ayarla" izni (2^48) yoksa sessizce atlanır. Davet izni 281474979941376'ya çıkarıldı; eski sunucularda bu izin elle verilmeli.

**Efektler kapalı (2026-11-23):** Kullanıcı "şimdilik kaldır, silme" dedi. Bot tarafında `music.ts EFFECTS_ENABLED`, sitede `lib/musicBot.ts MUSIC_EFFECTS_ENABLED` false. /filtre komutu kaydedilmiyor.

**Akıllı Mix (2026-11-23):** `src/smartMix.ts`; sunucu bazında `guild_settings.smart_mix` ayarı, varsayılan kapalı.
- Açıp kapatmak için panelde "Akıllı Mix" düğmesi (action `smartmix`) ve `/akıllı-mix` komutu var.
- Öneriler YouTube'un o şarkı için kurduğu RD mix listesinden gelir. Sırada 2 şarkı kalınca beslenir; aynı başlık, canlı yayın ve 90 sn–9 dk dışındaki şarkılar elenir. Her eklemede sanatçı başına önce bir şarkı seçilir.
- Kliplerin müzik dışı girişi ve sonu SponsorBlock `music_offtopic` kayıtlarıyla atlanır.
- **Spotify Mix tarzı geçiş (2026-11-24):** kendi Lavalink eklentimiz `bots/Melodify/lavalink/mix-plugin` (Java, `com.naxesoft.mfx`) ile yapılır. Karışım Lavalink içinde olduğu için tek ses akışı sınırı sorun değil.
  - Uçlar `/v4/melodify/analyze` (dB zarfı), `prepare` ve `cancel`.
  - Akış: bot (`smartMix.ts` + `mixMath.ts`) şarkının son 45 sn'sini ve sıradakinin ilk 20 sn'sini çözümler, outro'yu, sessizliği ve BPM'i bulur, sonra planı `prepare` ile yollar. Eklenti iki şarkıyı arka planda PCM'e çözer. Çalan şarkı `swapAt`'e gelince kare sınırında `MixTrack`'e geçer: eşit güçte geçiş, bass swap, tempo farkı %3'ten azsa ritim hizası ve hız eşleme.
  - Lavalink "melodifymix" kaynaklı trackStart yollar. smartMix'in dinleyicisi sırayı kendisi ilerletir, bu yüzden music.ts trackStart'ta `player.queue.current` okunur.
  - **Tuzak:** lavaplayer şarkı değiştirirken eskisini çalmaya devam etmez (shadow çalışmıyor). Normal `play`'de yükleme kadar sessizlik olur; MixTrack bu yüzden önceden çözülmüş sesle başlar.
  - Derleme: `mix-plugin\build.ps1` (javac, JDK 26, `--release 17`). `-Deploy` Lavalink'i durdurur, jar'ı `plugins`'e kopyalar ve başlatır; jar çalışırken kilitli olduğu için böyle yapılıyor. Çevrimdışı deneme düzeneği yerel WAV'larla yapıldı (vuruş aralığı ve boş kare ölçümü).
  - Eklenti yoksa ya da adımlardan biri başarısızsa eski yönteme düşer: filtre sesiyle son 6 sn kısılır, yeni şarkı 2,5 sn'de açılır.
  - Lavalink'i yeniden başlatmak çalan müziği keser. Önce oynatıcı var mı bak; varsa boşa düşmesini bekle.

**top.gg oy şartı (2026-11-23):** Kullanıcı, top.gg'de tanınmak için oy kuralı istedi ama "herkesi sıkmadan, yalnızca değerli özelliklerde" dedi.
- Şimdilik yalnızca Akıllı Mix'i *açmak* son 12 saatte oy ister (`src/vote.ts`); kapatmak serbest.
- Akıllı Mix bot kanaldan ayrılınca kapanır, böylece her oturumda yeniden açılır ve oy tekrar sorulur.
- Anahtar `bots/Melodify/.env` içinde `TOPGG_TOKEN` (değeri yazdırma); `TOPGG_BOT_ID=939264468825821294`.
- Kontrol v1 API'si ile: `/api/v1/projects/@me/votes/:id?source=discord`, Bearer. 404 "oy yok" sayılır; top.gg yanıt vermezse kimse engellenmez.
- Panel `vote` alanlı hatada "top.gg'de oy ver" kutusu gösterir; Discord'da bağlantı düğmesi çıkar.

**Oy sayısını artırmak için eklenenler (2026-11-23):**
- **`/tahmin` şarkı tahmin oyunu** (`src/game.ts`):
  - Bot, şarkının ortasından 15 saniye çalar; dört şıklı düğmeyle cevaplanır. Mesaj içeriği izni gerekmiyor.
  - Oyun sürerken `state.ts gameGuilds` müzik akışını ve komutları kapatır.
  - 20 tur ve kendi listenle oynamak oy ister. Puanlar `guess_scores` tablosunda, `/tahmin-tablo` ile görülür.
- **`/wrapped`** (`src/wrapped.ts`):
  - Metin özeti herkese açık; 1080×1350 görsel kart oy ister.
  - SVG, sitenin sharp kütüphanesiyle PNG'ye çevrilir (`createRequire(site/package.json)`).
- **Şarkı sözleri** (`src/lyrics.ts`, LRCLIB):
  - `/sözler` komutu, köprüde `/lyrics` ucu.
  - Panelde "Sözler" düğmesi, `LyricsView` karaoke gibi akan sözler.
- **Oy bildirimi:**
  - Site ucu `/api/topgg/webhook` (CSRF'den muaf) eski Authorization biçimini de HMAC `t=,v1=` imzasını da kabul eder; anahtar site `.env` `TOPGG_WEBHOOK_SECRET`.
  - Köprü `/vote` → `onVote`: teşekkür DM'i ve hatırlatma düğmesi.
  - `TOPGG_VOTE_CHANNEL` ve `TOPGG_SUPPORTER_ROLE` (Melodify `.env`) ayarlanırsa kanal mesajı ve 12 saatlik rol de verilir.
  - Hatırlatma isteğe bağlı, `votes` tablosunda; `/oy` komutu durumu gösterir.
  - top.gg "Test" bildirimi kimseyi oy vermiş saymaz.

**Kapak rengi:** Şimdi çalan kartın rengi `/api/music/art-color?u=` ucundan gelir. Uç, izinli kapak sunucularından resmi alır, sharp ile kenarları kırpıp 32×32'ye küçültür ve baskın tonu bulur; sonuçları 24 saat bellekte tutar. Renk okunamazsa şarkı adından türetilen renge düşer.

**Panel bileşeni:** `src/components/music/MusicPanel.tsx`. Hem `/dashboard/muzik` hem masaüstü uygulamasındaki `/app/muzik` bunu kullanır. Uygulamanın sol rafında pembe müzik düğmesi var (AppShell). `/app/*` exe'de zaten izinli, yeni exe sürümü gerekmedi.

**Tasarım:**
- Kullanıcı Apple Music tarzı istedi: vurgu `#fa2d55`, kapak renginden hareketli bulanık arka plan, düz kontrol ikonları, raflar.
- Bu, glass yasağının bu sayfa için istisnası; başka sayfalara yayma.
- İlk düz tasarımın yedekleri `*.ilk-tasarim-yedek-20261122` dosyalarında.

Related: [[naxesite-token-security]], [[design-taste-corporate]], [[bot-db-files-live]]
