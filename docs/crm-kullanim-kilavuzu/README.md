# Dentaliva CRM Kullanım Kılavuzu

> **Site yönetim paneli (Sanity Studio) için özel kullanım kılavuzu** — 2026-12-07 itibarıyla günceldir.
> Ekran görüntüleri Türkçe (dentaliva.com) stüdyosundan alınmıştır; diğer iki stüdyo aynı arayüzü kullanır, yalnızca dili farklıdır.

Siteye yeni içerik girmenin, düzenlemenin ve yayınlamanın tek yolu bu paneldir. Klinik çalışanları ("CRM" dediğimiz şey budur) buradan tedavi, hekim, şube, blog, SSS ve tüm site metinlerini yönetir; kod yazmadan.

---

## İçindekiler

1. [Adresler ve giriş](#1-adresler-ve-giriş)
2. [Arayüz turu](#2-arayüz-turu)
3. [Temel kavramlar (önce bunları okuyun)](#3-temel-kavramlar)
4. [Site Ayarları](#4-site-ayarları)
5. [Ana Sayfa](#5-ana-sayfa)
6. [Tedaviler](#6-tedaviler)
7. [Hekimler](#7-hekimler)
8. [Şubeler](#8-şubeler)
9. [Klinik Fotoğrafları](#9-klinik-fotoğrafları)
10. [SSS](#10-sss)
11. [Hasta Yorumları](#11-hasta-yorumları)
12. [Blog](#12-blog)
13. [Etkinlikler](#13-etkinlikler)
14. [Yasal Sayfalar](#14-yasal-sayfalar)
15. [Yönlendirmeler](#15-yönlendirmeler)
16. [Site Metinleri](#16-site-metinleri)
17. [Sık yapılan işler — adım adım tarifler](#17-sık-yapılan-işler)
18. [Doğrulama mesajları sözlüğü](#18-doğrulama-mesajları-sözlüğü)
19. [Sık sorulan sorular](#19-sık-sorulan-sorular)

---

## 1. Adresler ve giriş

Site **üç dilde, üç ayrı adreste** yayında. Her sitenin kendi yönetim paneli vardır; her panel **tek dil** düzenler:

| Site | Adres | Panel (CRM) adresi | Düzenlenen dil |
|---|---|---|---|
| dentaliva.com (Türkiye) | www.dentaliva.com | **dentaliva.sanity.studio** | Türkçe |
| dentaliva.eu (uluslararası) | www.dentaliva.eu | **dentaliva-eu.sanity.studio** | English |
| dentaliva.nl (Hollanda) | www.dentaliva.nl | **dentaliva-nl.sanity.studio** | Nederlands |

**Giriş:** Panel adresini tarayıcıda açın; Sanity hesabınızla (Google veya e-posta) oturum açın. Hesabınızın projeye davet edilmiş olması gerekir — davet gelmediyse site yöneticinize söyleyin.

> 💡 Türkçe içerik girecekseniz **dentaliva.sanity.studio**'yu kullanın. İngilizce sitenin içeriği **yalnızca** -eu panelinden görünür; TR panelinde İngilizce kutuları bilinçli olarak gizlidir (bkz. [§3 Dil sistemi](#31-üç-site-üç-dil)).

---

## 2. Arayüz turu

![Arayüz genel bakışı](ekran-goruntuleri/01-genel-bakis.png)

Ekran üç bölgeden oluşur:

- **Sol menü (Dentaliva listesi):** Yönetilebilecek her şey burada. En üstte üç "tekil" sayfa (Site Ayarları, Ana Sayfa, Site Metinleri — bunların her sitede **tek bir** kopyası vardır, yenisi eklenemez), altında içerik listeleri.
- **Orta sütun:** Seçtiğiniz bölümün kayıt listesi (tedavi adı, URL'si ve kaç bölüm içerdiği gibi kısa bilgilerle).
- **Sağ bölge:** Seçili kaydın düzenleyicisi. Alanlar form mantığıyla dizilir; bazı belgelerde üstte sekmelere ayrılır (ör. Tedavi sayfasında **Temel / İçerik / SSS & Hekimler / SEO**).

Üst çubukta sağda: **Drafts** (mevcut sürüm görünümü), genel **arama** (büyüteç — tüm kayıtlarda ad ile arar), bildirim ve hesap menüsü.

---

## 3. Temel kavramlar

### 3.1 Taslak ve Yayınlama

![Yayınlama rozetleri](ekran-goruntuleri/03-tedavi-editor-temel.png)

Her kaydın iki kopyası vardır: **Published** (yayında olan) ve **Draft** (taslak, yalnızca panelde görünür).

- Bir kaydı düzenlediğinizde değişiklik **taslağa** yazılır; site henüz değişmez.
- Kayıt listelerinde **yeşil nokta**, yayında olmayan bir değişiklik (taslak) olduğunu gösterir.
- Değişiklikleri siteye göndermek için sağ alttaki **Publish** düğmesine basın. Publish'e basmadan sekmeyi kapatırsanız değişiklik taslakta güvende kalır, kaybolmaz.
- Yayınlamadan önceki hâline dönmek isterseniz düzenleyicinin sağ üstündeki **⋯ (more options) → Discard changes** ile taslak değişikliklerini geri alırsınız. Hiç yayınlanmamış bir kaydı "discard" ederseniz kayıt tamamen silinir.
- Düzenleyicinin en altındaki **"Edited … ago"** satırı kaydın son düzenlenme zamanını, üstteki **Published / Draft** rozetleri ise hangi sürümde olduğunuzu gösterir.

### 3.2 Üç site, üç dil

- Her panel yalnızca **kendi dilinin** metin kutusunu gösterir; diğer dil kutuları bilinçli olarak gizlidir. Bu, formu sadeleştirmek içindir — gizli kutulardaki eski veriler silinmez, gerektiğinde geri açılabilir.
- Girdiğiniz dil kutusu **zorunludur** — boş bırakamazsınız ("Bu alan zorunludur" uyarısı alırsınız).
- eu/nl sitelerinde zengin metin alanları (blog ve şube metni) **opsiyoneldir**: İngilizce metin girilmezse site o bölümde Türkçe metni gösterir (yedekleme/fallback davranışı).

### 3.3 Görseller

- Her görselde **alt metin (alt) zorunludur** — hem erişilebilirlik hem Google için. Görselin neyi gösterdiğini bir cümlede yazın (ör. "Avcılar şubesinin dış cephesi").
- İdeal boyut **1080×1080 (kare)** klinik fotoğraflarıdır; kapak/hero görselleri için yatay kare de uygundur. Bulanıklaştırılmış önizleme (hızlı yüklenme) sistem tarafından otomatik üretilir.
- Görseli sürükleyip köşelerinden kırpabilirsiniz (hotspot özelliği açık).

### 3.4 URL (slug) alanı

- Her sayfanın adresi küçük harf, rakam ve tire ile yazılır: `periodontoloji` → `dentaliva.com/hizmetlerimiz/periodontoloji`.
- **Generate** düğmesi adı/başlığı otomatik adrese çevirir.
- Yayınlamış olduğunuz bir kaydın URL'sini **sonradan değiştirmeyin**; değişiklik zorunluysa eski adres için bir **Yönlendirme (301)** kaydı ekleyin (bkz. [§15](#15-yönlendirmeler)).

### 3.5 Yayınladıktan sonra site ne zaman güncellenir?

Site **statik** olarak yayınlanır: Publish'e bastığınızda içerik veritabanına kaydedilir ama **site anında değişmez**. Değişikliğin siteye yansıması için sitenin yeniden derlenmesi (build) gerekir.

**İyi haber: derlemeyi artık siz kendiniz tetikleyebilirsiniz** — sol menüdeki **"Yayına Al"** sekmesiyle:

1. Yayın işiniz bitince **Yayına Al** sekmesini açın.
2. **Siteler:** hangi siteler güncellenecekse işaretleyin (Dentaliva TR / EU / NL — içeriği hangi panelde düzenlediyseniz o site).
3. **Ortam:** 
   - **Staging (test)** — tek tıkla derlenir; önce buradan kontrol edin (test adresi: `dentaliva-com-staging.dentaliva.workers.dev`).
   - **Prod (canlı site)** — tıkladıktan sonra GitHub sizi onaya alır: açılan bağlantıdan **onay verin**, derleme başlar ve canlı site güncellenir.
4. Durum ekranda canlı gösterilir (Bekleniyor → Çalışıyor → Tamamlandı ✓); "GitHub Actions çalıştırmasını aç" bağlantısından detayları görebilirsiniz.

> 💡 Pratik akış: içerik düzenle → Publish → **Yayına Al → Staging** → staging adresinde kontrol et → doğruysa **Yayına Al → Prod → GitHub'da onayla**.

> Yani "yayınladım ama sitede görünmüyor" durumu bundan böyle **derlemeyi siz tetiklemediğinizde** olur — Yayına Al sekmesini kullanın.

---

## 4. Site Ayarları

Sol menüde **Site Ayarları** — sitenin ortak bilgileri. Üç alanda zorunlu, gerisi opsiyonel:

| Alan | Ne işe yarar |
|---|---|
| **Telefon** | Hero'daki "bizi arayın" kartı, şube kartları, footer — sitenin her yerindeki telefon. Biçim örneği: `+90 212 555 54 82` |
| **E-posta** | İletişim kartı ve footer |
| **WhatsApp numarası** | Uluslararası biçim, boşluksuz: `905308405482` (başında `+` yok). Boşsa WhatsApp butonu sitede görünmez |
| **Site adı** | Varsayılan "Dentaliva" |
| **Adres / Çalışma saatleri** | Footer ve iletişim blokları |
| **Sosyal medya** | Platform + adres satırları; footer'daki "Bizi takip edin" sütununu besler. Instagram/Facebook/YouTube adresleri `https://…` tam adres olmalı |

---

## 5. Ana Sayfa

Sol menüde **Ana Sayfa** — tekil kayıttır. Anasayfanın her bölümü bu tek formda, yukarıdan aşağıya sıralıdır. **Altın kural: bir alanı boş bırakırsanız o bölüm sitede hiç görünmez; içerik silinmez, istediğinizde doldurup tekrar açarsınız.**

### 5.1 Hero (en üst bölüm)

![Ana Sayfa düzenleyici — Hero](ekran-goruntuleri/06-ana-sayfa-editor.png)

- **Üst etiket:** Başlığın üstündeki kısa satır (ör. "İleri Diş Hekimliği Gülüş Tasarımıyla Buluşuyor").
- **Başlık:** Anasayfanın ana cümlesi — sitenin en görünür metni.
- **Alt başlık / Gövde metni:** Başlığı destekleyen 1-2 cümle.
- **Görsel:** Tam ekran zemin fotoğrafı (dolmadığında sitenin kendi varsayılan görseli kullanılır).
- **Sağ kart görselleri (0-2):** Slayt tasarımında başlığın sağındaki küçük fotoğraf kartları. Boşsa bölüm tek büyük fotoğraf gibi davranır.

### 5.2 Hero banner'ları (otomatik geçişli slaytlar)

![Hero banner'ları ve geçiş süresi](ekran-goruntuleri/07-ana-sayfa-bannerlar.png)

Birden fazla **banner** girerseniz hero bunlar arasında otomatik geçiş yapar (ok ve nokta yoktur; ziyaretçi fare ile üzerine gelirse geçiş durur; "hareketi azalt" seçili cihazlarda dönmez).

- **En fazla 5 banner.** Listede her banner, kendi başlığı ve tasarım adıyla görünür.
- **Banner geçiş süresi (saniye):** 3-15 arası bir değer girin (önerilen: **5**). Yalnızca 2 ve daha fazla banner varken etkilidir.
- **Add item** ile yeni banner eklersiniz. Her banner'da önce **Tasarım versiyonu** seçilir; forma yalnızca o versiyonun alanları gelir:

| Versiyon | Görünüm | Bu versiyonda doldurulacak alanlar |
|---|---|---|
| **Split — başlık + sağ fotoğraf kartları** (mevcut tasarım) | Solda metin, sağda 1-2 kart | Üst etiket, Başlık, Gövde metni, **Sağ kart görselleri (0-2)** |
| **Tam ekran — v1 full-bleed fotoğraf + zoom** | Ekrana yayılan tek foto | Üst etiket, Başlık, Gövde metni, **Arka plan fotoğrafı (zorunlu)** |
| **Medilo — beyaz kart + tam ekran fotoğraf** | Foto üzerinde büyük beyaz kart | Üst etiket, Başlık, Gövde metni, **Arka plan fotoğrafı (zorunlu)**, **Vurgulu kelime** (başlıkta geçen bir kelime — altın renkle altı çizilir; başlıkta geçmiyorsa etkisizdir), **Kart bilgi başlığı** (altına telefon satırı Site Ayarları'ndan otomatik eklenir) |

- Banner satırında **kırmızı ünlem** görüyorsanız o banner'da eksik/yanlış bir alan var demektir — banner'ı açıp hatayı görün (ör. "Tam ekran" seçiliyse arka plan fotoğrafı zorunludur).
- Banner'ları sol tarafındaki tutamaçtan (⋮⋮) sürükleyerek sıralayabilirsiniz.

### 5.3 Diğer ana sayfa bölümleri

| Alan | Ne yapar | Sınır |
|---|---|---|
| **Hızlı hizmet bağlantıları** | Header'daki hızlı hizmet şeridi (bazı sitelerde ticker) | — |
| **Güven şeridi** | Hero altındaki puan/gösterge bandı: Puan (ör. "4,6"), Puan etiketi ("Google Değerlendirmeleri") + **en fazla 3** gösterge (Değer + Etiket; ör. "300+ / Gerçek Vaka"). Tamamen boşsa bölüm çıkmaz. Yalnızca doğrulanabilir sayılar girin | 3 gösterge |
| **Tedavi yolları** | "İhtiyaca göre" kartları (ör. "Eksik dişimi yerine koymak istiyorum"). Kart başlığı = ihtiyaç cümlesi, alt satır = teknik terim (ör. "İmplant Tedavisi"), görsel + kartın gittiği tedavi sayfası | 4 kart |
| **Hakkında bölümü** | Başlık + metin + **Fayda maddeleri** (numaralı liste, en fazla 6) + fotoğraf | — |
| **İstatistik rozetleri** | Hakkında fotoğrafının alt kenarındaki rozetler (ör. "13+ / Yıllık Deneyim") | 2 rozet |
| **Fotoğraf galerisi** | Galeri sayfasının tamamı; ana sayfada ilk 5'i görünür | 24 foto |
| **Ana sayfa galeri seçkisi** | Ana sayfada gösterilecek özel seçki (ilki büyük kare olur). Boşsa galerinin ilk 5'i kullanılır | 5 foto |
| **Önce/Sonra galerisi** | Hasta izinli önce/sonra görselleri — dolunca galeri sayfasında sekme filtresi açılır | 24 çift |
| **Önce/Sonra vakalar** | Anasayfadaki sürüklenebilir karşılaştırma kartları (Önce + Sonra fotoğrafı, başlık, açıklama, **Vaka künyesi** — örn. "İmplant + Zirkonyum Kron", ilgili hizmet, Gizle işareti) | 12 vaka |
| **Ön değerlendirme formu** | Formun giriş adımları (**en fazla 3**) + destek notu | — |
| **Ekip bölümü** | Vitrin hekimleri (**en fazla 4** — boşsa hekim listesinin ilk 4'ü) + bölüm metinleri + "Ekibimizle Tanışın" buton etiketi | 4 hekim |
| **Seyahat ve konaklama** | Planlama maddeleri (en fazla 8) + görsel | — |
| **Tedavi sonrası bakım** | "Normal iyileşme belirtileri" (en fazla 5), "Bize ulaştırılması gereken durumlar" (en fazla 5), iletişim notu | — |
| **Karar modülleri** | İmplant / gülüş tasarımı karar kartları (**en fazla 2**): üst etiket, başlık, açıklama, görsel veya **YouTube video kimliği** (hekim açıklaması videosu), **en fazla 3 seçenek kartı**, modülün ana linki, Gizle | 2 modül |
| **Nasıl işler** | Süreç adımları (başlık + kısa açıklama) | 6 adım |
| **CTA bandı** | Sayfa sonundaki randevu bandı: başlık, metin, güven satırı (gizlilik/yanıt notu) | — |
| **Gizlenen bölümler** | Listeden bölüm seçerseniz o bölüm anasayfada **gösterilmez** (içeriği silinmez). Tümünü geri açmak için listeyi boşaltın | — |

---

## 6. Tedaviler

![Tedaviler listesi](ekran-goruntuleri/02-tedaviler-listesi.png)

Listedeki her satır bir tedavi sayfasıdır; alt bilgi satırı URL'yi ve kaç içerik bölümü olduğunu gösterir. Tedavi düzenleyicisi dört sekmeden oluşur:

### Temel sekmesi

![Tedavi düzenleyici — Temel](ekran-goruntuleri/03-tedavi-editor-temel.png)

- **Tedavi adı** ve **URL** (Generate ile adresden otomatik üretir).
- **Özet:** Sayfa başındaki giriş paragrafı (2-4 cümle; anahtar kelimeyi doğal biçimde taşıması yeterli).
- **Kapak görseli:** Liste kartında ve sayfa hero'sunun sağ tarafındaki "flama" arka planda kullanılır. 1080×1080 klinik karesi önerilir.

### İçerik sekmesi — sayfanın ana gövdesi

![İçerik bölümleri](ekran-goruntuleri/04-tedavi-icerik-bolumleri.png)

**İçerik bölümleri** alanına bölümleri sırayla eklersiniz (Add item). Standart yapı **4-6 bölüm**, bu sırayla:

1. **Nedir / Neye Bakar?** — 2-3 madde
2. **Belirtileri / Kimlere Uygulanır?** — 2-4 madde
3. **Nasıl Yapılır?** — 2-4 madde
4. **Fiyatlar** — madde yok, 1 paragraf (Giriş metni + Fiyat notu)
5. **Genel Sağlık / Sonrası** — 1-2 madde

Her bölümde:

- **Bölüm başlığı** (zorunlu — **başlıksız bölüm sayfada hiç görünmez!** Soru biçiminde yazın: "Nasıl Yapılır?")
- **Giriş metni:** 2-4 cümlelik bölüm girişi. 800 karakterden uzunsa sayfada okuma kolonu olarak basılır.
- **Alt maddeler:** Her madde = kısa başlık + 1 kısa paragraf (3-6 cümle). Standart bölüm başına 2-4 madde.
- **Bölüm fotoğrafı:** 1080×1080 klinik karesi.
- **Görünüm:** Genelde **boş bırakın** — sayfa düzeni içerikten otomatik seçilir. Sabit seçerseniz kural dışına gider (bilerek tasarım değiştirmek isterseniz: Mozaik / Kadran / Lacivert bant / Kapanış bandı / Okuma kolonu / Ortalanmış mola).

**Kompozisyon otomatiği** (Görünüm boşken madde sayısı düzeni belirler):

| Bölümdeki madde sayısı | Sayfadaki görünüm |
|---|---|
| 2 madde | Lacivert vurgu bandı (foto sağda) |
| 3+ madde | Mozaik (foto sağ üst hücrede) |
| 4 madde | Kadran (foto bandı + 2×2 kadranda maddeler) |
| 1 madde | Kapanış bandı (tam kanat foto üzerinde metin) |
| 0 madde (yalnız giriş metni) | Okuma kolonu (uzun metin) veya ortalanmış mola (kısa metin) |

Listedeki her bölüm satırı bu düzeni önizleme olarak gösterir (ör. "**3 madde · mozaik**", "**sabit: quad · 4 madde · kadran**" — "sabit:" ön eki görünümün elle seçildiğini anlatır).

> ⚠️ **"Açıklama (eski düz metin)" alanına içerik YAZMAYIN.** Eski kayıtlardan kalan bir alandır; "İçerik bölümleri" doluysa sayfada görünmez. Yeni içerik her zaman İçerik sekmesinden girilir.

![Bölüm düzenleyicisi](ekran-goruntuleri/05-bolum-detay.png)

Sınırlar: en fazla 8 bölüm, bölüm başına en fazla 8 madde (aşarsanız "Standart 4-6 bölümdür — daha uzun sayfa taranmaz" uyarısı alırsınız).

### SSS & Hekimler sekmesi

- **SSS:** Sayfa sonundaki akordeona girecek soruları buradan seçersiniz (sorular önce **SSS** listesinde tanımlı olmalı; bkz. [§10](#10-sss)). Standart: 5-7 soru. Google yapılandırılmış verisine otomatik girer.
- **İlgili hekimler:** Veri girilirse SSS'nin üstünde hekim kartları görünür (opsiyonel).

### SEO sekmesi

- **Meta başlık:** Google'da görünen mavi başlık — **60 karakteri aşan başlıklar kısaltılır**.
- **Meta açıklama:** Google'da başlığın altındaki gri metin — **160 karakteri aşan açıklamalar kısaltılır**.
- **Arama motorlarına kapat:** Nadiren kullanılır (sayfayı Google'dan gizler).
- **Canonical URL:** Yalnızca uzman kararıyla, başka adrese yönlendirme gerektiğinde doldurulur.
- Boş bırakılırsa sayfa başlık/özetten otomatik SEO üretir — çoğu durumda bu yeterlidir.

---

## 7. Hekimler

**Hekim** kayıtları hekim detay sayfalarını ve her sayfadaki hekim kartlarını besler.

| Alan | Not |
|---|---|
| **Ad Soyad** | Zorunlu |
| **URL** | Adresden otomatik üretilebilir |
| **Unvan** | Örn. "Dt.", "Protez Diş Tedavisi Uzmanı" |
| **Fotoğraf** | Kare portre; alt metin zorunlu |
| **Özgeçmiş** | Düz metin. Satır başında kısa etiket kullanırsanız sitede başlığa dönüşür: `- Yayınlar`, `- Üyelikler`, `- Katılınan Kurslar`, `Lisans: …`, `Adres 1: …` gibi. Uzun paragraf satırları başlık sanılmaz |
| **Uzmanlık tedavileri** | Hekimi tedavilere bağlar — tedavi sayfasındaki "İlgili hekimler" ve hekim sayfasındaki tedavi rozetleri bu bağdan gelir. Çift yönü de doldurun: hekime tedavi ekleyin **ve** tedavinin "İlgili hekimler" alanına hekimi ekleyin |
| **SEO** | Genelde boş bırakılır |

---

## 8. Şubeler

| Alan | Not |
|---|---|
| **Şube adı / URL** | Zorunlu |
| **Adres** | Zorunlu, tam adres |
| **Telefon** | Zorunlu; biçim: `+90 212 555 54 82` (yanlış biçimde "Geçerli bir telefon girin" uyarısı alırsınız) |
| **Çalışma saatleri** | Serbest metin |
| **Google Maps bağlantısı** | "Yol Tarifi" butonunun gittiği normal maps adresi |
| **Harita gömme bağlantısı** | Sayfa içi harita için: Google Maps'te şubeyi açın → **Paylaş → Bir yeri gömme → HTML'yi kopyala** → `src="…"` içindeki adresi buraya yapıştırın. Boşsa koordinat tabanlı harita kullanılır |
| **Şube metni** | Zengin metin (Normal / Başlık h2 / Alt başlık h3). Sayfada **her h3 bantlı bir bölüme** dönüşür; başlıklar cümle gibi yazılsın. Boşsa bölüm render edilmez |
| **Konum (Enlem/Boylam)** | Harita yedeği için koordinatlar |
| **Görsel** | Şubenin bina/dış cephe fotoğrafı |
| **Şube foto galerisi** | Klinik Fotoğrafları kütüphanesinden seçilir, **en fazla 8**. İlk 3 fotoğraf şube listeleme kartında görünür; galeri boşsa yukarıdaki Görsel kullanılır |

---

## 9. Klinik Fotoğrafları

Fotoğraf **kütüphanesidir**: bir fotoğrafı bir kez yükler, birçok şube/etkinlik ona referans verir.

- **Fotoğraf + alt metin** (zorunlu) ve **Kategori** seçersiniz: Dış Görünüm, Resepsiyon, Bekleme Alanı, Tedavi Odası, Sterilizasyon, Cihaz ve Teknoloji, Ekip, Diğer.
- Şube galerisine fotoğraf eklerken bu kayıtların listesinden seçersiniz — aynı fotoğraf birden çok şubede kullanılabilir, diskte tek kopya tutulur.
- Listede başlık olarak **alt metin** görünür; bu yüzden alt metinleri açıklayıcı yazın ("Tedavi odası 2, Avcılar").

---

## 10. SSS

Site geneline serpilen soru-cevap deposu (tedavi sayfaları, anasayfa).

| Alan | Ne yapar |
|---|---|
| **Soru / Cevap** | Zorunlu. Sorular hasta diliyle, cevaplar 2-4 cümle |
| **Sıralama** | Küçük sayı önce gelir (varsayılan 0). Tedavi sayfasındaki akordeon bu sırayla dizilir |
| **Anasayfada göster** | İşaretliler anasayfa SSS bölümüne de düşer; işaretsizler yalnız bağlı oldukları tedavi sayfalarında görünür |
| **Gizle** | İşaretlenince siteden tamamen düşer ama kayıt silinmez (mevsimsel/geçici sorular için) |

Bir soruyu bir tedaviye bağlamak için tedavinin **SSS & Hekimler** sekmesindeki SSS alanına ekleyin.

---

## 11. Hasta Yorumları

| Alan | Ne yapar |
|---|---|
| **Yorum sahibi / Yorum** | Zorunlu. Yorum, sitedeki dilde yazılmalı |
| **Puan** | 1-5 arası; varsayılan 5 |
| **Kaynak** | Google / YouTube / Web |
| **YouTube video kimliği** | Formda görünmez (sistem alanı). Video yorumları ekibin CMS tarafından eklenir; doluysa yorum anasayfa video bölümüne düşer |
| **Gizle** | Her iki bölümden de düşer, kayıt kalır |

> Gerçek hasta yorumlarını Google'dan birebir kopyalayın; uydurma yorum/yıldız girmeyin (hukuki ve SEO riski).

---

## 12. Blog

![Blog düzenleyici](ekran-goruntuleri/08-blog-editor.png)

| Alan | Not |
|---|---|
| **Başlık / URL / Özet** | Özet, liste kartlarında görünür |
| **İçerik** | Zengin metin. Sitede **her Başlık (h2) altın çizgili marka bandına**, alt başlıklar (h3) bant içinde alt başlığa dönüşür. Uzun yazıları h2'lerle bölümlere ayırın — düz duvar metin bantlanamaz |
| **Kapak görseli** | Liste ve detay hero'su; alt metin zorunlu |
| **Yayın tarihi** | Yeni yazıda **otomatik dolar**; genelde dokunmayın. İleri tarih girerseniz yazı yayında görünür ama "yeni" sıralamasında ileri tarihe göre dizilir |
| **Yazar** | Hekim listesinden seçilir; detayda yazar satırı olarak görünür |

Yazıyı yayınlamak için Publish; blog listesi `dentaliva.com/blog`'da otomatik güncellenir (derleme sonrası).

---

## 13. Etkinlikler

Klinik etkinlikleri (konferanslar, gülüş buluşmaları) — sitede yaklaşanlar öne çıkar, geçmişler arşive düşer.

- **Durum:** "Yaklaşan Etkinlik" / "Geçmiş Etkinlik" seçimi (etkinlik geçince buradan "Geçmiş" yapın).
- **Etkinlik tarihi:** Sayfada site dilinde görüntülenir (ör. "12 Mart 2026").
- **Konum:** Şehir + ülke.
- **Özet / Kapak görseli / İçerik:** Kart ve detay sayfası.
- **Etkinlik fotoğrafları:** Geçmiş etkinliklerin "oradaydık" arşivi; detayda lightbox galeri olarak açılır.

---

## 14. Yasal Sayfalar

Gizlilik politikası, KVKK aydınlatma metni vb. — **Başlık + URL + Metin** (düz çok satırlı metin; zengin biçim yok). Metin güncellemelerini hukuk ekibinin son onayladığı hâliyle girin.

---

## 15. Yönlendirmeler

Eski adresleri yeni adreslere bağlayan 301 yönlendirmeleri. **Ne zaman:** bir sayfanın URL'si değiştiğinde, silinen sayfanın yerine başka sayfa açıldığında, dıştan gelen yanlış yazılmış kampanya adreslerini düzeltmek için.

| Alan | Kural |
|---|---|
| **Eski yol** | `/hizmetler/eski-implant` gibi, `/` ile başlayan site içi yol |
| **Yeni yol veya adres** | Ya site içi yol (`/hizmetlerimiz/implant-tedavisi`) ya da tam `https://` adresi |
| **Kalıcı (301)** | Varsayılan açık kalır (arama motoru sıralamasını yeni adrese taşır) |

---

## 16. Site Metinleri

![Site Metinleri](ekran-goruntuleri/09-site-metinleri.png)

Sitenin **arayüz dilini** yöneten tekil sayfa: buton etiketleri, bölüm başlıkları, footer ve menü. Tedavi/hekim gibi içerik değildir; sitenin "cümle kalıpları"dır.

| Bölüm | İçindekiler |
|---|---|
| **Footer başlıkları** | İletişim / Hızlı erişim / Takip sütunlarının başlıkları |
| **Sayfa içi bölüm başlıkları** | Tüm sayfalardaki bölüm başlıkları: "İlgili hekimler", "Hasta yorumları", "Sıkça sorulan sorular", galeri başlık/üst etiketleri, anasayfa bölüm başlıkları (Hizmetlerimiz, Tedavi yolları, Nasıl işler, Seyahat, Aftercare, Üç klinik, Önce/Sonra…), 404 metinleri |
| **Hero güven satırı** | Hero'daki kuruluş/deneyim/Google puanı satırı |
| **SSS bölümü (ana sayfa)** | Üst etiket, destek metni, buton metni ve hedefi (ör. `/iletisim`) |
| **Arayüz metinleri** | Buton etiketleri: galeri lightbox, Önce/Sonra rozetleri, menü "tümünü gör", **Randevu butonu**, tedavi sayfası orta molası, şube "Detay" bağlantısı, blog okuma bağlantısı, etkinlik detay bağlantısı |
| **Tedaviler menüsü** | Header'daki Tedaviler açılır menüsünün sütunları: her grup = başlık (opsiyonel) + tedavi seçkisi. **Bir grup en az bir başlık ya da tedavi içermelidir**; menü tamamen boşsa Tedaviler bağlantısı açılmaz, düz bağlantı olur |

---

## 17. Sık yapılan işler

### Yeni tedavi sayfası ekleme
1. Sol menü → **Tedaviler** → sağ üst **+ (Create new document)** → Tedavi.
2. Adı girin → URL alanında **Generate**.
3. Özet + kapak görseli (Temel).
4. İçerik sekmesi → standart 4-6 bölümü ekleyin (bkz. [§6](#6-tedaviler)).
5. SSS & Hekimler sekmesi → ilgili soruları ve hekimleri seçin.
6. **Publish** → site ekibine haber verin (derleme sonrası yayına girer).

### Tedaviye bölüm eklemek
Tedavi → İçerik sekmesi → **Add item** → başlığı soru biçiminde yazın → gerekirse giriş metni + 2-4 madde + fotoğraf → Publish.

### Anasayfaya hero banner eklemek
Ana Sayfa → Hero → **Hero banner'ları** → **Add item** → Tasarım versiyonu seçin → yalnız o versiyonun alanlarını doldurun → geçiş süresini kontrol edin → Publish. En fazla 5 banner.

### Anasayfada bir bölümü geçici gizlemek
Ana Sayfa → en alttaki **Gizlenen bölümler** listesinden bölümü seçin → Publish. Geri açmak için listeden çıkarın.

### Blog yazısı yayınlamak
Blog → **+** → başlık → Generate → özet → İçerik'i h2/h3 başlıklarla bölünerek yazın → kapak görseli + yazar → Publish.

### Şubeye fotoğraf eklemek
Önce **Klinik Fotoğrafları** → **+** → fotoğrafı yükleyin, alt metin + kategori girin, Publish. Sonra **Şubeler** → ilgili şube → **Şube foto galerisi** → Add item → o fotoğrafı listeden seçin → şubeyi Publish.

### URL değişikliği sonrası eski adresi korumak
**Yönlendirmeler** → **+** → Eski yol: `/eski-adres`, Yeni yol: `/yeni-adres` → Publish.

---

## 18. Doğrulama mesajları sözlüğü

Panelde kırmızı mesaj gördüğünüzde kayıt **yayımlanamaz**. Anlamları:

| Mesaj | Anlamı / Çözüm |
|---|---|
| "Bu alan zorunludur" | O dilin metin kutusu boş — doldurun |
| "URL zorunludur." | URL alanı boş — **Generate** ile üretin |
| "URL yalnızca küçük harf, rakam ve tire içerebilir." | URL'de boşluk/büyük harf/Türkçe karakter olmaz — Generate kullanın |
| "Alt metin zorunludur" | Görselin alt metnini yazın |
| "Bölüm başlığı zorunlu — başlıksız bölüm sayfada görünmez." | Bölümün başlığını girin (soru biçiminde) |
| "Standart 4-6 bölümdür — daha uzun sayfa taranmaz." | 8 bölümden fazlası eklenemez; bölümleri birleştirin |
| "Standart bölüm başına 2-4 maddedir — fazla maddeler hücreleri boşaltır." | Bölümdeki madde sayısını 8'in altında tutun |
| "En fazla 5 hero banner girilebilir." | Banner sayısını azaltın |
| "Bu versiyonda arka plan fotoğrafı zorunludur." | Tam ekran/Medilo banner'da fotoğraf yükleyin |
| "Geçerli bir telefon girin (örn. +90 212 555 54 82)" | Telefon biçimini düzeltin |
| "Hedef zorunludur" / "Hedef \"/\" ile başlamalı veya https:// adresi olmalı" | Yönlendirme hedefini düzeltin |
| "Grup en az bir başlık ya da tedavi içermeli." | Tedaviler menüsündeki grubu boş bırakmayın |
| "60 karakteri aşan başlıklar arama sonuçlarında kısaltılır" (sarı uyarı) | SEO meta başlığı kısaltmanız önerilir |
| "160 karakteri aşan açıklamalar kısaltılır" (sarı uyarı) | SEO meta açıklamasını kısaltın |

---

## 19. Sık sorulan sorular

**Yayınladım ama sitede görünmüyor.**
Site derlenene kadar değişiklik yansımaz (bkz. [§3.5](#35-yayınladıktan-sonra-site-ne-zaman-güncellenir)). Publish rozetlerinin yeşil olduğunu (yayınlandığını) doğrulayın, sonra site ekibine derleme için haber verin.

**İngilizce/Nederlands kutularını göremiyorum.**
Normal — her panel tek dil gösterir. eu içeriği için dentaliva-eu.sanity.studio, nl içeriği için dentaliva-nl.sanity.studio'yu kullanın.

**Tedavide eski "Açıklama (eski düz metin)" alanı ne?**
Eski kayıtlardan kalan alandır; İçerik bölümleri doluysa **görünmez**. Kullanmayın.

**Bölümü ekledim ama sayfada yok.**
En sık neden: **bölüm başlığı boş** (başlıksız bölüm basılmaz). İkinci neden: derleme yapılmadı.

**Önce/Sonra fotoğrafları nereden gelir?**
Hasta **izni** alınmış gerçek tedavi fotoğrafları. İzinsiz/örnek görsel kullanmayın; vakaların künyesini (tedavi adı) mutlaka yazın.

**Google puanını/yorum sayısını kendim yazabilir miyim?**
Yalnızca Google Business profilinizde **gerçekten görünen** değerleri girin. Güven şeridi doğrulanabilir göstergeler içindir.

**Bir hekimi tedavi sayfasına nasıl eklerim?**
Hekimin kaydındaki "Uzmanlık tedavileri"ne tedaviyi ekleyin **ve** tedavinin "İlgili hekimler" alanına hekimi ekleyin (çift yönlü bağ).

**Yanlışlıkla bir şey sildim.**
Publish etmediyseniz hiçbir şey kaybolmamıştır (taslakta kaldı). Publish ettiyseniz de önceki sürüm panelden geri getirilebilir — hemen site ekibine bildirin.

---

*Kılavuz: Dentaliva site projesi · Studio şema sürümü: 2026-12 · Ekran görüntüleri TR panelinden alınmıştır. İçerik değişikliği yaptığınızda bu belge güncellenmelidir.*
