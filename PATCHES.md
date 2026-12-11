# XynMusic — daftar tempelan (patch) di atas BitChord

Fork RyotaXD/XynMusic = BitChord + tempelan ini. Setiap kali upstream
(kushagrasinghx/BitChord) digabungkan, SEMUA tempelan ini harus tetap ada.
Periksa satu-satu sesudah merge; pasang ulang yang tertimpa upstream.

## 1. Nama aplikasi di string
- `app/src/main/res/values/strings.xml` + SEMUA `values-*/strings.xml`:
  teks tampilan 'BitChord' -> 'XynMusic', 'bitchord' -> 'XynMusic'
  (termasuk update_downloading_body & update_failed_body).
  ATURAN KERAS: JANGAN ubah nama resource (atribut name="...") — nama seperti
  widget_open_bitchord / saved_to_bitchord_folder / counted_on_device_with_bitchord
  harus tetap. Melanggar ini = 57 error lint ExtraTranslation = build gagal.
  Literal folder 'Music/BitChord' di saved_to_bitchord_folder SENGAJA dipertahankan
  (itu nama folder unduhan yang sebenarnya di kode).
- `sharedUi/src/commonMain/composeResources/values/strings.xml`:
  'BitChord listener' -> 'XynMusic listener'.

## 2. app/build.gradle.kts
- UPDATE_APK_PREFIX = "XynMusic-" (bukan "BitChord-").
- signingConfigs: kondisi buat config 'release' pakai
  `store.exists() && store.length() > 100L` (keystore kosong dari CI diabaikan).
- buildTypes.release: `signingConfig = signingConfigs.findByName("release")
  ?: signingConfigs.getByName("debug")`.

## 3. wearos/build.gradle.kts
- Sama seperti app: syarat panjang keystore + fallback debug di release.
- Flavor prod: resValue app_name = "XynMusic" (dev tetap "BitChord Dev").

## 4. tv/build.gradle.kts
- Syarat panjang keystore (fallback debug di release SUDAH ada dari upstream).
- app_name kedua flavor = "XynMusic TV".

## 5. Ikon launcher (logo XAYONARA user)
- `app/src/main/res/drawable-nodpi/ic_launcher_logo.png` — file biner logo elang
  XAYONARA (ada di folder snapshot ini; push_files tidak bisa biner, unggah lewat
  UI web GitHub bila hilang).
- `app/src/main/res/drawable/ic_launcher_foreground.xml` — bitmap ke
  @drawable/ic_launcher_logo, gravity fill.
- `app/src/main/res/drawable/ic_launcher_background.xml` — vektor hitam polos
  #FF000000 full-frame.
- Varian ikon in-app lain (glass/neon/pixel/dll) TIDAK diubah.

## 6. Footer pengaturan
`app/src/main/java/com/music/bitchord/ui/screens/SettingsSheet.kt`, blok
colophon buildAnnotatedString:
- append("XynMusic $version  ")
- GitHub -> https://github.com/RyotaXD/XynMusic
- Developer -> https://github.com/RyotaXD
- Link Discord TIDAK ADA (dihapus atas perintah user 2026-12-06)
- Website -> masih https://bitchord.kushagrasingh.in/ (user belum memutuskan;
  jangan diubah tanpa perintahnya)

## Mekanik push
- Push teks: /opt/hatch/bin/github push-files --owner RyotaXD --repo XynMusic
  --branch main --source-dir /home/hatch/workspace/xynmusic-fork
  --paths-file <file daftar path NUL-delimited>.
- Catatan sinkron: ~/workspace/xynmusic-fork.muse-github-snapshot-sync.json
  (perbarui commit + paths sesudah push sukses).
- Push ke main otomatis menjalankan workflow 'Android Release APK'.
  Pantau run-nya sampai selesai (API publik actions/runs), artefak
  'bitchord-prod-release-signed', file untuk HP user = armeabi-v7a.

## 7. Logo UI XynMusic (perintah user 2026-12-11)
Logo gelombang BitChord di UI diganti logo elang XAYONARA (tampilan lain
tetap default). Sumber vektor: trace logo user (512x512, 75 path berwarna).
- `app/src/main/res/drawable/ic_logo.xml` +
  `sharedUi/src/commonMain/composeResources/drawable/ic_logo.xml` — isi sama:
  vector drawable elang, viewport 512x512, 24dp. JANGAN ditint (berwarna).
- Pemakaian yang diubah (tint -> Color.Unspecified / setTint dihapus, aspek
  730/484 -> persegi 1:1):
  - sharedUi HomeScreen.kt HomeTitle: tint Unspecified, LOGO_ASPECT=1f,
    ditambah teks "XynMusic" tebal di samping logo.
  - sharedUi TopPicksShelf.kt (2 tempat): height 15dp->24dp, 11dp->18dp.
  - sharedUi MixesScreen.kt: LOGO_ASPECT=1f, TILE_LOGO_FRACTION 0.42->0.34.
  - sharedUi ReplayCard.kt: size 34x22dp -> 28x28dp.
  - app OnboardingScreen.kt: size 46x30dp -> 44x44dp.
  - app ReplayStories.kt + ReplayYearStories.kt: size 26x17dp -> 24x24dp,
    teks brand "BitChord" -> "XynMusic".
  - app ReplayPoster.kt drawLogo: setTint dihapus, LOGO_W/LOGO_H 66/44 -> 54/54,
    teks brand -> "XynMusic".
  - app LyricsShareCard.kt: setTint dihapus, markH 22f -> 30f,
    BRAND "BitChord" -> "XynMusic".
  - tv TvApp.kt (2 tempat) + wearos Ambient.kt: tint Unspecified, aspek 1:1,
    contentDescription -> "XynMusic".
- ic_notification_logo.xml dan varian ikon launcher TIDAK diubah.

## 8. Teks ala Spotify (perintah user 2026-12-11)
Hanya NILAI string yang diubah (nama resource tetap), di
`app/src/main/res/values/strings.xml`, `app/src/main/res/values-id/strings.xml`,
`sharedUi/src/commonMain/composeResources/values/strings.xml`,
`sharedUi/src/commonMain/composeResources/values-id/strings.xml`
(key yang tidak ada di values-id jatuh ke values yang sudah Indonesia).
Pemetaan key -> nilai:
- top_picks_for_you / top_pick_made_for_you -> "Dibuat Untuk Kamu"
- hide_top_picks -> "Sembunyikan Dibuat Untuk Kamu"
- library -> "Koleksi Kamu"; shelf_from_your_library -> "Dari Koleksi Kamu"
- library_empty -> "Koleksi kamu masih kosong"
- explore -> "Jelajahi"; search -> "Cari"; home -> "Beranda" (radio tetap)
- downloads / download_channel_name -> "Diunduh"
- local_music -> "File Lokal"; playlists -> "Playlist Kamu"
- auto_liked -> "Lagu yang Disukai"
- shuffle -> "Acak"; play / widget_play -> "Putar"
Tidak ada string "Recently Played" / sapaan "Good morning" di sumber, jadi
"Baru Diputar" / "Selamat pagi" tidak diterapkan. mood_home ("Home" kategori
mood) sengaja tidak diubah.
