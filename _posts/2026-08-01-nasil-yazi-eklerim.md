---
title: "Bu Bloga Nasıl Yazı Eklenir"
description: "Yeni yazı dosyası açma, front matter alanları ve yayına alma adımları."
date: 2026-08-01 10:00:00 +0300
categories: [site]
toc: false
---

Yeni yazı = `_posts/` içine bir markdown dosyası. Dosya adı **tarih-slug.md**
biçiminde olmalı:

```
_posts/2026-08-15-orkide-neden-sararir.md
```

Dosyanın başına şu bloğu koy:

```yaml
---
title: "Orkide Yaprakları Neden Sararır?"
description: "Arama sonucunda görünen açıklama. 150-160 karakter."
date: 2026-08-15 09:00:00 +0300
categories: [bitki, orkide]
tags: [bakım, sulama]
toc: true
contents:
  - "Kısa cevap"
  - "5 olası sebep"
  - "Ne yapmalı"
---
```

Sonrasında normal markdown yaz. `## Başlık` kullandığın her bölümü `contents`
listesine aynı yazımla eklersen içindekiler menüsü otomatik oluşur.

## Yayına alma

Dosyayı ekleyip commit'leyip push'ladığında GitHub Pages siteyi 1-2 dakika
içinde yeniden derler. Ayrı bir işlem gerekmez.

## Yerelde önizleme

```bash
bundle install
bundle exec jekyll serve --livereload
```

Sonra `http://localhost:4000` adresini aç.
