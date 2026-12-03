# KAANTIUM README Kit

Her proje bir element. Bu repo hem GitHub profil sayfasıdır hem de bütün KAANTIUM README'lerinin tek tasarım kaynağıdır.

```
kaantium/kaantium
├── kit/kaantium.py           tasarım motoru (bağımlılık yok, Python 3.8+)
├── roster.json               periyodik tablo — tüm projeler
├── profile.json              profil sayfası içeriği
├── README.md                 profil README'si (github.com/kaantium sayfasında görünür)
├── assets/                   profil görselleri (otomatik)
└── .github/workflows/
    ├── readme.yml            proje repolarının çağırdığı ortak workflow
    └── profile.yml           roster/kit değişince profili yeniden üretir
```

## Profil sayfası

GitHub, kullanıcı adıyla aynı isimdeki bu reponun `README.md` dosyasını profil sayfasında gösterir. Bu yüzden repo **public** kalmalı.

- Metni değiştirmek için `README.md` dosyasını düzenleyip push et, profil hemen güncellenir.
- Hero, periyodik tablo, bölüm başlıkları ve footer `assets/` klasöründe, `profile.json` ve `roster.json` dosyalarından üretilir. Bu dosyalar ya da kit değişince `profile.yml` görselleri yeniden üretip commit'ler.
- Proje repoları ortak workflow'u bu repodan çağırır ve kit'i bu repodan indirir. Bu repo private yapılır ya da yeniden adlandırılırsa proje README'lerinin otomasyonu durur.

## Yeni proje ekleme

1. `roster.json` → `projects` listesine ekle: `number`, `symbol` (2 harf), `name`, `group`, `repo`, `tagline`, `stack`.
   Gruplar: `HW` · `AI` · `XR` · `APP` · `WEB` · `AUTO`. Grup vurgu rengini belirler.
2. Proje reposunda `.github/readme/project.json` oluştur. Örnek: [LeiaBox](https://github.com/kaantium/11-Leia-Box/blob/main/.github/readme/project.json).
   `stats`, `flow`, `features`, `characters`, `specs`, `pinmap` alanları isteğe bağlıdır. Boş bırakılan alan için görsel üretilmez.
3. Proje reposuna `.github/workflows/readme.yml` ekle (LeiaBox'takinin aynısı).
4. Bu repodaki `README.md` tablosuna bir satır ekle, periyodik tablo görselinin `alt` metnini güncelle.
5. Diğer proje repolarında footer'ı yeniden üret ve yalnızca `footer-*.svg` dosyalarını commit'le. Footer'daki periyodik tablo her projede tüm roster'ı gösterir.

> **Sıra önemli:** 1. adımı push etmeden proje reposunu push etme. Proje reposundaki workflow, görselleri GitHub'daki roster ile üretir. Roster eskiyse footer'da yeni projenin karesi boş "?" olarak çıkar.

## Yerelde üretme

```bash
python kit/kaantium.py ../11-Leia-Box/11-Leia-Box   # proje görselleri
python kit/kaantium.py --profile            # profil görselleri
for d in ../01-Umut-Var/UmutVar ../04-Flight-Telemetri-Data-Analysis ../11-Leia-Box/11-Leia-Box ../12-My-Stickerfolio; do
  python kit/kaantium.py "$d"               # roster değişince tüm footer'lar
done
```

## README kuralları

- Sıralama: hero → nav çipleri → FIG. 01 → bölümler (`/01`…) → footer.
- Ana sayfada özet kalır. Ayrıntılar `<details>` içine girer:
  `<summary><code>02.1</code> <b>Başlık</b> <sub>· kısa özet</sub></summary>`
- Fotoğraflar tam genişlikte, altında `FIG. 0X` etiketiyle yer alır.
- `<a name="…"></a>` satırından sonra **boş satır bırak**. Bırakmazsan `<picture>` bozulur.
- Emoji listesi, shields.io rozetleri ve gradyan kullanılmaz.
