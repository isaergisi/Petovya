# Petovya

Veteriner klinikleri ve evcil hayvan sağlığı için dijital hizmetler.

Petovya, kendine ait web sitesi olmayan küçük veteriner kliniklerine hızlı, mobil öncelikli ve dürüst bir web varlığı kazandırmayı hedefliyor. Bu depo, projenin ilk adımı olan **Denizli pilotunu** içeriyor.

## Denizli pilotu

`ornek-siteler/` klasöründe Denizli'deki beş veteriner kliniği için hazırlanmış tek dosyalık örnek siteler var. Her site aynı tasarım sistemini paylaşıyor, ama paleti, yazı tipleri ve ana sayfadaki etkileşimi kliniğin kişiliğine göre farklı.

| Klinik | Dosya |
|---|---|
| Vetripol Veteriner Kliniği | [`ornek-siteler/vetripol/index.html`](ornek-siteler/vetripol/index.html) |
| Hiera Veteriner | [`ornek-siteler/hiera/index.html`](ornek-siteler/hiera/index.html) |
| Cimihav Veteriner Muayenehanesi | [`ornek-siteler/cimihav/index.html`](ornek-siteler/cimihav/index.html) |
| PetPlus Veteriner Kliniği | [`ornek-siteler/petplus/index.html`](ornek-siteler/petplus/index.html) |
| Yenişehir Koşuyolu Veteriner Kliniği | [`ornek-siteler/kosuyolu/index.html`](ornek-siteler/kosuyolu/index.html) |

> **Bunlar örnek tasarımlardır.** Kliniklerin onayı alınmadan hazırlandılar ve yayında değiller. Her sayfanın en üstünde "Örnek tasarım" şeridi ve arama motorlarını dışarıda tutan `noindex` etiketi var.

### İlkeler

- **Önce arama.** Ziyaretçi çoğunlukla telefondan ve endişeyle geliyor. "Hemen Ara" ve "WhatsApp'tan Yaz" butonları mobilde kaydırırken ekranın üstünde kalıyor.
- **Yalnızca doğrulanmış bilgi.** Sayfalarda sahte yorum, stok fotoğraf, fiyat ya da "en iyi" gibi iddialar yok. Doğrulanmamış çalışma saatleri yazılmıyor. Onun yerine "Gelmeden önce arayın" notu var.
- **Gizliliğe saygı.** Google Haritalar yalnızca ziyaretçi "Haritayı göster" dediğinde yükleniyor.
- **Erişilebilirlik.** Dokunma hedefleri en az 44 px, klavyeyle tam gezinme var. `prefers-reduced-motion` açıkken animasyonlar kapanıyor, JavaScript kapalıyken de tüm bilgi yerinde.

## Çalıştırma

Kurulum yok. Her site satır içi CSS ve JS içeren tek bir HTML dosyası. Dosyayı tarayıcıda açmanız yeterli. Dış bağımlılık olarak yalnızca Google Fonts kullanılıyor.

## Lisans ve atıflar

Çizimler bu proje için hazırlanmış özgün SVG'ler. Simgeler [Lucide](https://lucide.dev) (ISC) ve [Simple Icons](https://simpleicons.org) (CC0), yazı tipleri [Google Fonts](https://fonts.google.com) (OFL) kaynaklı. Klinik adları, adresleri ve Google puanları ilgili kliniklere aittir.
