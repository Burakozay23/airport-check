![Island Airport Security](images/cover.png)

# Island Airport Security

[English](README.md) | Türkçe

Küçük, eski bir ada havalimanında güvenlik görevlisi olduğun mobil oyun. X-ray'e bak, valizleri ara, pasaportları kontrol et ve eski salonu düzgün bir havalimanına çevir.

> Oyun hâlâ yapılıyor ve Android telefonda deneniyor. "Island Airport Security" şimdilik çalışma adı. Yayınlanınca mağaza bağlantısı burada olacak.

| | | |
|:-:|:-:|:-:|
| <img src="images/xray.png" width="250" alt="X-ray bandındaki valiz"> | <img src="images/gate.png" width="250" alt="El dedektörüyle üst arama"> | <img src="images/bag-search.png" width="250" alt="Valiz aramada zarf uzatan yolcu"> |
| <img src="images/ticket.png" width="250" alt="Kimlik ve bilet kontrolü"> | <img src="images/xray-colour.png" width="250" alt="Renkli X-ray"> | <img src="images/catalogue.png" width="250" alt="Alet kataloğu"> |

## Havalimanında bir gün

1. **X-ray.** Valizler banttan geçer. Bandı durdur, şüpheli olanı etiketle.
2. **Kapı.** Dedektör öttü. Cebinde ne olduğunu bul.
3. **Valiz arama.** Etiketli valizi aç, o gün yasak olanı al, kalanı bırak.
4. **Bilet masası.** Fotoğrafı, adı, tarihi ve gideceği yeri karşılaştır. Sonra damgayı bas.
5. **Gün sonu.** Maaşını al, giderleri öde, katalogdan bir şey seç.

## Oyunda neler var?

- 6 bölümde 30 gün, sonra her biri ayrı konulu sonsuz haftalar
- Yasaklar günden güne değişir, kural kitabına bakmak gerekir
- Her birinin yüzü, kıyafeti ve huyu ayrı 100 yolcu
- Saklayacak bir şeyi olan yolcu zarf uzatabilir. Almanın bir bedeli var
- 61 yenileme adımı: daha iyi makineler, çay ocağı, akvaryum, X-ray'in üstünde uyuyan kedi
- Türkçe ve İngilizce

Oyundaki bütün ülkeler, şehirler ve havayolları uydurmadır.

## Nasıl yapılıyor?

| Bölüm | Kullanılanlar |
|---|---|
| Oyun | Unity, C#, URP |
| 3B modeller ve ses efektleri | Oyun için yazılan Python betikleriyle üretiliyor |
| Günler, kurallar, eşyalar, yazılar | Koddan ayrı JSON dosyaları |

- **Adil yolcular.** Yolcular ve valizler üretiliyor ama her birinin tek bir doğru cevabı olmalı. Testler her gün için binlerce yolcuyu kontrol ediyor.
- **Dengeli para.** Farklı oyuncu tipleri 30 gün boyunca bilgisayarda oynatılıyor. Böylece kim batıyor, kim çok hızlı zengin oluyor görülüyor.

## Durum

- [x] X-ray, kapı, valiz arama ve bilet masası
- [x] Para, yenileme ve kayıt
- [x] 30 gün ve sonsuz haftalar
- [ ] Telefonda deneme
- [ ] Google Play
- [ ] App Store

Kaynak kodu herkese açık değil. © 2026 Burak Özay, tüm hakları saklıdır.
