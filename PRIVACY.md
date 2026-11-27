# SWX Launcher privacy

SWX Launcher is free: no ads, your data is not sold and nothing tracks you. Here is what is kept where and what goes where.

## Roblox sign-in

You sign in on Roblox's own page; your password never touches the launcher. The session is kept on this computer, encrypted by Windows (DPAPI), and is only sent to roblox.com addresses.

## What stays on this computer

Settings, favorites and recent games, your playtime, event reminders, time spent in Studio and your uploaded asset list stay on this computer only. If you save an Open Cloud key, it is encrypted with DPAPI too and only goes to apis.roblox.com.


## Clips and microphone

Clips are recorded only when you start a recording (F8) or turn on instant replay. They capture the Roblox window and Roblox's sound and are saved as video files in your Videos folder (or the folder you choose); they are never uploaded by the launcher. The microphone is off by default; if you turn it on in Settings → Recording, your voice is mixed into your own clips only and is not sent anywhere.

## Anonymous user count

To see how many people use the app, once a day a one-way hash of a random ID, the version and the mode (launcher / Studio) are sent. No name, account or IP log is kept. You can turn it off in About.

## Bug reports

Only sent when you press "Send": your note, version, page and Windows; if you choose, your Roblox name, recent logs and a screenshot. If a page crashes, you are asked; with "Report automatically" only the error text, version and page are sent. It goes to the SWX team's private Discord channel.

## Discord and the Studio plugin

The "Playing" status talks to the Discord app on your computer and does not go online. The Studio plugin connects to the launcher only inside this computer (127.0.0.1) with a pairing key. With server location on, only the Roblox server's address (not yours) is looked up on ipinfo.io to find its city.

## Updates and announcements

Updates and the announcement / settings file are downloaded from GitHub; GitHub sees your IP address while doing so (like any website). Updates are signed; a modified file is not installed.

## Deleting

Settings → About → Reset deletes everything on this computer. Uninstalling deletes it too. Your account stays on Roblox; the launcher does not delete anything from it.

---

# SWX Launcher gizlilik

SWX Launcher ücretsizdir; reklam yok, verin satılmaz, seni izleyen bir şey yok. Neyin nerede durduğu ve nereye gittiği aşağıda.

## Roblox girişi

Giriş Roblox'un kendi sayfasında yapılır, şifren launcher'a uğramaz. Oturum bu bilgisayarda Windows'un şifrelemesiyle (DPAPI) saklanır ve yalnız roblox.com adreslerine gönderilir.

## Bu bilgisayarda kalanlar

Ayarlar, favori ve son oyunlar, oyun süren, etkinlik hatırlatmaların, Studio'da geçen süre ve yüklediğin asset listesi yalnız bu bilgisayarda durur. Open Cloud anahtarın varsa o da DPAPI ile şifrelenir ve yalnız apis.roblox.com'a gider.


## Klipler ve mikrofon

Klip yalnız sen kayıt başlatınca (F8) ya da anlık tekrarı açınca kaydedilir. Roblox penceresini ve Roblox'un sesini alır, video dosyası olarak Videolar klasörüne (ya da seçtiğin klasöre) kaydedilir; launcher klipleri hiçbir yere yüklemez. Mikrofon varsayılan kapalıdır; Ayarlar → Kayıt'tan açarsan sesin yalnız kendi kliplerine karışır, hiçbir yere gönderilmez.

## Anonim kullanıcı sayısı

Kaç kişinin uygulamayı kullandığını görmek için günde bir kez rastgele bir kimliğin özeti (geri çevrilemez), sürüm ve mod (launcher / Studio) gönderilir. Ad, hesap, IP kaydı tutulmaz. Hakkında'dan kapatabilirsin.

## Hata bildirimi

Yalnız sen "Gönder"e basınca gider: yazdığın not, sürüm, sayfa, Windows; seçersen Roblox adın, son kayıtlar ve ekran görüntüsü. Bir sayfa çökerse sorar; "Kendiliğinden bildir" seçtiysen yalnız hata metni, sürüm ve sayfa gider. SWX ekibinin özel Discord kanalına düşer.

## Discord ve Studio eklentisi

Discord'daki "Oynuyor" yazısı bilgisayarındaki Discord uygulamasıyla konuşur, internete çıkmaz. Studio eklentisi launcher'a yalnız bu bilgisayar içinden (127.0.0.1) ve bir eşleşme anahtarıyla bağlanır. Sunucu konumu açıksa yalnız Roblox sunucusunun adresi (senin adresin değil) şehrini bulmak için ipinfo.io'ya sorulur.

## Güncelleme ve duyurular

Güncellemeler ve duyuru / ayar dosyası GitHub'dan indirilir; bu sırada GitHub IP adresini görür (her web sitesi gibi). Güncellemeler imzalıdır, değiştirilmiş dosya kurulmaz.

## Silmek

Ayarlar → Hakkında → Sıfırla bu bilgisayardaki her şeyi siler. Uygulamayı kaldırmak da siler. Hesabın Roblox'ta kalır; launcher ondan bir şey silmez.
