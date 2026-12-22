<div align="center">

**Türkçe** · [English](README.en.md)

# SnipKoi

**İki saatlik videodan otuz saniye mi lazım? Kelimeyi yaz, cümleyi seç, klibin hazır.**

Windows için ücretsiz. Hesap açman gerekmez, videoların bilgisayarında kalır.

### [⬇ SnipKoi'yi indir](https://github.com/hakanaydnl0/snipkoi/releases/latest/download/SnipKoi_Kurulum.exe)

Windows · yaklaşık 236 MB · [Tüm sürümler](https://github.com/hakanaydnl0/snipkoi/releases)

<img src="gorseller/snipkoi.gif" width="800" alt="SnipKoi'de transkriptte kelime aranıyor, cümle seçiliyor ve klip dikeye çevriliyor">

</div>

## Nasıl çalışır?

1. **Videonu ekle.** Bağlantı yapıştır ya da bilgisayarından dosya seç.
2. **Anı bul.** Hatırladığın kelimeyi ara, istediğin cümleleri fareyle seç. Klibin başı ve sonu kendiliğinden ayarlanır.
3. **Kes.** Biçimi seç, klibini kaydet.

Acelen varsa **⚡ Hızlı klip**'e bas: en iyi anları SnipKoi bulur, dikey ve altyazılı hazırlar. Sen izleyip kesersin.

İlk açılışta kılavuz yanında ilerler, ilk klibini birlikte kesersiniz.

## Neler yapar?

| Özellik | Ne işe yarar? |
|---|---|
| **Konuşmada arar** | Videoyu baştan izlemezsin, kelimeyi yazıp o ana gidersin. |
| **Dikeye çevirir** | Reels, Shorts ve TikTok için 9:16 hazırlar. Konuşan yüzü bulup çerçeveye alır, istersen çerçeveyi kendin kaydırırsın. |
| **Altyazıyı videoya ekler** | Kelime kelime vurgulanan Shorts stilleri var. Yanlış kelimeyi kesmeden önce düzeltirsin. |
| **Sessizlikleri keser** | Duraklamaları klipten atar. |
| **Platforma göre hazırlar** | Shorts, Reels ve TikTok için süre sınırını ve düğmelerin kapattığı yerleri gösterir, kapak karesini seçersin. |
| **Sıraya koyar** | Birkaç klip seçersin, hepsini arka arkaya keser. Kesmeden önce her birini açıp düzeltebilirsin. |
| **Telefondan çalışır** | QR kodu okut, klibi telefondan seç. Kesme işini bilgisayarın yapar. |
| **Farklı biçimlerde kaydeder** | MP4 ve MP3; yatay, dikey ve kare. |
| **An önerir** | Öne çıkan anları gösterir. Kendi yapay zekanı bağlarsan daha isabetli önerir, yaklaşık kaç token harcayacağını da yazar. |

Kelime araması, altyazı ve Hızlı klip için videonun altyazısı olmalı. Altyazısı yoksa aralığı zaman çizelgesinden elle seçersin. Bilgisayarında Whisper kuruluysa altyazıyı SnipKoi de çıkarabilir.

<img src="gorseller/cumle-sec.jpg" width="800" alt="Transkriptte seçilen cümleler ve klip aralığı">

<img src="gorseller/hizli-klip.jpg" width="560" alt="Hızlı klip penceresi: bulunan anlar, puanları ve Hazırla düğmeleri">

<img src="gorseller/dikeye-cevir.jpg" width="560" alt="Dışa aktarma ekranında YouTube Shorts seçili: süre sınırı, dikey kadraj, yüz çerçevesi ve platformun kapattığı yerler">

<img src="gorseller/altyazi-duzelt.jpg" width="560" alt="Altyazı önizlemesi ve altında düzeltilebilen altyazı satırları">

## Kurulum

1. [SnipKoi_Kurulum.exe](https://github.com/hakanaydnl0/snipkoi/releases/latest/download/SnipKoi_Kurulum.exe) dosyasını indirip çalıştır.
2. Windows "bilgisayarınızı korudu" derse **Ek bilgi → Yine de çalıştır** seç.

Bu uyarı, kurulum dosyası dijital olarak imzalı olmadığı için çıkar. Dosyayı yalnızca bu sayfadan indir. İndirdiğin dosyayı doğrulamak istersen SHA-256 değeri [sürüm notlarında](https://github.com/hakanaydnl0/snipkoi/releases/latest) yazar.

SnipKoi zaten kuruluysa yeni sürümü üstüne kur; kliplerin ve ayarların kalır. 1.3.0'dan sonraki sürümleri uygulamanın içinden de kurabilirsin.

## Gizlilik

Videoların ve kliplerin bilgisayarında kalır. Kaç kişinin kullandığını görebilmek için uygulama şu üç bilgiyi gönderir: rastgele bir kurulum numarası, uygulama sürümü ve kesilen klip sayısı. Bunu uygulamanın en altındaki kutudan kapatabilirsin. Uygulama yeni SnipKoi sürümü var mı diye GitHub'a da bakar. Video indirme aracı yt-dlp'yi de günde bir kez GitHub'dan kontrol eder, yenisi varsa kendiliğinden günceller.

Kendi yapay zeka servisini bağlarsan ona yalnızca konuşma metni ve videonun başlığı gider. Tek istisna Antigravity (agy): yüklediğin videoyu da izler.

Telefondan bağlanma kapalı gelir, sen açarsın. Aynı Wi-Fi'de telefon doğrudan bilgisayarına bağlanır; bu bağlantı şifreli değildir, yalnızca güvendiğin ağda aç. İnternetten bağlanırsan trafik Cloudflare'in şifreli tünelinden geçer.

## Kullanım sorumluluğu

Yalnızca hakları sana ait olan ya da kullanım izni aldığın videoları işle. Video platformlarının kendi koşulları da geçerlidir.

## Lisanslar

Kurulum paketi ffmpeg, yt-dlp ve Node.js içerir. Lisans metinleri ve kaynak kod adresleri kurulum klasöründeki `lisanslar` bölümündedir.

## Eksik gördüğün bir şey mi var?

Bir hata bulduysan ya da aklına bir özellik geldiyse [buraya yaz](https://github.com/hakanaydnl0/snipkoi/issues/new) veya snipkoiapp@gmail.com adresine gönder.
