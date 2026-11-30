# Kazı Macerası — Claude Code geliştirme talimatı

## Proje ve güvenlik sınırları
- Depo: `oguzhanaydin18-byte/challenge-code`
- Çalışma dalı: `feature/kazi-macerasi-8-player`
- Mevcut `kristal_kosusu.html` dosyası Takım Zirvesi oyunudur. **Bu dosyayı değiştirme, silme veya üzerine yazma.**
- Yeni oyunu ayrı bir dosyada geliştir: `kazi_macerasi.html`.
- `kristal_kosusu.html` içindeki PeerJS oda kurma/katılma ve bağlantı yönetimini yalnızca inceleyip referans al. Kodunu körlemesine kopyalama; yeni oyunun durum senkronizasyonunu tasarla.
- Ana CHALLENGE deposuna, ana siteye veya üretim dağıtımına dokunma. Ücretli servis ekleme. Önce yerel çalışan prototip ve testler.
- Önce mevcut depoyu, dosyaları ve oyun kodunu incele; ardından kısa bir uygulama planı çıkar. Belirsiz veya riskli noktaları kodlamadan önce belirt.

## Oyun özeti
Çalışma adı: **Derin Kazı**. Renkli, kaliteli, akıcı, 2D yandan görünüşlü (side-view) bir yeraltı kazı oyunu. En fazla 8 kişi aynı odada oynar. Oyuncular yüzeyde yan yana dizilir ve kendi dikey kazı tünellerinden **aşağı doğru** ilerler. Kamera derinlik boyunca aşağı kayar. Rekabetçi modda oyuncular aynı sahnede yan yana görünür; ekranı sekiz ayrı küçük pencereye bölme. Her tünel ve karakter telefon ile bilgisayarda mümkün olduğunca okunaklı kalmalı.

## Oyun modları — oda kurulurken seçilir
1. **Rekabetçi Kazı Yarışı:** 2–8 oyuncu. Herkes aynı sahnede kendi dikey tünelini kazar. Derinlik, bulunan kaynakların değeri ve görev puanlarıyla yarışılır. Oyuncuların ilerlemesi/derinliği canlı görünür.
2. **Ortak Yeraltı Haritası:** Oyuncular aynı büyük yeraltı haritasında birlikte keşif yapar. Kazılmış alanlar ve açılan geçitler tüm oyuncularda tutarlı görünür; kaynak paylaşımı/yarışma kuralları açıkça tanımlanır.
3. **Takım Halinde Kazı:** Oyuncular aynı haritada tek takım olur; ortak hedefler, görevler ve takım skoru bulunur.

Mod seçimi oda kurma ekranında yapılmalı, oda kurulduktan ve oyun başladıktan sonra değişmemeli. Oda sahibi başlatır. En fazla 8 gerçek oyuncu; boş koltuklar, ayrılma ve yeniden bağlanma durumları düzgün ele alınır.

## Kamera ve izleme
- Rekabetçi modda varsayılan görünüm tüm oyuncuların yan yana dikey tünellerini aynı oyun sahnesinde gösterir.
- Oyuncu arkadaşının kamera simgesine dokunarak o oyuncunun kazı alanına yakınlaşabilsin; oyuncular arasında önceki/sonraki kamera geçişi de olsun.
- İzleme kamerası değişince izleyen oyuncunun kazısı ve oyun simülasyonu durmamalı; kendi karakteri arka planda oynamaya devam etmeli.
- Her zaman kendi kamerasına tek hareketle dönülebilmeli.
- Küçük oyuncu panelinde ad, renk/karakter, derinlik, skor ve durum gösterilmeli.
- Mobil ekranda kamera kontrolleri erişilebilir olmalı; UI oyun alanını kapatmamalı.

## Kazı, dünya ve içerik
- Her oyuncunun dikey kazı şeridi yukarıdan aşağıya uzanır. Toprak/bloklar kazıldıkça gerçekten kaldırılır ve tünel görünür kalır.
- İlk gezegen Dünya. Sonraki açılabilir temalar: Ay, Mars ve özgün/gizemli bir gezegen. Her tema farklı blok, renk paleti, arka plan, ses, tehlike ve ödül içersin.
- Kaynaklar: kömür, demir, altın, elmas ve gezegene özel nadir kristaller. Kaynakların nadirliği ve puan değeri farklı olsun.
- Engeller: normal kaya, sert kaya, kırılabilir damarlar, lav, çöken tavan, zehirli gaz, su baskını gibi temaya uygun tehlikeler.
- Ödüller/güçlendirmeler: daha hızlı kazma, güçlü matkap, kalkan, kısa süreli hız, özel hazine odası. Patlayıcı varsa görsel uyarı ve adil etki alanı göster.
- Derinlik katmanları ilerledikçe zorlaşmalı; yeni malzeme ve tehlikeler kontrollü şekilde açılmalı.
- Ekipman geliştirme ve kalıcı ilerleme ilk prototipte basit tutulabilir; çevrimiçi oda içi dengeyi bozacak ödeme/lootbox sistemi ekleme.
- Harita üretimi deterministik seed ile yapılmalı; aynı odadaki tüm istemciler aynı başlangıç haritasını ve kaynak yerleşimini görmeli.

