# ÖFA PROJECTS

GitHub Pages üzerinde ücretsiz yayınlanabilen statik proje arşivi.

## Yayınlama
1. GitHub'da `ofa-projects` adında **Public** bir repository oluştur.
2. Bu klasörün içindeki tüm dosya ve klasörleri repository'nin kök dizinine yükle.
3. Repository → **Settings → Pages** bölümüne gir.
4. **Deploy from a branch** seç; Branch olarak `main`, klasör olarak `/ (root)` seç ve Save'e bas.
5. Yayın adresi: https://omerfarukaksakal1903-ship-it.github.io/ofa-projects/

Yayınlanma birkaç dakika sürebilir. Bu proje statik HTML/CSS/JavaScript'tir; Flask veya sunucu gerektirmez.

## Dosya yapısı
- `index.html`: Ana sayfa
- `style.css`: Tasarım
- `projects.js`: Proje bilgileri ve gereksinimler
- `app.js`: Arama, filtreleme ve proje detayları
- `projects/`: İndirilebilir Python kaynakları

## Yeni proje ekleme
1. Python dosyasını `projects/` klasörüne koy.
2. `projects.js` içindeki `projects` dizisine yeni bir kayıt ekle. `file` alanına dosya adını yaz.
3. `requirements` alanına doğrulanmış bağımlılıkları, `features` alanına özellikleri yaz.
4. Değişiklikleri GitHub'a yükle. Site otomatik güncellenir.

## Not
Kaynak dosyası bulunmayan eski proje fikirleri taslak olarak listelenir; bunlar için indirme bağlantısı gösterilmez. Gereksinimler, kaynak dosyaları ve proje notları zamanla doğrulanıp güncellenmelidir.
