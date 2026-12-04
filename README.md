# Flowdeck

Webflow'da müşteri sitesi yöneten ajans ve freelancer'lar için tek panel: uptime, SSL, publish edilmemiş değişiklik, form gönderimleri, CMS limitleri, SEO temel kontrolleri, e-posta uyarıları, haftalık özet ve müşteriye gönderilecek beyaz etiketli rapor sayfası.

Salt okunur Webflow erişimi (sitelere hiçbir şey yazmaz). Sunucusuz: Vercel + Upstash Redis + Resend + cron-job.org, hepsi ücretsiz katmanda başlar.

## Dosyalar

```
api/index.js          tüm rotalar (auth, callback, app sayfaları, /r/{token} rapor, /cron/*)
api/_lib/webflow.js   Webflow Data API istemcisi (429 geri çekilme)
api/_lib/store.js     Redis veri erişimi (user, site, uptime listesi, alert durumu, rapor token)
api/_lib/checks.js    HTTP uptime ve TLS sertifika kontrolü
api/_lib/sync.js      Webflow verisi: sayfalar (SEO), formlar (7/30 gün), CMS sayıları
api/_lib/alerts.js    kurallar: down, ssl, unpublished, forms_silent; bir kez aç, bir kez kapat
api/_lib/jobs.js      zamanlanmış işler: checks (5 dk), sync (15 dk), digest (pazartesi)
api/_lib/email.js     Resend
api/_lib/emails.js    tüm e-postalar (uyarı açıldı ve kapandı, haftalık özet, giriş linki): konu, HTML ve düz metin
api/_lib/attention.js "Needs attention now" listesi: sitelerdeki sorunlar, etkisine göre sıralı (panel, site sayfası, haftalık özet)
api/_lib/html.js      sunucuda üretilen sayfalar (panel, site detayı, rapor, ayarlar)
public/               landing, privacy, terms, favicon
test/app.js           uçtan uca test: sahte Webflow, sahte Redis, sahte Resend, sahte müşteri siteleri (172 test)
assets/               logo (900 ve 256 px), Marketplace metinleri (listing.md)
```

## Nasıl çalışır

1. `/auth` → Webflow izin ekranı (scope'lar: `authorized_user:read sites:read pages:read cms:read forms:read`). Kullanıcı istediği siteleri seçer.
2. `/callback` → token şifrelenip kullanıcı kaydına yazılır (zamanlanmış işler için gerekli), siteler kaydedilir, ilk 5 site hemen senkronlanır ve bir uptime kontrolü yapılır.
3. `/cron/checks` (5 dakikada bir): her izlenen siteye HTTP isteği, saatte bir TLS sertifika tarihi, ardından uyarı kuralları. 2 ardışık hata = down. Uyarı e-postası problem başlayınca bir kez, bitince bir kez.
4. `/cron/sync` (15 dakikada bir): en uzun süredir senkronlanmamış 8 site için Webflow verisi (sayfa SEO alanları, form gönderim tarihleri, koleksiyon item sayıları). Böylece her site günde birkaç kez yenilenir, Webflow rate limit'i (60 istek/dk) aşılmaz.
5. `/cron/digest` (günde bir veya saatte bir; pazartesi gönderir, salı kaçanları tamamlar): haftalık özet e-postası, kullanıcı başına haftada bir.
6. `/r/{token}`: müşteri raporu, oturum gerektirmez, `noindex`.

Planlar: Free 1 site, Solo 5, Studio 15, Agency 40 site; limit üstündeki siteler "Paused" olur, silinmez. Ödemeler Polar üzerinden alınır.

## Güvenlik ve dayanıklılık notları

- Webflow bir site için 401 dönerse önce token'ın kendisi sorulur (`/token/authorized_by`). Token çalışıyorsa sadece o site reddedilmiştir; hiçbir şey silinmez, sitede uyarı görünür. Token da reddediliyorsa (uygulama kaldırılmış) en az 10 dakika sonraki ikinci reddedişte token ve siteleri silinir (`REVOKE_CONFIRM_MS`, varsayılan 600000).
- Uyarılar işlere bölünmüştür: checks işi `down` ve `ssl`, sync işi `unpublished` ve `forms_silent` kurallarını değerlendirir; biri diğerinin uyarısını eski veriyle kapatamaz.
- Uyarı e-postası gitmezse "gönderildi" sayılmaz. Geçici hatalarda (429, 5xx, ağ) bir sonraki çalıştırmada tekrar denenir; Resend kalıcı olarak reddederse (ör. geçersiz adres) 5 dk'dan 6 saate kadar artan aralıklarla denenir.
- Kontrol ve senkron sonuçları sitenin en güncel kaydına yazılır (`SET ... XX`); bu sırada kullanıcının yaptığı değişiklikler kaybolmaz, silinmiş site geri gelmez.
- Giriş limitleri: IP başına 10 dakikada 10 istek (IPv6 için /64 başına), adres başına dakikada 1 link, toplamda saatte 300 link. Kayıtlı olmayan adresler ortak limiti tüketmez.
- Uyarı e-postası gönderilemezse uyarı "gönderildi" sayılmaz, bir sonraki kontrolde tekrar denenir.
- Haftalık özet kullanıcı başına ve hafta başına ilerlemeyi tutar; yarıda kalırsa sonraki çalıştırma (pazartesi veya salı) kaldığı yerden devam eder. Bu yüzden `cron/digest` işini cron-job.org'da her saat çalıştırmak güvenlidir.
- Giriş linki: adres başına dakikada 1, IP başına 10 dakikada 10, toplamda saatte 300 istek.
- Bildirimler (`?notice=`) imzalı; URL'ye yazılan metin sayfada görünmez.
- Uptime kontrolleri yönlendirmeleri sadece sitenin kendi alan adları içinde izler; özel, loopback ve link-local adreslere hiç istek atmaz.

## Geliştirme

```
npm test   # sahte servislerle uçtan uca test
npm run logo
```

Yerelde çalıştırmak için `npx vercel dev` ve `.env.example`'a göre bir `.env` dosyası.

## Lisans

MIT. Webflow, Webflow Inc. markasıdır; Flowdeck bağımsız bir üründür.