## Kontroller ve uyumluluk
- Masaüstü: WASD/yön tuşlarıyla yatay hareket (gerekliyse), aşağı kazma/etkileşim için belirgin tuş veya fare kontrolü.
- Mobil: yatay ekranı destekleyen dokunmatik joystick ve ayrı kazma/etkileşim butonu. Yönlendirme zorunluluğu gerekiyorsa açık ve şık bir yatay ekran uyarısı göster.
- Dokunma, kaydırma, sayfa zoom'u ve tarayıcı kaydırması oyun kontrolüyle çakışmamalı.
- Responsive canvas: oyun dünyasının koordinatları ekran çözünürlüğünden bağımsız; DPR ve resize doğru yönetilsin.
- Renk kontrastı, metin boyutu, butonların dokunma alanı ve safe-area dikkate alınsın.

## Çok oyunculu teknik kurallar
- 8 oyuncunun konumları, kazma eylemleri, blok değişiklikleri, kaynak toplama, can/tehlike, skor, derinlik, oda durumu ve maç başlangıç zamanı senkronize olmalı.
- Otoriter oyun durumu/host yetkilendirmesi kullan. Host başlatma ve maç bitirme yetkisine sahip olsun. İstemciden gelen skor ve ödül değerlerini doğrudan güvenilir kabul etme; sunucu/host doğrulaması ve eylem doğrulaması yap.
- Aynı kaynağın iki kez toplanması, aynı bloğun çelişkili biçimde kırılması, farklı seed/harita, zaman kayması ve gecikmeli paket sorunlarını önle.
- Ağ paketleri küçük ve olay tabanlı olsun; her karede tüm haritayı göndermekten kaçın. Gerekli yerde snapshot + delta yaklaşımı kullan.
- Kopma/yeniden bağlanma, host ayrılması, geç gelen oyuncu, oda dolu/kapalı, bağlantı hatası ve maç ortasında ayrılma durumlarını ele al.
- Mevcut PeerJS altyapısını incele. PeerJS P2P modelinin güvenlik/host-authority sınırlamalarını değerlendir; gerçek sunucu otoritesi yoksa bunu açıkça belgeleyip prototip için güvenilir host modeli ve sonraki sunucuya geçiş sınırı oluştur. Ücretli backend ekleme.
- Tüm oyuncular aynı senkronize geri sayımla başlamalı. Oyun bitince tüm oyuncular sonuç ekranını görebilmeli. Skor ekranı otomatik kapanmasın; oyuncu kendisi kapatsın. Oda sahibi isterse yeni tur başlatabilsin.

## Görsel kalite
- Basit prototip kutucuklarından ibaret bırakma. Neşeli, renkli, cilalı arcade görünümü; belirgin karakter silüetleri, kazma animasyonu, kırılma parçacıkları, elmas parıltısı, derinlik katmanları, yumuşak gölgeler ve okunaklı HUD.
- Görsel efektler performansı düşürmesin. Animasyonlar 60 FPS hedeflesin; zayıf telefonlarda kaliteyi kontrollü düşür.
- Harita alanı, karakterler ve bloklar çakışmasın. UI ile oyun alanı birbirini örtmesin.

## Geliştirme aşamaları
1. Depoyu ve mevcut PeerJS akışını incele; mevcut oyuna dokunmadan mimari ve risk raporu çıkar.
2. Yeni `kazi_macerasi.html` dosyasında tek oyunculu görsel prototip: yan yana 8 dikey şerit, aşağı kayan kamera, blok kazma, taş/elmas, derinlik ve skor HUD. Önce rekabetçi ekran düzenini doğrula.
3. Oda kurma/katılma ve 2 oyunculu senkronizasyon.
4. 8 oyuncu senkronizasyonu, kamera izleme ve kopma senaryoları.
5. Ortak harita ve takım modları.
6. Gezegen/katman çeşitleri, görevler, ekipman ve ses.
7. Mobil/masaüstü testleri, performans ve regresyon.

Her aşama sonunda çalışan sürüm ve test notu üret. Çalışmayan özelliği tamamlandı diye işaretleme. Otomatik test ekle; en azından harita seed eşitliği, aynı kaynağın tek kez toplanması, 8 oyuncu katılımı, oda sahibi başlatma, kamera değiştirirken simülasyonun devam etmesi, mobil resize ve yeniden bağlanma senaryolarını doğrula.

## İlk teslimat
Şimdilik bütün oyunu tek seferde yazmaya çalışma. Önce:
1. Depo inceleme raporu,
2. Yeni dosya için mimari öneri,
3. 8 oyunculu rekabetçi modun masaüstü ve mobil ekran yerleşimi,
4. Riskler ve test planı,
5. Sonra yalnızca ilk oynanabilir prototip.

Değişiklikleri yalnızca `feature/kazi-macerasi-8-player` dalında yap. `kristal_kosusu.html` dosyasının değişmediğini doğrula.