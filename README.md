# Harf-Turu

Sunuculu ve seyircili 3D Türkçe kelime oyunu. Bu sürüm tek cihazda çalışır. Klasik, Düello, Aile, Takım savaşı, Türkiye Turu ve diğer yerel modlar dahildir. Cihazlar arası maçlar, mesajlaşma, yönetici paneli ve yapay zekâ modeli yoktur. Sunucu hazır yanıtlarla konuşur. Skorlar ve ilerleme tarayıcıda saklanır.

## Cihazda oyna

`index.html` dosyasını indirip güncel bir tarayıcıda aç. İnternet ya da Python gerekmez. Dosya önizleyicilerinde JavaScript devre dışı olabilir. Tarayıcı ayarları dosya açılmasını engelliyorsa GitHub Pages adresini kullan.

## GitHub Pages

1. Depo sayfasında **Add file → Upload files** seç. Çıkardığın dosyaları ana dizine yükle. `index.html` ana dizinde görünmeli. Değişikliği **Commit changes** ile kaydet.
2. **Settings → Pages → Build and deployment** altında **Deploy from a branch** seç.
3. **main** dalını ve **/(root)** klasörünü seçip **Save** düğmesine bas. Ana dalı farklı adlandırdıysan o dalı seç.
4. Yayın tamamlanınca **Settings → Pages → Visit site** bağlantısını kullan. Proje adresi genellikle `https://KULLANICI.github.io/DEPO-ADI/` şeklindedir. GitHub deposundaki dosya görüntüleme sayfası oyunu çalıştırmaz.

## Oyun

Yön tuşları veya WASD ile yürü. E ile odaya gir veya doğrudan oda adına dokun. Gerekirse üstteki 3D düğmesiyle hareketi durdur. Mikrofon ve tarayıcı sesleri tarayıcıya ve cihazına bağlıdır. Konuşma tanıma hizmeti ağ bağlantısı kullanabilir.

## Kaynaklar

Three.js 0.169.0 MIT lisansı `THREE-LICENSE.txt` içinde ve oyuna gömülüdür. Türkçe Vikisözlük katkıcılarının [Kaikki](https://kaikki.org/trwiktionary/) üzerinden seçilip düzenlenen tanımları [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) kapsamındadır. Sözcük seçiminde [FrequencyWords](https://github.com/hermitdave/FrequencyWords) kullanıldı. [Piper tr_TR-dfki-medium](https://huggingface.co/rhasspy/piper-voices/tree/main/tr/tr_TR/dfki/medium) ile üretilen [DFKI OT](https://github.com/marytts/dfki-ot-data/) sesleri [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) kapsamında yalnızca ticari olmayan kullanıma uygundur.
