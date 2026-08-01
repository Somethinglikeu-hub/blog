# Sapa Yollar

Jekyll tabanlı, GitHub Pages'te ücretsiz yayınlanan niş blog iskeleti.

## Yayına alma (GitHub Pages)

1. GitHub hesabında yeni repo aç:
   - **Kullanıcı sitesi** istiyorsan repo adı tam olarak `<kullanici>.github.io`
     olmalı → site `https://<kullanici>.github.io` adresinde açılır, `_config.yml`
     içindeki `baseurl` boş kalır.
   - **Proje sitesi** istiyorsan repo adı serbest (örn. `blog`) → site
     `https://<kullanici>.github.io/blog` olur ve `baseurl: "/blog"` yazmalısın.

2. Bu klasörü push'la:

   ```bash
   cd blog
   git init -b main
   git add .
   git commit -m "blog iskeleti"
   git remote add origin https://github.com/<kullanici>/<kullanici>.github.io.git
   git push -u origin main
   ```

3. Repo → **Settings → Pages → Source: Deploy from a branch → main / (root)**.
   1-2 dakika sonra site yayında olur.

## Yerelde çalıştırma

```bash
bundle install
bundle exec jekyll serve --livereload
# http://localhost:4000
```

## Yapı

| Yol | Ne işe yarar |
|---|---|
| `_config.yml` | Site adı, URL, SEO, AdSense/affiliate ID'leri |
| `_posts/` | Yazılar (`YYYY-MM-DD-slug.md`) |
| `_layouts/` | Sayfa şablonları |
| `_includes/` | Header, footer, ilgili yazılar |
| `assets/css/style.css` | Tüm stil (açık/koyu tema) |
| `konular.html` | Kategori dizini |
| `hakkinda.md` | Hakkında sayfası |

## Para kazanma ayarları

`_config.yml` içindeki `monetization` bloğuna ID'lerini yazınca ilgili kodlar
otomatik devreye girer; boş bırakırsan hiçbir reklam scripti yüklenmez.

```yaml
monetization:
  adsense_client: "ca-pub-XXXXXXXXXXXXXXXX"
  booking_aid: ""
  amazon_tag: ""
```

Satış ortaklığı bağlantılarına `rel="sponsored nofollow"` eklemeyi unutma —
yazı şablonundaki `.cta` bloğunda örneği var.

## Özel alan adı

Repo köküne `CNAME` dosyası ekleyip içine alan adını yaz (örn. `ornekblog.com`),
alan adı sağlayıcında A kayıtlarını GitHub Pages IP'lerine yönlendir.
