

<!-- ==================== 00_MASTER.md ==================== -->

# 00 — OYUN MİMARİSİ GENEL BAKIŞ (MASTER)

- **Dosya:** `aktarilacak kiyafetler.rbxlx` (2.6 MB)
- **Analiz süresi:** 0.2 sn
- **Toplam nesne:** 734
- **Script:** 12 (Script 12, LocalScript 0, ModuleScript 0) — kaynağı okunabilen **12**, gerçekten eksik/boş **0**, sadece yorum/README (belge) **0**
- **Part/MeshPart:** 333 (MeshPart 65)
- **Bağlantı (Motor6D/Weld/Constraint):** 54  |  **Kuvvet/mover:** 0
- **Remote/Bindable:** 0  |  **Ses:** 0  |  **GUI kabı:** 14  |  **ProximityPrompt:** 12
- **Terrain:** yok  |  **Kopya script grubu:** 3

## Sistem Sınıflandırması (Workspace üst seviye)

| Sistem (yol) | Tür | Nesne | Part | MeshPart | Script (ok/stub) | Satır | Bağlantı | Remote | Koltuk |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `Workspace/DENETÄ°M HR (×2 aynı isimli model)` | kiyafet | 116 | 48 | 14 | 2 (2/0) | 144 | 12 | 0 | 0 |
| `Workspace/GM LR (×2 aynı isimli model)` | kiyafet | 112 | 62 | 0 | 2 (2/0) | 156 | 0 | 0 | 0 |
| `Workspace/GM HR & HC` | kiyafet | 78 | 40 | 7 | 1 (1/0) | 78 | 6 | 0 | 0 |
| `Workspace/GM MR` | kiyafet | 78 | 40 | 7 | 1 (1/0) | 78 | 6 | 0 | 0 |
| `Workspace/SM LR` | kiyafet | 61 | 23 | 2 | 1 (1/0) | 75 | 0 | 0 | 0 |
| `Workspace/Model` | kiyafet | 58 | 24 | 7 | 1 (1/0) | 69 | 6 | 0 | 0 |
| `Workspace/SM MR` | kiyafet | 58 | 24 | 7 | 1 (1/0) | 72 | 6 | 0 | 0 |
| `Workspace/SM HR & HC` | kiyafet | 58 | 24 | 7 | 1 (1/0) | 72 | 6 | 0 | 0 |
| `Workspace/DB HR` | kiyafet | 57 | 24 | 7 | 1 (1/0) | 69 | 6 | 0 | 0 |
| `Workspace/DB LR` | kiyafet | 57 | 24 | 7 | 1 (1/0) | 69 | 6 | 0 | 0 |

## ChatGPT'nin 16 Başlığı → Bu Programın Ürettiği Dosyalar

| # | İstenen bölüm | Dosya | Durum |
|---|---|---|---|
| 01 | Tam nesne hiyerarşisi / tam yollar | `01_hiyerarsi.md + tam_yollar.txt` | Otomatik — tam ağaç |
| 02 | Bütün scriptlerin görevleri + tam kaynak kod | `02_scriptler.md` | Otomatik — kaynağı olanların tamamı |
| 03 | Fonksiyon ve değişken haritası | `03_fonksiyon_degisken.md` | Otomatik — statik çıkarım |
| 04 | Server / Client mimarisi | `04_server_client.md` | Otomatik — rol/yön çıkarımı |
| 05 | RemoteEvent iletişim haritası | `05_remote_haritasi.md` | Otomatik — alias takipli |
| 06 | Fizik ve bağlantı mimarisi | `06_fizik_baglantilari.md` | Otomatik — Part0→Part1 çözümlü |
| 07 | Tank (T-72) sistem dokümantasyonu | `07_tank_sistemi.md` | Otomatik — sınıflandırma + özet |
| 08 | Araç sistemleri (NEXO/A-Chassis vb.) | `08_arac_sistemleri.md` | Otomatik — sınıflandırma + özet |
| 09 | Uçuş sistemi (CORVID jet) | `09_ucus_sistemi.md` | Otomatik — sınıflandırma + özet |
| 10 | GUI ve kullanıcı etkileşimleri | `10_gui.md` | Otomatik — GUI + ProximityPrompt |
| 11 | Ses, animasyon ve görsel varlıklar | `11_ses_anim_asset.md` | Otomatik — asset ID haritası |
| 12 | Diğer oyun sistemleri | `12_diger_sistemler.md` | Otomatik |
| 13 | Script bağımlılık haritası | `13_bagimlilik_haritasi.md` | Otomatik — require + nesne adı |
| 14 | Hata ve güvenlik incelemesi | `14_guvenlik_hata.md` | Otomatik statik tarama (kesin güvenlik kanıtı değil) |
| 15 | Performans analizi | `15_performans.md` | Otomatik statik ağırlık analizi |
| 16 | Gerçek çalışma testleri | `16_test_plani.md` | Manuel checklist — bu program Studio'yu çalıştırmaz |

**Tek dosyada her şey:** `ai_ozet.md` (tam; bütün kaynak kodlar dahil) — **kod olmadan kısa sürüm:** `ai_ozet_kisa.md` — **makine verisi:** `full_data.json`

## Kritik Uyarılar / İlk Bakışta Görülenler

- ⚠ Aynı isimli Workspace grupları var (kopya/tekrar): GM LR ×2, DENETÄ°M HR ×2
- ⚠ Statik analiz: çalışma zamanı davranışı, fizik hissi ve gerçek güvenlik Studio testi olmadan kanıtlanamaz.
- Aynı/neredeyse aynı kaynak kodu kopyalanmış script grupları: **3** (en büyüğü 78 satır, 4 kopya) — detay `14_guvenlik_hata.md`
- Çözülemeyen `require` kenarı: **12** (1 farklı ifade) — çözülemedi: 12. `çözülemedi` olanlar eksik/bağlantısı kopuk modül olabilir; diğerleri dinamik değişken, özel ifade veya harici modeldir. Detay `13_bagimlilik_haritasi.md`

## Sistem Türü Dağılımı

- **Kıyafet dolabı:** 12 grup

## Sınıf Sayıları (ilk 40)

| Sınıf | Adet |
|---|---:|
| UnionOperation | 156 |
| Part | 112 |
| Model | 79 |
| Texture | 66 |
| MeshPart | 65 |
| Weld | 54 |
| SpecialMesh | 21 |
| TextLabel | 14 |
| Humanoid | 12 |
| Animator | 12 |
| BodyColors | 12 |
| Pants | 12 |
| Shirt | 12 |
| Decal | 12 |
| Folder | 12 |
| Script | 12 |
| ProximityPrompt | 12 |
| BillboardGui | 12 |
| Frame | 12 |
| BoolValue | 12 |
| BrickColorValue | 12 |
| BlockMesh | 8 |
| SurfaceGui | 2 |
| Workspace | 1 |

## En Büyük Scriptler (satır sayısına göre)

| Satır | Sınıf | Durum | Yol | İlk yorum / özet |
|---:|---|---|---|---|
| 78 | Script | ok | `Workspace/GM HR & HC/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | local frame = script.Parent |
| 78 | Script | ok | `Workspace/GM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | local frame = script.Parent |
| 78 | Script | ok | `Workspace/GM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | local frame = script.Parent |
| 78 | Script | ok | `Workspace/GM MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | local frame = script.Parent |
| 75 | Script | ok | `Workspace/SM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | local frame = script.Parent |
| 72 | Script | ok | `Workspace/DENETÄ°M HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | local frame = script.Parent |
| 72 | Script | ok | `Workspace/DENETÄ°M HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | local frame = script.Parent |
| 72 | Script | ok | `Workspace/SM HR & HC/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | local frame = script.Parent |
| 72 | Script | ok | `Workspace/SM MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | local frame = script.Parent |
| 69 | Script | ok | `Workspace/DB HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | local frame = script.Parent |
| 69 | Script | ok | `Workspace/DB LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | local frame = script.Parent |
| 69 | Script | ok | `Workspace/Model/DB MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | local frame = script.Parent |

## Bu Raporun Sınırları (önemli)

- Bu **statik** bir analizdir: dosyadaki XML/nesne/script metnini okur; oyunu çalıştırmaz.
- Kaynağı olmayan scriptler (stub / decompile edilememiş / boş) hakkında **yorum yapılmaz**; o sistemlerin sunucu veya istemci mantığı bu dosyada yoktur.
- Remote isimleri script içinde **değişken takma adı (alias)** üzerinden de takip edilir; ancak dinamik (`_G`, tablo içinden isimle erişim, başka scriptin döndürdüğü nesne) erişimler kaçabilir.
- `WaitForChild("X")` bağımlılıkları isim eşleşmesiyle çözülür; aynı isimden birden çok nesne varsa ilk eşleşme gösterilir.
- binary `.rbxm/.rbxl` dosyaları Lune ile XML'e çevrilir; Lune bazı Attribute/Tag verilerini düşürebilir. XML dosyalarda daha fazla Attribute görülebilir.
- Fizik hissi, gecikme, gerçek performans, güvenlik açığı istismarı ve GUI davranışı için `16_test_plani.md` Studio'da uygulanmalıdır.


---

# 📤 BUNU ATACAKSIN — ChatGPT / AI'ya Gönderilecek Dosyalar

- **Oyun / dosya:** `aktarilacak kiyafetler.rbxlx`
- **Analiz klasörü:** `C:\Users\kanputer\Desktop\aktarilacak kiyafetler_analiz` (her analizde dosya adına göre otomatik oluşturulur)
- **Kural:** Dosyaları **kopyala-yapıştır yapma, dosya olarak yükle** (yapıştırılan uzun metin kesilir).

## Kısaca: Ne Atacaksın? (sırayla)

1. **İlk mesaj:** `ai_ozet_kisa.md` (65.3 KB) dosyasını yükle + aşağıdaki promptu yapıştır. Kod yok; tüm mimari, remote haritası, bağımlılık, risk ve test özeti bunun içinde.
2. **Hangi sistemle çalışacaksan onun dosyasını ekle:** tank için `07_tank_sistemi.md`, araçlar için `08_arac_sistemleri.md`, jet için `09_ucus_sistemi.md`, diğerleri için `12_diger_sistemler.md`.
3. **İletişim / bağımlılık / güvenlik gerekiyorsa:** `05_remote_haritasi.md`, `13_bagimlilik_haritasi.md`, `14_guvenlik_hata.md` dosyalarını ekle.
4. **Tam kaynak kod lazımsa:** `ai_ozet.md` (145.0 KB, 16 bölüm + bütün script kaynakları) **veya** sadece kaynaklar için `02_scriptler.md` (33.5 KB) dosyasını dosya olarak yükle. 5 MB üstüyse ChatGPT tek seferde tamamını okuyamayabilir; o zaman hedef sistemin dosyasını + `02_scriptler.md` içinden ilgili scriptin kaynağını iste.
5. **Studio testine geçmeden:** `16_test_plani.md` dosyasını yükle; gerçek davranış/fizik/performans için test sonuçlarını (Output hataları, MicroProfiler) AI'ya ver.

## Yapıştırılacak Prompt (kopyala)

```text
Sen kıdemli bir Roblox (Luau) mimari analisti ve yazılım mühendisisin. Sana "aktarilacak kiyafetler" oyununun statik analiz dosyalarını veriyorum.

Kurallar:
1. Sadece sana verdiğim dosyalardaki bilgilere dayan. Dosyada olmayan bir şeyi uydurma; emin değilsen "bu dosyada yok / doğrulanamıyor" de.
2. Her önemli iddiada kaynak göster: dosya adı + bölüm + script yolu + satır numarası (varsa). Satır yoksa dosyadaki ifadeyi kısa alıntıla.
3. Statik analiz ile çalışma zamanı davranışını karıştırma. "KAYNAK YOK / stub", "sadece yorum/README", "LIGHT MODE", "dinamik değişken/ifade" ve "runtime'da Instance.new ile oluşuyor" notlarını dikkate al. "Dinleyici bulunamadı" gibi uyarıları kesin hata/açık değil, ihtimal olarak yaz.
4. Eksik kaynağı olan scriptler hakkında tahmin yürütme; hangi scriptin kaynağının eksik olduğunu açıkça söyle.
5. Gereksiz genel tavsiye verme; kısa, teknik ve net ol. Türkçe cevap ver; teknik terimin ilk geçtiği yerde İngilizcesini parantez içinde yaz.

İlk cevabında şunları yap:
A) Hangi dosyaları tam okuyabildin, hangileri eksik/kesik? (Okumadıysan açıkça söyle.)
B) Oyunun mimarisini kendi kelimelerinle özetle: sunucu/istemci katmanı, ana sistemler, sistemler arası iletişim (RemoteEvent / ModuleScript / require).
C) Sistem tablosu: sistem adı | konum (tam yol) | script sayısı (okunabilir / eksik) | giriş-çıkışları | en önemli dosyalar.
D) Kritik riskler ve kapsama boşlukları: kaynağı olmayan scriptler, çözülmeyen require'lar, runtime'da oluşturulan nesneler/remote'lar, güvenlik ve performans uyarıları.
E) "Şu an neyi kesin biliyoruz, neyi bilmiyoruz" tablosu çıkar.
F) Bu dosyalarla cevaplayabileceğin 5 örnek soru öner ve sonda hangi sistemden başlamak istediğimi sor.

Bundan sonraki sorularımda:
- Bir değişiklik istediğimde önce "Etki Analizi" ver: değişecek dosyalar (tam yol + satır), dokunulmaması gerekenler, bağlı remote'lar/modüller, riskler. Sonra adım adım plan + Studio test adımları (Server & Client) ver.
- Kod vereceksen mevcut koda uyumlu, kısa ve açıklamalı ver; dosyada olmayan bir fonksiyonu varmış gibi kullanma.
- Bir bilgi dosyada yoksa kodu tahminle tamamlama; önce bana ilgili scriptin kaynağını veya eksik dosyayı sor.

Attığım dosyalar: [DOSYA ADLARINI YAZ — örn. ai_ozet_kisa.md + 07_tank_sistemi.md]
```

## Bu Analizle İlgili Bilinen Durum (AI yanlış anlamasın)

- Toplam nesne: **734**  |  Script: **12** (kaynağı okunabilen **12**, gerçekten eksik/boş **0**, sadece yorum/README **0**)
- Remote: **0** farklı ad; require: **12** kenar, **0** çözüldü, **12** çözülemedi (1 farklı ifade: çözülemedi: 12)
- Bu rapor statiktir; oyunu çalıştırmaz. Gerçek davranış, fizik hissi, gecikme ve exploit testi Roblox Studio'da `16_test_plani.md` ile yapılmalıdır. "Yüzde 100 biliyor" iddiası doğru değildir.

## Tüm Dosyalar ve Gönderim Tablosu

| Dosya | Boyut | Ne işe yarar | AI'ya gönder? |
|---|---:|---|---|
| `ai_ozet_kisa.md` | 65.3 KB | İLK BUNU GÖNDER — kod yok; tüm mimari/remote/bağımlılık/risk özeti | ✅ İlk mesaj |
| `00_MASTER.md` | 7.2 KB | Genel bakış + bu rehber (kısa özetin içinde de var) | ✅ (istersen) |
| `ai_ozet.md` | 145.0 KB | TAM: 16 bölüm + bütün script kaynakları tek dosyada | ⭐ Tam kaynak istersen |
| `02_scriptler.md` | 33.5 KB | Sadece bütün script kaynakları + analizleri | ⭐ ai_ozet.md yerine |
| `05_remote_haritasi.md` | 641 B | RemoteEvent/Bindable iletişim haritası | ✅ |
| `13_bagimlilik_haritasi.md` | 5.1 KB | require grafiği + nesne adı etki sıcak noktaları | ✅ |
| `14_guvenlik_hata.md` | 3.8 KB | Eksik kaynaklar, eski API, güvenlik/ayar bulguları | ✅ |
| `04_server_client.md` | 4.2 KB | Sunucu/istemci mimarisi ve yetki kontrolleri | ✅ opsiyonel |
| `07_tank_sistemi.md` | 284 B | Tank sistemi dokümanı | ✅ tankla çalışacaksan |
| `08_arac_sistemleri.md` | 272 B | Araç sistemleri dokümanı | ✅ araçla çalışacaksan |
| `09_ucus_sistemi.md` | 277 B | Uçuş sistemi dokümanı | ✅ jetle çalışacaksan |
| `12_diger_sistemler.md` | 26.6 KB | Diğer sistemler, dekor, kopya scriptler | ✅ opsiyonel |
| `16_test_plani.md` | 3.7 KB | Studio'da manuel test planı | ✅ testten önce |
| `01_hiyerarsi.md` | 25.0 KB | Tam nesne ağacı | Opsiyonel (büyük) |
| `03_fonksiyon_degisken.md` | 5.3 KB | Fonksiyon/sabit/değer haritası | Opsiyonel |
| `06_fizik_baglantilari.md` | 9.6 KB | Bağlantı/koltuk/kuvvet haritası | Opsiyonel |
| `10_gui.md` | 3.8 KB | GUI/prompt haritası | Opsiyonel |
| `11_ses_anim_asset.md` | 5.8 KB | Ses/animasyon/asset haritası | Opsiyonel |
| `15_performans.md` | 2.9 KB | Statik performans ağırlık analizi | Opsiyonel |
| `00_BUNU_AT.md` | 6.5 KB | Bu rehber | Göndermene gerek yok |
| `full_data.json` | 47.6 KB | Makine okunur veri | AI'ya gerekmez |
| `tam_yollar.txt` | 37.3 KB | Düz nesne yolu listesi | AI'ya gerekmez |


<!-- ==================== 01_hiyerarsi.md ==================== -->

# 01 — TAM NESNE HİYERARŞİSİ

Ağaç biçimi: `Sınıf - Ad [ek bilgi]`. Derinlik/çocuk sınırı: yok (tam ağaç). Düz tam liste: `tam_yollar.txt` (734 satır).

```
Workspace - Workspace
  Model - DB HR
    Model - KÄ±yafet
      Model - Karekter
        Humanoid - Humanoid
          Animator - Animator
        BodyColors - Body Colors
        Pants - Pants
        Shirt - Shirt
        Part - Torso
        Part - Left Arm
        Part - Right Arm
        Part - Left Leg
        Part - Right Leg
        Part - HumanoidRootPart
        Part - Head
          SpecialMesh - Mesh
          Decal - face
      Model - Kask
        UnionOperation - Hair2
        UnionOperation - Union
        UnionOperation - Union
        UnionOperation - Union
        UnionOperation - Union
        MeshPart - Meshes/Cap_Circle.004 (1)
        MeshPart - Meshes/Cap_Plane (1)
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
        MeshPart - Meshes/Cap_Plane.001 (1)
        MeshPart - Meshes/Cap_Plane.002 (1)
        MeshPart - Meshes/Cap_Plane.003 (1)
        MeshPart - Meshes/Cap_Plane.005 (1)
        MeshPart - Meshes/Cap_Plane.006
        Part - Middle
          Weld - Meshes/Cap_Circle.004 (1)  [Middle -> Meshes/Cap_Circle.004 (1)]
          Weld - Meshes/Cap_Plane (1)  [Middle -> Meshes/Cap_Plane (1)]
          Weld - Meshes/Cap_Plane.001 (1)  [Middle -> Meshes/Cap_Plane.001 (1)]
          Weld - Meshes/Cap_Plane.002 (1)  [Middle -> Meshes/Cap_Plane.002 (1)]
          Weld - Meshes/Cap_Plane.005 (1)  [Middle -> Meshes/Cap_Plane.005 (1)]
          Weld - Meshes/Cap_Plane.006  [Middle -> Meshes/Cap_Plane.006]
          SpecialMesh - Mesh
    Model - KÄ±yafet DolabÄ±
      Folder - Folder
        UnionOperation - ParÃ§a
        UnionOperation - KapÄ±
          Script - KapÄ± Scripti  (69 satır, Etkileşim / prompt (sunucu))
          ProximityPrompt - ProximityPrompt
          BillboardGui - Nameplate  [GUI]
            Frame - Frame
              TextLabel - Name
          BoolValue - TakÄ±mDurumu
            BrickColorValue - TakÄ±mRengi
        UnionOperation - KapalÄ±
        UnionOperation - AÃ§Ä±k
  Model - Model
    Model - DB MR
      Model - KÄ±yafet
        Model - Karekter
          Humanoid - Humanoid
            Animator - Animator
          BodyColors - Body Colors
          Pants - Pants
          Shirt - Shirt
          Part - Torso
          Part - Left Arm
          Part - Right Arm
          Part - Left Leg
          Part - Right Leg
          Part - HumanoidRootPart
          Part - Head
            SpecialMesh - Mesh
            Decal - face
        Model - Kask
          UnionOperation - Hair2
          UnionOperation - Union
          UnionOperation - Union
          UnionOperation - Union
          UnionOperation - Union
          MeshPart - Meshes/Cap_Circle.004 (1)
          MeshPart - Meshes/Cap_Plane (1)
            Texture - Texture
            Texture - Texture
            Texture - Texture
            Texture - Texture
            Texture - Texture
            Texture - Texture
          MeshPart - Meshes/Cap_Plane.001 (1)
          MeshPart - Meshes/Cap_Plane.002 (1)
          MeshPart - Meshes/Cap_Plane.003 (1)
          MeshPart - Meshes/Cap_Plane.005 (1)
          MeshPart - Meshes/Cap_Plane.006
          Part - Middle
            Weld - Meshes/Cap_Circle.004 (1)  [Middle -> Meshes/Cap_Circle.004 (1)]
            Weld - Meshes/Cap_Plane (1)  [Middle -> Meshes/Cap_Plane (1)]
            Weld - Meshes/Cap_Plane.001 (1)  [Middle -> Meshes/Cap_Plane.001 (1)]
            Weld - Meshes/Cap_Plane.002 (1)  [Middle -> Meshes/Cap_Plane.002 (1)]
            Weld - Meshes/Cap_Plane.005 (1)  [Middle -> Meshes/Cap_Plane.005 (1)]
            Weld - Meshes/Cap_Plane.006  [Middle -> Meshes/Cap_Plane.006]
            SpecialMesh - Mesh
      Model - KÄ±yafet DolabÄ±
        Folder - Folder
          UnionOperation - ParÃ§a
          UnionOperation - KapÄ±
            Script - KapÄ± Scripti  (69 satır, Etkileşim / prompt (sunucu))
            ProximityPrompt - ProximityPrompt
            BillboardGui - Nameplate  [GUI]
              Frame - Frame
                TextLabel - Name
            BoolValue - TakÄ±mDurumu
              BrickColorValue - TakÄ±mRengi
          UnionOperation - KapalÄ±
          UnionOperation - AÃ§Ä±k
  Model - DB LR
    Model - KÄ±yafet
      Model - Karekter
        Humanoid - Humanoid
          Animator - Animator
        BodyColors - Body Colors
        Pants - Pants
        Shirt - Shirt
        Part - Torso
        Part - Left Arm
        Part - Right Arm
        Part - Left Leg
        Part - Right Leg
        Part - HumanoidRootPart
        Part - Head
          SpecialMesh - Mesh
          Decal - face
      Model - Kask
        UnionOperation - Hair2
        UnionOperation - Union
        UnionOperation - Union
        UnionOperation - Union
        UnionOperation - Union
        MeshPart - Meshes/Cap_Circle.004 (1)
        MeshPart - Meshes/Cap_Plane (1)
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
        MeshPart - Meshes/Cap_Plane.001 (1)
        MeshPart - Meshes/Cap_Plane.002 (1)
        MeshPart - Meshes/Cap_Plane.003 (1)
        MeshPart - Meshes/Cap_Plane.005 (1)
        MeshPart - Meshes/Cap_Plane.006
        Part - Middle
          Weld - Meshes/Cap_Circle.004 (1)  [Middle -> Meshes/Cap_Circle.004 (1)]
          Weld - Meshes/Cap_Plane (1)  [Middle -> Meshes/Cap_Plane (1)]
          Weld - Meshes/Cap_Plane.001 (1)  [Middle -> Meshes/Cap_Plane.001 (1)]
          Weld - Meshes/Cap_Plane.002 (1)  [Middle -> Meshes/Cap_Plane.002 (1)]
          Weld - Meshes/Cap_Plane.005 (1)  [Middle -> Meshes/Cap_Plane.005 (1)]
          Weld - Meshes/Cap_Plane.006  [Middle -> Meshes/Cap_Plane.006]
          SpecialMesh - Mesh
    Model - KÄ±yafet DolabÄ±
      Folder - Folder
        UnionOperation - ParÃ§a
        UnionOperation - KapÄ±
          Script - KapÄ± Scripti  (69 satır, Etkileşim / prompt (sunucu))
          ProximityPrompt - ProximityPrompt
          BillboardGui - Nameplate  [GUI]
            Frame - Frame
              TextLabel - Name
          BoolValue - TakÄ±mDurumu
            BrickColorValue - TakÄ±mRengi
        UnionOperation - KapalÄ±
        UnionOperation - AÃ§Ä±k
  Model - SM LR
    Model - KÄ±yafet DolabÄ±
      Folder - Folder
        UnionOperation - AÃ§Ä±k
        UnionOperation - KapalÄ±
        UnionOperation - KapÄ±
          Script - KapÄ± Scripti  (75 satır, Etkileşim / prompt (sunucu))
          BoolValue - TakÄ±mDurumu
            BrickColorValue - TakÄ±mRengi
          BillboardGui - Nameplate  [GUI]
            Frame - Frame
              TextLabel - Name
          ProximityPrompt - ProximityPrompt
        UnionOperation - ParÃ§a
    Model - KÄ±yafet
      Model - Kol
        Part - Part
          SurfaceGui - SurfaceGui  [GUI]
            TextLabel - TextLabel
        Part - Part
          SurfaceGui - SurfaceGui  [GUI]
            TextLabel - TextLabel
        UnionOperation - Part
        UnionOperation - Part
        UnionOperation - Part
        Part - Middle
      Model - Yelek
        Part - Middle
        MeshPart - SBS TV-102 PC
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
      Model - Kask
        UnionOperation - Union
        UnionOperation - Hair2
        MeshPart - Beret
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
        Part - Middle
      Model - Karekter
        Pants - Pants
        Shirt - Shirt
        BodyColors - Body Colors
        Humanoid - Humanoid
          Animator - Animator
        Part - Head
          Decal - face
          SpecialMesh - Mesh
        Part - HumanoidRootPart
        Part - Right Leg
        Part - Left Leg
        Part - Right Arm
        Part - Left Arm
        Part - Torso
  Model - SM MR
    Model - KÄ±yafet DolabÄ±
      Folder - Folder
        UnionOperation - AÃ§Ä±k
        UnionOperation - KapalÄ±
        UnionOperation - KapÄ±
          Script - KapÄ± Scripti  (72 satır, Etkileşim / prompt (sunucu))
          BoolValue - TakÄ±mDurumu
            BrickColorValue - TakÄ±mRengi
          BillboardGui - Nameplate  [GUI]
            Frame - Frame
              TextLabel - Name
          ProximityPrompt - ProximityPrompt
        UnionOperation - ParÃ§a
    Model - KÄ±yafet
      Model - Kask
        UnionOperation - Hair2
        UnionOperation - Union
        UnionOperation - Union
        UnionOperation - Union
        UnionOperation - Union
        MeshPart - Meshes/Cap_Circle.004 (1)
        MeshPart - Meshes/Cap_Plane (1)
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
        MeshPart - Meshes/Cap_Plane.001 (1)
        MeshPart - Meshes/Cap_Plane.002 (1)
        MeshPart - Meshes/Cap_Plane.003 (1)
        MeshPart - Meshes/Cap_Plane.005 (1)
        MeshPart - Meshes/Cap_Plane.006
        Part - Middle
          Weld - Meshes/Cap_Circle.004 (1)  [Middle -> Meshes/Cap_Circle.004 (1)]
          Weld - Meshes/Cap_Plane (1)  [Middle -> Meshes/Cap_Plane (1)]
          Weld - Meshes/Cap_Plane.001 (1)  [Middle -> Meshes/Cap_Plane.001 (1)]
          Weld - Meshes/Cap_Plane.002 (1)  [Middle -> Meshes/Cap_Plane.002 (1)]
          Weld - Meshes/Cap_Plane.006  [Middle -> Meshes/Cap_Plane.006]
          SpecialMesh - Mesh
          Weld - Meshes/Cap_Plane.005 (1)  [Middle -> Meshes/Cap_Plane.005 (1)]
      Model - Kol
      Model - Karekter
        Shirt - Shirt
        Pants - Pants
        BodyColors - Body Colors
        Humanoid - Humanoid
          Animator - Animator
        Part - Head
          Decal - face
          SpecialMesh - Mesh
        Part - HumanoidRootPart
        Part - Right Leg
        Part - Left Leg
        Part - Right Arm
        Part - Left Arm
        Part - Torso
  Model - SM HR & HC
    Model - KÄ±yafet DolabÄ±
      Folder - Folder
        UnionOperation - AÃ§Ä±k
        UnionOperation - KapalÄ±
        UnionOperation - KapÄ±
          Script - KapÄ± Scripti  (72 satır, Etkileşim / prompt (sunucu))
          BoolValue - TakÄ±mDurumu
            BrickColorValue - TakÄ±mRengi
          BillboardGui - Nameplate  [GUI]
            Frame - Frame
              TextLabel - Name
          ProximityPrompt - ProximityPrompt
        UnionOperation - ParÃ§a
    Model - KÄ±yafet
      Model - Kask
        UnionOperation - Hair2
        UnionOperation - Union
        UnionOperation - Union
        UnionOperation - Union
        UnionOperation - Union
        MeshPart - Meshes/Cap_Circle.004 (1)
        MeshPart - Meshes/Cap_Plane (1)
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
        MeshPart - Meshes/Cap_Plane.001 (1)
        MeshPart - Meshes/Cap_Plane.002 (1)
        MeshPart - Meshes/Cap_Plane.003 (1)
        MeshPart - Meshes/Cap_Plane.005 (1)
        MeshPart - Meshes/Cap_Plane.006
        Part - Middle
          Weld - Meshes/Cap_Circle.004 (1)  [Middle -> Meshes/Cap_Circle.004 (1)]
          Weld - Meshes/Cap_Plane (1)  [Middle -> Meshes/Cap_Plane (1)]
          Weld - Meshes/Cap_Plane.001 (1)  [Middle -> Meshes/Cap_Plane.001 (1)]
          Weld - Meshes/Cap_Plane.002 (1)  [Middle -> Meshes/Cap_Plane.002 (1)]
          Weld - Meshes/Cap_Plane.005 (1)  [Middle -> Meshes/Cap_Plane.005 (1)]
          Weld - Meshes/Cap_Plane.006  [Middle -> Meshes/Cap_Plane.006]
          SpecialMesh - Mesh
      Model - Kol
      Model - Karekter
        Shirt - Shirt
        Pants - Pants
        BodyColors - Body Colors
        Humanoid - Humanoid
          Animator - Animator
        Part - Head
          Decal - face
          SpecialMesh - Mesh
        Part - HumanoidRootPart
        Part - Right Leg
        Part - Left Leg
        Part - Right Arm
        Part - Left Arm
        Part - Torso
  Model - GM HR & HC
    Model - KÄ±yafet
      Model - Karekter
        Humanoid - Humanoid
          Animator - Animator
        BodyColors - Body Colors
        Pants - Pants
        Shirt - Shirt
        Part - Torso
        Part - Left Arm
        Part - Right Arm
        Part - Left Leg
        Part - Right Leg
        Part - HumanoidRootPart
        Part - Head
          SpecialMesh - Mesh
          Decal - face
      Model - Kask
        UnionOperation - Hair2
        UnionOperation - Union
        UnionOperation - Union
        UnionOperation - Union
        UnionOperation - Union
        MeshPart - Meshes/Cap_Circle.004 (1)
        MeshPart - Meshes/Cap_Plane (1)
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
        MeshPart - Meshes/Cap_Plane.001 (1)
        MeshPart - Meshes/Cap_Plane.002 (1)
        MeshPart - Meshes/Cap_Plane.003 (1)
        MeshPart - Meshes/Cap_Plane.005 (1)
        MeshPart - Meshes/Cap_Plane.006
        Part - Middle
          Weld - Meshes/Cap_Circle.004 (1)  [Middle -> Meshes/Cap_Circle.004 (1)]
          Weld - Meshes/Cap_Plane (1)  [Middle -> Meshes/Cap_Plane (1)]
          Weld - Meshes/Cap_Plane.001 (1)  [Middle -> Meshes/Cap_Plane.001 (1)]
          Weld - Meshes/Cap_Plane.002 (1)  [Middle -> Meshes/Cap_Plane.002 (1)]
          Weld - Meshes/Cap_Plane.005 (1)  [Middle -> Meshes/Cap_Plane.005 (1)]
          Weld - Meshes/Cap_Plane.006  [Middle -> Meshes/Cap_Plane.006]
          SpecialMesh - Mesh
      Model - Yelek
        Part - Middle
        UnionOperation - Belt
        UnionOperation - Sash
        UnionOperation - Union
        UnionOperation - Union
        UnionOperation - Union
      Model - Ayak1
        UnionOperation - Boot1
        UnionOperation - Pants
        UnionOperation - Pouch
        UnionOperation - Pouch
        Part - Middle
          BlockMesh - Mesh
      Model - Ayak2
        UnionOperation - Boot2
        UnionOperation - Pants
        UnionOperation - Pouch
        UnionOperation - Pouch
        Part - Middle
          BlockMesh - Mesh
    Model - KÄ±yafet DolabÄ±
      Folder - Folder
        UnionOperation - ParÃ§a
        UnionOperation - KapÄ±
          Script - KapÄ± Scripti  (78 satır, Etkileşim / prompt (sunucu))
          ProximityPrompt - ProximityPrompt
          BillboardGui - Nameplate  [GUI]
            Frame - Frame
              TextLabel - Name
          BoolValue - TakÄ±mDurumu
            BrickColorValue - TakÄ±mRengi
        UnionOperation - KapalÄ±
        UnionOperation - AÃ§Ä±k
  Model - GM MR
    Model - KÄ±yafet
      Model - Karekter
        Humanoid - Humanoid
          Animator - Animator
        BodyColors - Body Colors
        Pants - Pants
        Shirt - Shirt
        Part - Torso
        Part - Left Arm
        Part - Right Arm
        Part - Left Leg
        Part - Right Leg
        Part - HumanoidRootPart
        Part - Head
          SpecialMesh - Mesh
          Decal - face
      Model - Kask
        UnionOperation - Hair2
        UnionOperation - Union
        UnionOperation - Union
        UnionOperation - Union
        UnionOperation - Union
        MeshPart - Meshes/Cap_Circle.004 (1)
        MeshPart - Meshes/Cap_Plane (1)
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
        MeshPart - Meshes/Cap_Plane.001 (1)
        MeshPart - Meshes/Cap_Plane.002 (1)
        MeshPart - Meshes/Cap_Plane.003 (1)
        MeshPart - Meshes/Cap_Plane.005 (1)
        MeshPart - Meshes/Cap_Plane.006
        Part - Middle
          Weld - Meshes/Cap_Circle.004 (1)  [Middle -> Meshes/Cap_Circle.004 (1)]
          Weld - Meshes/Cap_Plane (1)  [Middle -> Meshes/Cap_Plane (1)]
          Weld - Meshes/Cap_Plane.001 (1)  [Middle -> Meshes/Cap_Plane.001 (1)]
          Weld - Meshes/Cap_Plane.002 (1)  [Middle -> Meshes/Cap_Plane.002 (1)]
          Weld - Meshes/Cap_Plane.005 (1)  [Middle -> Meshes/Cap_Plane.005 (1)]
          Weld - Meshes/Cap_Plane.006  [Middle -> Meshes/Cap_Plane.006]
          SpecialMesh - Mesh
      Model - Yelek
        Part - Middle
        UnionOperation - Belt
        UnionOperation - Sash
        UnionOperation - Union
        UnionOperation - Union
        UnionOperation - Union
      Model - Ayak1
        UnionOperation - Boot1
        UnionOperation - Pants
        UnionOperation - Pouch
        UnionOperation - Pouch
        Part - Middle
          BlockMesh - Mesh
      Model - Ayak2
        UnionOperation - Boot2
        UnionOperation - Pants
        UnionOperation - Pouch
        UnionOperation - Pouch
        Part - Middle
          BlockMesh - Mesh
    Model - KÄ±yafet DolabÄ±
      Folder - Folder
        UnionOperation - ParÃ§a
        UnionOperation - KapÄ±
          Script - KapÄ± Scripti  (78 satır, Etkileşim / prompt (sunucu))
          ProximityPrompt - ProximityPrompt
          BillboardGui - Nameplate  [GUI]
            Frame - Frame
              TextLabel - Name
          BoolValue - TakÄ±mDurumu
            BrickColorValue - TakÄ±mRengi
        UnionOperation - KapalÄ±
        UnionOperation - AÃ§Ä±k
  Model - GM LR
    Model - KÄ±yafet
      Model - Karekter
        Humanoid - Humanoid
          Animator - Animator
        BodyColors - Body Colors
        Pants - Pants
        Shirt - Shirt
        Part - Torso
        Part - Left Arm
        Part - Right Arm
        Part - Left Leg
        Part - Right Leg
        Part - HumanoidRootPart
        Part - Head
          SpecialMesh - Mesh
          Decal - face
      Model - Kask
        Part - Middle
        UnionOperation - Part
        UnionOperation - Part
        UnionOperation - Part
      Model - Yelek
        Part - Middle
        UnionOperation - Belt
        UnionOperation - Sash
        UnionOperation - Union
        UnionOperation - Union
        UnionOperation - Union
      Model - Ayak1
        UnionOperation - Boot1
        UnionOperation - Pants
        UnionOperation - Pouch
        UnionOperation - Pouch
        Part - Middle
          BlockMesh - Mesh
      Model - Ayak2
        UnionOperation - Boot2
        UnionOperation - Pants
        UnionOperation - Pouch
        UnionOperation - Pouch
        Part - Middle
          BlockMesh - Mesh
    Model - KÄ±yafet DolabÄ±
      Folder - Folder
        UnionOperation - ParÃ§a
        UnionOperation - KapÄ±
          Script - KapÄ± Scripti  (78 satır, Etkileşim / prompt (sunucu))
          ProximityPrompt - ProximityPrompt
          BillboardGui - Nameplate  [GUI]
            Frame - Frame
              TextLabel - Name
          BoolValue - TakÄ±mDurumu
            BrickColorValue - TakÄ±mRengi
        UnionOperation - KapalÄ±
        UnionOperation - AÃ§Ä±k
  Model - DENETÄ°M HR
    Model - KÄ±yafet DolabÄ±
      Folder - Folder
        UnionOperation - AÃ§Ä±k
        UnionOperation - KapalÄ±
        UnionOperation - KapÄ±
          Script - KapÄ± Scripti  (72 satır, Etkileşim / prompt (sunucu))
          BoolValue - TakÄ±mDurumu
            BrickColorValue - TakÄ±mRengi
          BillboardGui - Nameplate  [GUI]
            Frame - Frame
              TextLabel - Name
          ProximityPrompt - ProximityPrompt
        UnionOperation - ParÃ§a
    Model - KÄ±yafet
      Model - Kask
        UnionOperation - Hair2
        UnionOperation - Union
        UnionOperation - Union
        UnionOperation - Union
        UnionOperation - Union
        MeshPart - Meshes/Cap_Circle.004 (1)
        MeshPart - Meshes/Cap_Plane (1)
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
        MeshPart - Meshes/Cap_Plane.001 (1)
        MeshPart - Meshes/Cap_Plane.002 (1)
        MeshPart - Meshes/Cap_Plane.003 (1)
        MeshPart - Meshes/Cap_Plane.005 (1)
        MeshPart - Meshes/Cap_Plane.006
        Part - Middle
          Weld - Meshes/Cap_Circle.004 (1)  [Middle -> Meshes/Cap_Circle.004 (1)]
          Weld - Meshes/Cap_Plane (1)  [Middle -> Meshes/Cap_Plane (1)]
          Weld - Meshes/Cap_Plane.001 (1)  [Middle -> Meshes/Cap_Plane.001 (1)]
          Weld - Meshes/Cap_Plane.002 (1)  [Middle -> Meshes/Cap_Plane.002 (1)]
          Weld - Meshes/Cap_Plane.005 (1)  [Middle -> Meshes/Cap_Plane.005 (1)]
          Weld - Meshes/Cap_Plane.006  [Middle -> Meshes/Cap_Plane.006]
          SpecialMesh - Mesh
      Model - Kol
      Model - Karekter
        Shirt - Shirt
        Pants - Pants
        BodyColors - Body Colors
        Humanoid - Humanoid
          Animator - Animator
        Part - Head
          Decal - face
          SpecialMesh - Mesh
        Part - HumanoidRootPart
        Part - Right Leg
        Part - Left Leg
        Part - Right Arm
        Part - Left Arm
        Part - Torso
  Model - DENETÄ°M HR
    Model - KÄ±yafet DolabÄ±
      Folder - Folder
        UnionOperation - AÃ§Ä±k
        UnionOperation - KapalÄ±
        UnionOperation - KapÄ±
          Script - KapÄ± Scripti  (72 satır, Etkileşim / prompt (sunucu))
          BoolValue - TakÄ±mDurumu
            BrickColorValue - TakÄ±mRengi
          BillboardGui - Nameplate  [GUI]
            Frame - Frame
              TextLabel - Name
          ProximityPrompt - ProximityPrompt
        UnionOperation - ParÃ§a
    Model - KÄ±yafet
      Model - Kask
        UnionOperation - Hair2
        UnionOperation - Union
        UnionOperation - Union
        UnionOperation - Union
        UnionOperation - Union
        MeshPart - Meshes/Cap_Circle.004 (1)
        MeshPart - Meshes/Cap_Plane (1)
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
          Texture - Texture
        MeshPart - Meshes/Cap_Plane.001 (1)
        MeshPart - Meshes/Cap_Plane.002 (1)
        MeshPart - Meshes/Cap_Plane.003 (1)
        MeshPart - Meshes/Cap_Plane.005 (1)
        MeshPart - Meshes/Cap_Plane.006
        Part - Middle
          SpecialMesh - Mesh
          Weld - Meshes/Cap_Plane (1)  [Middle -> Meshes/Cap_Plane (1)]
          Weld - Meshes/Cap_Plane.006  [Middle -> Meshes/Cap_Plane.006]
          Weld - Meshes/Cap_Plane.005 (1)  [Middle -> Meshes/Cap_Plane.005 (1)]
          Weld - Meshes/Cap_Plane.001 (1)  [Middle -> Meshes/Cap_Plane.001 (1)]
          Weld - Meshes/Cap_Circle.004 (1)  [Middle -> Meshes/Cap_Circle.004 (1)]
          Weld - Meshes/Cap_Plane.002 (1)  [Middle -> Meshes/Cap_Plane.002 (1)]
      Model - Kol
      Model - Karekter
        Shirt - Shirt
        Pants - Pants
        BodyColors - Body Colors
        Humanoid - Humanoid
          Animator - Animator
        Part - Head
          Decal - face
          SpecialMesh - Mesh
        Part - HumanoidRootPart
        Part - Right Leg
        Part - Left Leg
        Part - Right Arm
        Part - Left Arm
        Part - Torso
  Model - GM LR
    Model - KÄ±yafet
      Model - Karekter
        Humanoid - Humanoid
          Animator - Animator
        BodyColors - Body Colors
        Pants - Pants
        Shirt - Shirt
        Part - Torso
        Part - Left Arm
        Part - Right Arm
        Part - Left Leg
        Part - Right Leg
        Part - HumanoidRootPart
        Part - Head
          SpecialMesh - Mesh
          Decal - face
      Model - Kask
        Part - Middle
        UnionOperation - Part
        UnionOperation - Part
        UnionOperation - Part
      Model - Yelek
        Part - Middle
        UnionOperation - Belt
        UnionOperation - Sash
        UnionOperation - Union
        UnionOperation - Union
        UnionOperation - Union
      Model - Ayak1
        UnionOperation - Boot1
        UnionOperation - Pants
        UnionOperation - Pouch
        UnionOperation - Pouch
        Part - Middle
          BlockMesh - Mesh
      Model - Ayak2
        UnionOperation - Boot2
        UnionOperation - Pants
        UnionOperation - Pouch
        UnionOperation - Pouch
        Part - Middle
          BlockMesh - Mesh
    Model - KÄ±yafet DolabÄ±
      Folder - Folder
        UnionOperation - ParÃ§a
        UnionOperation - KapÄ±
          Script - KapÄ± Scripti  (78 satır, Etkileşim / prompt (sunucu))
          ProximityPrompt - ProximityPrompt
          BillboardGui - Nameplate  [GUI]
            Frame - Frame
              TextLabel - Name
          BoolValue - TakÄ±mDurumu
            BrickColorValue - TakÄ±mRengi
        UnionOperation - KapalÄ±
        UnionOperation - AÃ§Ä±k
```

## Tam Yollar Hakkında
- `tam_yollar.txt` her nesneyi `Sınıf<TAB>tam/yol/NesneAdi` biçiminde tek satırda listeler (734 satır).
- Aynı isimli kardeş nesneler Roblox'ta olduğu gibi aynı yolu paylaşır; ayrım için ağaç sırasına bakılmalıdır.


<!-- ==================== 02_scriptler.md ==================== -->

# 02 — BÜTÜN SCRIPTLER (tam kaynak kod + analiz)

Toplam **12** script: kaynağı okunabilen **12**, kaynağı olmayan/boş/stub **0**.
Her script için: sınıf, satır, durum, otomatik rol, yorum özeti, servisler, bağımlı nesneler, fonksiyonlar, olaylar, remote işlemleri, uyarılar ve **tam kaynak kodu**.

---

## `Workspace/DB HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`

- **Sınıf:** Script  |  **Satır:** 69  |  **Durum:** ok
- **Rol (otomatik tahmin):** Etkileşim / prompt (sunucu)
- **İlk anlamlı kod satırı:** `local frame = script.Parent`
- **Servisler:** TweenService
- **Bağımlı nesneler (WaitForChild/FindFirstChild):** Açık, Kapalı, KıyafetModule, ProximityPrompt
- **require:** `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` → çözülemedi
- **Fonksiyonlar (0):** -
- **Sabitler / başlangıç değerleri (1):** `debounce = true`
- **Olaylar / çağrılar:** Connect, Triggered
- **Döngü:** 0 (sonsuz `while true`: 0)  |  **Frame olayları:** -
- **:Connect edilenler (ilk 15):** `ProximityPrompt.Triggered`
- **Eski/deprecated API:** wait() ×6

```lua
local frame = script.Parent
local model = frame.Parent
local debounce = true

local ProximityPrompt = frame:WaitForChild("ProximityPrompt")
local Close = model:WaitForChild("Kapalı")
local Open = model:WaitForChild("Açık")
local tweenService = game:GetService("TweenService")

local module = require(game.ServerScriptService.Config:WaitForChild("KıyafetModule"))

local kask = script.Parent.Parent.Parent.Parent["Kıyafet"].Kask
local pantolon = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Pants
local gomlek = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Shirt


ProximityPrompt.Triggered:Connect(function(plr)
	if script.Parent["TakımDurumu"].Value == true then
		if plr.TeamColor == script.Parent["TakımDurumu"]["TakımRengi"].Value then
			if debounce == true then
				debounce = false

				local char = plr.Character

				task.defer(function()
					module.Kiyafet(char, pantolon)
					module.Kiyafet(char, gomlek)
				end)

				module.SapkaSil(char, true)

				module.Weld(char, kask, "Şapka")

				task.wait(module.DebounceTime)

				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
				wait(1.5)
				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

				wait(0.65)
				debounce = true
			end
		end
	else
		if debounce == true then
			debounce = false

			local char = plr.Character

			task.defer(function()
				module.Kiyafet(char, pantolon)
				module.Kiyafet(char, gomlek)
			end)

			module.SapkaSil(char, true)

			module.Weld(char, kask, "Şapka")

			task.wait(module.DebounceTime)

			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
			wait(1.5)
			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

			wait(0.65)
			debounce = true
		end
	end
end)
```

---

## `Workspace/DB LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`

- **Sınıf:** Script  |  **Satır:** 69  |  **Durum:** ok
- **Rol (otomatik tahmin):** Etkileşim / prompt (sunucu)
- **İlk anlamlı kod satırı:** `local frame = script.Parent`
- **Servisler:** TweenService
- **Bağımlı nesneler (WaitForChild/FindFirstChild):** Açık, Kapalı, KıyafetModule, ProximityPrompt
- **require:** `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` → çözülemedi
- **Fonksiyonlar (0):** -
- **Sabitler / başlangıç değerleri (1):** `debounce = true`
- **Olaylar / çağrılar:** Connect, Triggered
- **Döngü:** 0 (sonsuz `while true`: 0)  |  **Frame olayları:** -
- **:Connect edilenler (ilk 15):** `ProximityPrompt.Triggered`
- **Eski/deprecated API:** wait() ×6

```lua
local frame = script.Parent
local model = frame.Parent
local debounce = true

local ProximityPrompt = frame:WaitForChild("ProximityPrompt")
local Close = model:WaitForChild("Kapalı")
local Open = model:WaitForChild("Açık")
local tweenService = game:GetService("TweenService")

local module = require(game.ServerScriptService.Config:WaitForChild("KıyafetModule"))

local kask = script.Parent.Parent.Parent.Parent["Kıyafet"].Kask
local pantolon = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Pants
local gomlek = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Shirt


ProximityPrompt.Triggered:Connect(function(plr)
	if script.Parent["TakımDurumu"].Value == true then
		if plr.TeamColor == script.Parent["TakımDurumu"]["TakımRengi"].Value then
			if debounce == true then
				debounce = false

				local char = plr.Character

				task.defer(function()
					module.Kiyafet(char, pantolon)
					module.Kiyafet(char, gomlek)
				end)

				module.SapkaSil(char, true)

				module.Weld(char, kask, "Şapka")

				task.wait(module.DebounceTime)

				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
				wait(1.5)
				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

				wait(0.65)
				debounce = true
			end
		end
	else
		if debounce == true then
			debounce = false

			local char = plr.Character

			task.defer(function()
				module.Kiyafet(char, pantolon)
				module.Kiyafet(char, gomlek)
			end)

			module.SapkaSil(char, true)

			module.Weld(char, kask, "Şapka")

			task.wait(module.DebounceTime)

			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
			wait(1.5)
			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

			wait(0.65)
			debounce = true
		end
	end
end)
```

---

## `Workspace/DENETÄ°M HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`

- **Sınıf:** Script  |  **Satır:** 72  |  **Durum:** ok
- **Rol (otomatik tahmin):** Etkileşim / prompt (sunucu)
- **İlk anlamlı kod satırı:** `local frame = script.Parent`
- **Servisler:** TweenService
- **Bağımlı nesneler (WaitForChild/FindFirstChild):** Açık, Kapalı, KıyafetModule, ProximityPrompt
- **require:** `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` → çözülemedi
- **Fonksiyonlar (0):** -
- **Sabitler / başlangıç değerleri (1):** `debounce = true`
- **Olaylar / çağrılar:** Connect, Triggered
- **Döngü:** 0 (sonsuz `while true`: 0)  |  **Frame olayları:** -
- **:Connect edilenler (ilk 15):** `ProximityPrompt.Triggered`
- **Eski/deprecated API:** wait() ×6

```lua
local frame = script.Parent
local model = frame.Parent
local debounce = true

local ProximityPrompt = frame:WaitForChild("ProximityPrompt")
local Close = model:WaitForChild("Kapalı")
local Open = model:WaitForChild("Açık")
local tweenService = game:GetService("TweenService")

local module = require(game.ServerScriptService.Config:WaitForChild("KıyafetModule"))

local kask = script.Parent.Parent.Parent.Parent["Kıyafet"].Kask
local kol = script.Parent.Parent.Parent.Parent["Kıyafet"].Kol
local pantolon = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Pants
local gomlek = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Shirt


ProximityPrompt.Triggered:Connect(function(plr)
	if script.Parent["TakımDurumu"].Value == true then
		if plr.TeamColor == script.Parent["TakımDurumu"]["TakımRengi"].Value then
			if debounce == true then
				debounce = false

				local char = plr.Character

				task.defer(function()
					module.Kiyafet(char, pantolon)
					module.Kiyafet(char, gomlek)
				end)

				module.SapkaSil(char, true)

				module.Weld(char, kask, "Şapka")
				module.Weld(char, kol, "Kolluk")

				task.wait(module.DebounceTime)

				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
				wait(1.5)
				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

				wait(0.65)
				debounce = true
			end
		end
	else
		if debounce == true then
			debounce = false

			local char = plr.Character

			task.defer(function()
				module.Kiyafet(char, pantolon)
				module.Kiyafet(char, gomlek)
			end)

			module.SapkaSil(char, true)

			module.Weld(char, kask, "Şapka")
			module.Weld(char, kol, "Kolluk")

			task.wait(module.DebounceTime)

			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
			wait(1.5)
			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

			wait(0.65)
			debounce = true
		end
	end
end)
```

---

## `Workspace/DENETÄ°M HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`

- **Sınıf:** Script  |  **Satır:** 72  |  **Durum:** ok
- **Rol (otomatik tahmin):** Etkileşim / prompt (sunucu)
- **İlk anlamlı kod satırı:** `local frame = script.Parent`
- **Servisler:** TweenService
- **Bağımlı nesneler (WaitForChild/FindFirstChild):** Açık, Kapalı, KıyafetModule, ProximityPrompt
- **require:** `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` → çözülemedi
- **Fonksiyonlar (0):** -
- **Sabitler / başlangıç değerleri (1):** `debounce = true`
- **Olaylar / çağrılar:** Connect, Triggered
- **Döngü:** 0 (sonsuz `while true`: 0)  |  **Frame olayları:** -
- **:Connect edilenler (ilk 15):** `ProximityPrompt.Triggered`
- **Eski/deprecated API:** wait() ×6

```lua
local frame = script.Parent
local model = frame.Parent
local debounce = true

local ProximityPrompt = frame:WaitForChild("ProximityPrompt")
local Close = model:WaitForChild("Kapalı")
local Open = model:WaitForChild("Açık")
local tweenService = game:GetService("TweenService")

local module = require(game.ServerScriptService.Config:WaitForChild("KıyafetModule"))

local kask = script.Parent.Parent.Parent.Parent["Kıyafet"].Kask
local kol = script.Parent.Parent.Parent.Parent["Kıyafet"].Kol
local pantolon = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Pants
local gomlek = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Shirt


ProximityPrompt.Triggered:Connect(function(plr)
	if script.Parent["TakımDurumu"].Value == true then
		if plr.TeamColor == script.Parent["TakımDurumu"]["TakımRengi"].Value then
			if debounce == true then
				debounce = false

				local char = plr.Character

				task.defer(function()
					module.Kiyafet(char, pantolon)
					module.Kiyafet(char, gomlek)
				end)

				module.SapkaSil(char, true)

				module.Weld(char, kask, "Şapka")
				module.Weld(char, kol, "Kolluk")

				task.wait(module.DebounceTime)

				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
				wait(1.5)
				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

				wait(0.65)
				debounce = true
			end
		end
	else
		if debounce == true then
			debounce = false

			local char = plr.Character

			task.defer(function()
				module.Kiyafet(char, pantolon)
				module.Kiyafet(char, gomlek)
			end)

			module.SapkaSil(char, true)

			module.Weld(char, kask, "Şapka")
			module.Weld(char, kol, "Kolluk")

			task.wait(module.DebounceTime)

			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
			wait(1.5)
			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

			wait(0.65)
			debounce = true
		end
	end
end)
```

---

## `Workspace/GM HR & HC/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`

- **Sınıf:** Script  |  **Satır:** 78  |  **Durum:** ok
- **Rol (otomatik tahmin):** Etkileşim / prompt (sunucu)
- **İlk anlamlı kod satırı:** `local frame = script.Parent`
- **Servisler:** TweenService
- **Bağımlı nesneler (WaitForChild/FindFirstChild):** Açık, Kapalı, KıyafetModule, ProximityPrompt
- **require:** `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` → çözülemedi
- **Fonksiyonlar (0):** -
- **Sabitler / başlangıç değerleri (1):** `debounce = true`
- **Olaylar / çağrılar:** Connect, Triggered
- **Döngü:** 0 (sonsuz `while true`: 0)  |  **Frame olayları:** -
- **:Connect edilenler (ilk 15):** `ProximityPrompt.Triggered`
- **Eski/deprecated API:** wait() ×6

```lua
local frame = script.Parent
local model = frame.Parent
local debounce = true

local ProximityPrompt = frame:WaitForChild("ProximityPrompt")
local Close = model:WaitForChild("Kapalı")
local Open = model:WaitForChild("Açık")
local tweenService = game:GetService("TweenService")

local module = require(game.ServerScriptService.Config:WaitForChild("KıyafetModule"))

local kask = script.Parent.Parent.Parent.Parent["Kıyafet"].Kask
local yelek = script.Parent.Parent.Parent.Parent["Kıyafet"].Yelek
local pantolon = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Pants
local gomlek = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Shirt
local ayak1 = script.Parent.Parent.Parent.Parent["Kıyafet"].Ayak1
local ayak2 = script.Parent.Parent.Parent.Parent["Kıyafet"].Ayak2


ProximityPrompt.Triggered:Connect(function(plr)
	if script.Parent["TakımDurumu"].Value == true then
		if plr.TeamColor == script.Parent["TakımDurumu"]["TakımRengi"].Value then
			if debounce == true then
				debounce = false

				local char = plr.Character

				task.defer(function()
					module.Kiyafet(char, pantolon)
					module.Kiyafet(char, gomlek)
				end)

				module.SapkaSil(char, true)

				module.Weld(char, kask, "Şapka")
				module.Weld(char, yelek, "Zırh")
				module.Weld(char, ayak1, "Leg1")
				module.Weld(char, ayak2, "Leg2")

				task.wait(module.DebounceTime)

				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
				wait(1.5)
				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

				wait(0.65)
				debounce = true
			end
		end
	else
		if debounce == true then
			debounce = false

			local char = plr.Character

			task.defer(function()
				module.Kiyafet(char, pantolon)
				module.Kiyafet(char, gomlek)
			end)

			module.SapkaSil(char, true)

			module.Weld(char, kask, "Şapka")
			module.Weld(char, yelek, "Zırh")
			module.Weld(char, ayak1, "Leg1")
			module.Weld(char, ayak1, "Leg2")

			task.wait(module.DebounceTime)

			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
			wait(1.5)
			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

			wait(0.65)
			debounce = true
		end
	end
end)
```

---

## `Workspace/GM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`

- **Sınıf:** Script  |  **Satır:** 78  |  **Durum:** ok
- **Rol (otomatik tahmin):** Etkileşim / prompt (sunucu)
- **İlk anlamlı kod satırı:** `local frame = script.Parent`
- **Servisler:** TweenService
- **Bağımlı nesneler (WaitForChild/FindFirstChild):** Açık, Kapalı, KıyafetModule, ProximityPrompt
- **require:** `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` → çözülemedi
- **Fonksiyonlar (0):** -
- **Sabitler / başlangıç değerleri (1):** `debounce = true`
- **Olaylar / çağrılar:** Connect, Triggered
- **Döngü:** 0 (sonsuz `while true`: 0)  |  **Frame olayları:** -
- **:Connect edilenler (ilk 15):** `ProximityPrompt.Triggered`
- **Eski/deprecated API:** wait() ×6

```lua
local frame = script.Parent
local model = frame.Parent
local debounce = true

local ProximityPrompt = frame:WaitForChild("ProximityPrompt")
local Close = model:WaitForChild("Kapalı")
local Open = model:WaitForChild("Açık")
local tweenService = game:GetService("TweenService")

local module = require(game.ServerScriptService.Config:WaitForChild("KıyafetModule"))

local kask = script.Parent.Parent.Parent.Parent["Kıyafet"].Kask
local yelek = script.Parent.Parent.Parent.Parent["Kıyafet"].Yelek
local pantolon = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Pants
local gomlek = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Shirt
local ayak1 = script.Parent.Parent.Parent.Parent["Kıyafet"].Ayak1
local ayak2 = script.Parent.Parent.Parent.Parent["Kıyafet"].Ayak2


ProximityPrompt.Triggered:Connect(function(plr)
	if script.Parent["TakımDurumu"].Value == true then
		if plr.TeamColor == script.Parent["TakımDurumu"]["TakımRengi"].Value then
			if debounce == true then
				debounce = false

				local char = plr.Character

				task.defer(function()
					module.Kiyafet(char, pantolon)
					module.Kiyafet(char, gomlek)
				end)

				module.SapkaSil(char, true)

				module.Weld(char, kask, "Şapka")
				module.Weld(char, yelek, "Zırh")
				module.Weld(char, ayak1, "Leg1")
				module.Weld(char, ayak2, "Leg2")

				task.wait(module.DebounceTime)

				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
				wait(1.5)
				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

				wait(0.65)
				debounce = true
			end
		end
	else
		if debounce == true then
			debounce = false

			local char = plr.Character

			task.defer(function()
				module.Kiyafet(char, pantolon)
				module.Kiyafet(char, gomlek)
			end)

			module.SapkaSil(char, true)

			module.Weld(char, kask, "Şapka")
			module.Weld(char, yelek, "Zırh")
			module.Weld(char, ayak1, "Leg1")
			module.Weld(char, ayak1, "Leg2")

			task.wait(module.DebounceTime)

			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
			wait(1.5)
			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

			wait(0.65)
			debounce = true
		end
	end
end)
```

---

## `Workspace/GM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`

- **Sınıf:** Script  |  **Satır:** 78  |  **Durum:** ok
- **Rol (otomatik tahmin):** Etkileşim / prompt (sunucu)
- **İlk anlamlı kod satırı:** `local frame = script.Parent`
- **Servisler:** TweenService
- **Bağımlı nesneler (WaitForChild/FindFirstChild):** Açık, Kapalı, KıyafetModule, ProximityPrompt
- **require:** `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` → çözülemedi
- **Fonksiyonlar (0):** -
- **Sabitler / başlangıç değerleri (1):** `debounce = true`
- **Olaylar / çağrılar:** Connect, Triggered
- **Döngü:** 0 (sonsuz `while true`: 0)  |  **Frame olayları:** -
- **:Connect edilenler (ilk 15):** `ProximityPrompt.Triggered`
- **Eski/deprecated API:** wait() ×6

```lua
local frame = script.Parent
local model = frame.Parent
local debounce = true

local ProximityPrompt = frame:WaitForChild("ProximityPrompt")
local Close = model:WaitForChild("Kapalı")
local Open = model:WaitForChild("Açık")
local tweenService = game:GetService("TweenService")

local module = require(game.ServerScriptService.Config:WaitForChild("KıyafetModule"))

local kask = script.Parent.Parent.Parent.Parent["Kıyafet"].Kask
local yelek = script.Parent.Parent.Parent.Parent["Kıyafet"].Yelek
local pantolon = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Pants
local gomlek = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Shirt
local ayak1 = script.Parent.Parent.Parent.Parent["Kıyafet"].Ayak1
local ayak2 = script.Parent.Parent.Parent.Parent["Kıyafet"].Ayak2


ProximityPrompt.Triggered:Connect(function(plr)
	if script.Parent["TakımDurumu"].Value == true then
		if plr.TeamColor == script.Parent["TakımDurumu"]["TakımRengi"].Value then
			if debounce == true then
				debounce = false

				local char = plr.Character

				task.defer(function()
					module.Kiyafet(char, pantolon)
					module.Kiyafet(char, gomlek)
				end)

				module.SapkaSil(char, true)

				module.Weld(char, kask, "Şapka")
				module.Weld(char, yelek, "Zırh")
				module.Weld(char, ayak1, "Leg1")
				module.Weld(char, ayak2, "Leg2")

				task.wait(module.DebounceTime)

				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
				wait(1.5)
				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

				wait(0.65)
				debounce = true
			end
		end
	else
		if debounce == true then
			debounce = false

			local char = plr.Character

			task.defer(function()
				module.Kiyafet(char, pantolon)
				module.Kiyafet(char, gomlek)
			end)

			module.SapkaSil(char, true)

			module.Weld(char, kask, "Şapka")
			module.Weld(char, yelek, "Zırh")
			module.Weld(char, ayak1, "Leg1")
			module.Weld(char, ayak1, "Leg2")

			task.wait(module.DebounceTime)

			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
			wait(1.5)
			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

			wait(0.65)
			debounce = true
		end
	end
end)
```

---

## `Workspace/GM MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`

- **Sınıf:** Script  |  **Satır:** 78  |  **Durum:** ok
- **Rol (otomatik tahmin):** Etkileşim / prompt (sunucu)
- **İlk anlamlı kod satırı:** `local frame = script.Parent`
- **Servisler:** TweenService
- **Bağımlı nesneler (WaitForChild/FindFirstChild):** Açık, Kapalı, KıyafetModule, ProximityPrompt
- **require:** `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` → çözülemedi
- **Fonksiyonlar (0):** -
- **Sabitler / başlangıç değerleri (1):** `debounce = true`
- **Olaylar / çağrılar:** Connect, Triggered
- **Döngü:** 0 (sonsuz `while true`: 0)  |  **Frame olayları:** -
- **:Connect edilenler (ilk 15):** `ProximityPrompt.Triggered`
- **Eski/deprecated API:** wait() ×6

```lua
local frame = script.Parent
local model = frame.Parent
local debounce = true

local ProximityPrompt = frame:WaitForChild("ProximityPrompt")
local Close = model:WaitForChild("Kapalı")
local Open = model:WaitForChild("Açık")
local tweenService = game:GetService("TweenService")

local module = require(game.ServerScriptService.Config:WaitForChild("KıyafetModule"))

local kask = script.Parent.Parent.Parent.Parent["Kıyafet"].Kask
local yelek = script.Parent.Parent.Parent.Parent["Kıyafet"].Yelek
local pantolon = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Pants
local gomlek = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Shirt
local ayak1 = script.Parent.Parent.Parent.Parent["Kıyafet"].Ayak1
local ayak2 = script.Parent.Parent.Parent.Parent["Kıyafet"].Ayak2


ProximityPrompt.Triggered:Connect(function(plr)
	if script.Parent["TakımDurumu"].Value == true then
		if plr.TeamColor == script.Parent["TakımDurumu"]["TakımRengi"].Value then
			if debounce == true then
				debounce = false

				local char = plr.Character

				task.defer(function()
					module.Kiyafet(char, pantolon)
					module.Kiyafet(char, gomlek)
				end)

				module.SapkaSil(char, true)

				module.Weld(char, kask, "Şapka")
				module.Weld(char, yelek, "Zırh")
				module.Weld(char, ayak1, "Leg1")
				module.Weld(char, ayak2, "Leg2")

				task.wait(module.DebounceTime)

				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
				wait(1.5)
				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

				wait(0.65)
				debounce = true
			end
		end
	else
		if debounce == true then
			debounce = false

			local char = plr.Character

			task.defer(function()
				module.Kiyafet(char, pantolon)
				module.Kiyafet(char, gomlek)
			end)

			module.SapkaSil(char, true)

			module.Weld(char, kask, "Şapka")
			module.Weld(char, yelek, "Zırh")
			module.Weld(char, ayak1, "Leg1")
			module.Weld(char, ayak1, "Leg2")

			task.wait(module.DebounceTime)

			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
			wait(1.5)
			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

			wait(0.65)
			debounce = true
		end
	end
end)
```

---

## `Workspace/Model/DB MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`

- **Sınıf:** Script  |  **Satır:** 69  |  **Durum:** ok
- **Rol (otomatik tahmin):** Etkileşim / prompt (sunucu)
- **İlk anlamlı kod satırı:** `local frame = script.Parent`
- **Servisler:** TweenService
- **Bağımlı nesneler (WaitForChild/FindFirstChild):** Açık, Kapalı, KıyafetModule, ProximityPrompt
- **require:** `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` → çözülemedi
- **Fonksiyonlar (0):** -
- **Sabitler / başlangıç değerleri (1):** `debounce = true`
- **Olaylar / çağrılar:** Connect, Triggered
- **Döngü:** 0 (sonsuz `while true`: 0)  |  **Frame olayları:** -
- **:Connect edilenler (ilk 15):** `ProximityPrompt.Triggered`
- **Eski/deprecated API:** wait() ×6

```lua
local frame = script.Parent
local model = frame.Parent
local debounce = true

local ProximityPrompt = frame:WaitForChild("ProximityPrompt")
local Close = model:WaitForChild("Kapalı")
local Open = model:WaitForChild("Açık")
local tweenService = game:GetService("TweenService")

local module = require(game.ServerScriptService.Config:WaitForChild("KıyafetModule"))

local kask = script.Parent.Parent.Parent.Parent["Kıyafet"].Kask
local pantolon = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Pants
local gomlek = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Shirt


ProximityPrompt.Triggered:Connect(function(plr)
	if script.Parent["TakımDurumu"].Value == true then
		if plr.TeamColor == script.Parent["TakımDurumu"]["TakımRengi"].Value then
			if debounce == true then
				debounce = false

				local char = plr.Character

				task.defer(function()
					module.Kiyafet(char, pantolon)
					module.Kiyafet(char, gomlek)
				end)

				module.SapkaSil(char, true)

				module.Weld(char, kask, "Şapka")

				task.wait(module.DebounceTime)

				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
				wait(1.5)
				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

				wait(0.65)
				debounce = true
			end
		end
	else
		if debounce == true then
			debounce = false

			local char = plr.Character

			task.defer(function()
				module.Kiyafet(char, pantolon)
				module.Kiyafet(char, gomlek)
			end)

			module.SapkaSil(char, true)

			module.Weld(char, kask, "Şapka")

			task.wait(module.DebounceTime)

			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
			wait(1.5)
			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

			wait(0.65)
			debounce = true
		end
	end
end)
```

---

## `Workspace/SM HR & HC/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`

- **Sınıf:** Script  |  **Satır:** 72  |  **Durum:** ok
- **Rol (otomatik tahmin):** Etkileşim / prompt (sunucu)
- **İlk anlamlı kod satırı:** `local frame = script.Parent`
- **Servisler:** TweenService
- **Bağımlı nesneler (WaitForChild/FindFirstChild):** Açık, Kapalı, KıyafetModule, ProximityPrompt
- **require:** `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` → çözülemedi
- **Fonksiyonlar (0):** -
- **Sabitler / başlangıç değerleri (1):** `debounce = true`
- **Olaylar / çağrılar:** Connect, Triggered
- **Döngü:** 0 (sonsuz `while true`: 0)  |  **Frame olayları:** -
- **:Connect edilenler (ilk 15):** `ProximityPrompt.Triggered`
- **Eski/deprecated API:** wait() ×6

```lua
local frame = script.Parent
local model = frame.Parent
local debounce = true

local ProximityPrompt = frame:WaitForChild("ProximityPrompt")
local Close = model:WaitForChild("Kapalı")
local Open = model:WaitForChild("Açık")
local tweenService = game:GetService("TweenService")

local module = require(game.ServerScriptService.Config:WaitForChild("KıyafetModule"))

local kask = script.Parent.Parent.Parent.Parent["Kıyafet"].Kask
local kol = script.Parent.Parent.Parent.Parent["Kıyafet"].Kol
local pantolon = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Pants
local gomlek = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Shirt


ProximityPrompt.Triggered:Connect(function(plr)
	if script.Parent["TakımDurumu"].Value == true then
		if plr.TeamColor == script.Parent["TakımDurumu"]["TakımRengi"].Value then
			if debounce == true then
				debounce = false

				local char = plr.Character

				task.defer(function()
					module.Kiyafet(char, pantolon)
					module.Kiyafet(char, gomlek)
				end)

				module.SapkaSil(char, true)

				module.Weld(char, kask, "Şapka")
				module.Weld(char, kol, "Kolluk")

				task.wait(module.DebounceTime)

				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
				wait(1.5)
				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

				wait(0.65)
				debounce = true
			end
		end
	else
		if debounce == true then
			debounce = false

			local char = plr.Character

			task.defer(function()
				module.Kiyafet(char, pantolon)
				module.Kiyafet(char, gomlek)
			end)

			module.SapkaSil(char, true)

			module.Weld(char, kask, "Şapka")
			module.Weld(char, kol, "Kolluk")

			task.wait(module.DebounceTime)

			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
			wait(1.5)
			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

			wait(0.65)
			debounce = true
		end
	end
end)
```

---

## `Workspace/SM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`

- **Sınıf:** Script  |  **Satır:** 75  |  **Durum:** ok
- **Rol (otomatik tahmin):** Etkileşim / prompt (sunucu)
- **İlk anlamlı kod satırı:** `local frame = script.Parent`
- **Servisler:** TweenService
- **Bağımlı nesneler (WaitForChild/FindFirstChild):** Açık, Kapalı, KıyafetModule, ProximityPrompt
- **require:** `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` → çözülemedi
- **Fonksiyonlar (0):** -
- **Sabitler / başlangıç değerleri (1):** `debounce = true`
- **Olaylar / çağrılar:** Connect, Triggered
- **Döngü:** 0 (sonsuz `while true`: 0)  |  **Frame olayları:** -
- **:Connect edilenler (ilk 15):** `ProximityPrompt.Triggered`
- **Eski/deprecated API:** wait() ×6

```lua
local frame = script.Parent
local model = frame.Parent
local debounce = true

local ProximityPrompt = frame:WaitForChild("ProximityPrompt")
local Close = model:WaitForChild("Kapalı")
local Open = model:WaitForChild("Açık")
local tweenService = game:GetService("TweenService")

local module = require(game.ServerScriptService.Config:WaitForChild("KıyafetModule"))

local kask = script.Parent.Parent.Parent.Parent["Kıyafet"].Kask
local kol = script.Parent.Parent.Parent.Parent["Kıyafet"].Kol
local yelek = script.Parent.Parent.Parent.Parent["Kıyafet"].Yelek
local pantolon = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Pants
local gomlek = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Shirt


ProximityPrompt.Triggered:Connect(function(plr)
	if script.Parent["TakımDurumu"].Value == true then
		if plr.TeamColor == script.Parent["TakımDurumu"]["TakımRengi"].Value then
			if debounce == true then
				debounce = false

				local char = plr.Character

				task.defer(function()
					module.Kiyafet(char, pantolon)
					module.Kiyafet(char, gomlek)
				end)

				module.SapkaSil(char, true)

				module.Weld(char, kask, "Şapka")
				module.Weld(char, yelek, "Zırh")
				module.Weld(char, kol, "Kolluk")

				task.wait(module.DebounceTime)

				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
				wait(1.5)
				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

				wait(0.65)
				debounce = true
			end
		end
	else
		if debounce == true then
			debounce = false

			local char = plr.Character

			task.defer(function()
				module.Kiyafet(char, pantolon)
				module.Kiyafet(char, gomlek)
			end)

			module.SapkaSil(char, true)

			module.Weld(char, kask, "Şapka")
			module.Weld(char, yelek, "Zırh")
			module.Weld(char, kol, "Kolluk")

			task.wait(module.DebounceTime)

			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
			wait(1.5)
			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

			wait(0.65)
			debounce = true
		end
	end
end)
```

---

## `Workspace/SM MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`

- **Sınıf:** Script  |  **Satır:** 72  |  **Durum:** ok
- **Rol (otomatik tahmin):** Etkileşim / prompt (sunucu)
- **İlk anlamlı kod satırı:** `local frame = script.Parent`
- **Servisler:** TweenService
- **Bağımlı nesneler (WaitForChild/FindFirstChild):** Açık, Kapalı, KıyafetModule, ProximityPrompt
- **require:** `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` → çözülemedi
- **Fonksiyonlar (0):** -
- **Sabitler / başlangıç değerleri (1):** `debounce = true`
- **Olaylar / çağrılar:** Connect, Triggered
- **Döngü:** 0 (sonsuz `while true`: 0)  |  **Frame olayları:** -
- **:Connect edilenler (ilk 15):** `ProximityPrompt.Triggered`
- **Eski/deprecated API:** wait() ×6

```lua
local frame = script.Parent
local model = frame.Parent
local debounce = true

local ProximityPrompt = frame:WaitForChild("ProximityPrompt")
local Close = model:WaitForChild("Kapalı")
local Open = model:WaitForChild("Açık")
local tweenService = game:GetService("TweenService")

local module = require(game.ServerScriptService.Config:WaitForChild("KıyafetModule"))

local kask = script.Parent.Parent.Parent.Parent["Kıyafet"].Kask
local kol = script.Parent.Parent.Parent.Parent["Kıyafet"].Kol
local pantolon = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Pants
local gomlek = script.Parent.Parent.Parent.Parent["Kıyafet"].Karekter.Shirt


ProximityPrompt.Triggered:Connect(function(plr)
	if script.Parent["TakımDurumu"].Value == true then
		if plr.TeamColor == script.Parent["TakımDurumu"]["TakımRengi"].Value then
			if debounce == true then
				debounce = false

				local char = plr.Character

				task.defer(function()
					module.Kiyafet(char, pantolon)
					module.Kiyafet(char, gomlek)
				end)

				module.SapkaSil(char, true)

				module.Weld(char, kask, "Şapka")
				module.Weld(char, kol, "Kolluk")

				task.wait(module.DebounceTime)

				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
				wait(1.5)
				tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

				wait(0.65)
				debounce = true
			end
		end
	else
		if debounce == true then
			debounce = false

			local char = plr.Character

			task.defer(function()
				module.Kiyafet(char, pantolon)
				module.Kiyafet(char, gomlek)
			end)

			module.SapkaSil(char, true)

			module.Weld(char, kask, "Şapka")
			module.Weld(char, kol, "Kolluk")

			task.wait(module.DebounceTime)

			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Open.CFrame}):Play()
			wait(1.5)
			tweenService:Create(frame,TweenInfo.new(0.65),{CFrame = Close.CFrame}):Play()

			wait(0.65)
			debounce = true
		end
	end
end)
```


<!-- ==================== 03_fonksiyon_degisken.md ==================== -->

# 03 — FONKSİYON, SABİT VE DEĞİŞKEN HARİTASI

Statik regex/çizgi taraması ile çıkarılmıştır. Anonim callback'ler ve dinamik olarak oluşturulan fonksiyonlar listelenmeyebilir.

## Kaynağı Olan Scriptler

### `Workspace/DB HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` (Script, 69 satır)
- Rol: Etkileşim / prompt (sunucu) | Servisler: TweenService
- **Fonksiyon:** tanımlı değil (doğrusal script veya callback tabanlı)
- **Sabitler / başlangıç değerleri:** `debounce = true`

### `Workspace/DB LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` (Script, 69 satır)
- Rol: Etkileşim / prompt (sunucu) | Servisler: TweenService
- **Fonksiyon:** tanımlı değil (doğrusal script veya callback tabanlı)
- **Sabitler / başlangıç değerleri:** `debounce = true`

### `Workspace/DENETÄ°M HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` (Script, 72 satır)
- Rol: Etkileşim / prompt (sunucu) | Servisler: TweenService
- **Fonksiyon:** tanımlı değil (doğrusal script veya callback tabanlı)
- **Sabitler / başlangıç değerleri:** `debounce = true`

### `Workspace/DENETÄ°M HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` (Script, 72 satır)
- Rol: Etkileşim / prompt (sunucu) | Servisler: TweenService
- **Fonksiyon:** tanımlı değil (doğrusal script veya callback tabanlı)
- **Sabitler / başlangıç değerleri:** `debounce = true`

### `Workspace/GM HR & HC/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` (Script, 78 satır)
- Rol: Etkileşim / prompt (sunucu) | Servisler: TweenService
- **Fonksiyon:** tanımlı değil (doğrusal script veya callback tabanlı)
- **Sabitler / başlangıç değerleri:** `debounce = true`

### `Workspace/GM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` (Script, 78 satır)
- Rol: Etkileşim / prompt (sunucu) | Servisler: TweenService
- **Fonksiyon:** tanımlı değil (doğrusal script veya callback tabanlı)
- **Sabitler / başlangıç değerleri:** `debounce = true`

### `Workspace/GM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` (Script, 78 satır)
- Rol: Etkileşim / prompt (sunucu) | Servisler: TweenService
- **Fonksiyon:** tanımlı değil (doğrusal script veya callback tabanlı)
- **Sabitler / başlangıç değerleri:** `debounce = true`

### `Workspace/GM MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` (Script, 78 satır)
- Rol: Etkileşim / prompt (sunucu) | Servisler: TweenService
- **Fonksiyon:** tanımlı değil (doğrusal script veya callback tabanlı)
- **Sabitler / başlangıç değerleri:** `debounce = true`

### `Workspace/Model/DB MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` (Script, 69 satır)
- Rol: Etkileşim / prompt (sunucu) | Servisler: TweenService
- **Fonksiyon:** tanımlı değil (doğrusal script veya callback tabanlı)
- **Sabitler / başlangıç değerleri:** `debounce = true`

### `Workspace/SM HR & HC/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` (Script, 72 satır)
- Rol: Etkileşim / prompt (sunucu) | Servisler: TweenService
- **Fonksiyon:** tanımlı değil (doğrusal script veya callback tabanlı)
- **Sabitler / başlangıç değerleri:** `debounce = true`

### `Workspace/SM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` (Script, 75 satır)
- Rol: Etkileşim / prompt (sunucu) | Servisler: TweenService
- **Fonksiyon:** tanımlı değil (doğrusal script veya callback tabanlı)
- **Sabitler / başlangıç değerleri:** `debounce = true`

### `Workspace/SM MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` (Script, 72 satır)
- Rol: Etkileşim / prompt (sunucu) | Servisler: TweenService
- **Fonksiyon:** tanımlı değil (doğrusal script veya callback tabanlı)
- **Sabitler / başlangıç değerleri:** `debounce = true`

## Değer Nesneleri (NumberValue / StringValue / BoolValue / IntValue / ObjectValue)

Bu nesneler çalışma zamanında scriptler tarafından okunup yazılabilen yapılandırma/veri taşıyıcılarıdır (toplam 12).

| Sınıf | Ad | Değer | Yol |
|---|---|---|---|
| BoolValue | TakÄ±mDurumu | true | `Workspace/DB HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/TakÄ±mDurumu` |
| BoolValue | TakÄ±mDurumu | true | `Workspace/Model/DB MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/TakÄ±mDurumu` |
| BoolValue | TakÄ±mDurumu | true | `Workspace/DB LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/TakÄ±mDurumu` |
| BoolValue | TakÄ±mDurumu | true | `Workspace/SM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/TakÄ±mDurumu` |
| BoolValue | TakÄ±mDurumu | true | `Workspace/SM MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/TakÄ±mDurumu` |
| BoolValue | TakÄ±mDurumu | true | `Workspace/SM HR & HC/KÄ±yafet DolabÄ±/Folder/KapÄ±/TakÄ±mDurumu` |
| BoolValue | TakÄ±mDurumu | true | `Workspace/GM HR & HC/KÄ±yafet DolabÄ±/Folder/KapÄ±/TakÄ±mDurumu` |
| BoolValue | TakÄ±mDurumu | true | `Workspace/GM MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/TakÄ±mDurumu` |
| BoolValue | TakÄ±mDurumu | true | `Workspace/GM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/TakÄ±mDurumu` |
| BoolValue | TakÄ±mDurumu | true | `Workspace/DENETÄ°M HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/TakÄ±mDurumu` |
| BoolValue | TakÄ±mDurumu | true | `Workspace/DENETÄ°M HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/TakÄ±mDurumu` |
| BoolValue | TakÄ±mDurumu | true | `Workspace/GM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/TakÄ±mDurumu` |


<!-- ==================== 04_server_client.md ==================== -->

# 04 — SUNUCU / İSTEMCİ MİMARİSİ

| Sınıf | Toplam | Kaynağı var | Kaynağı yok/stub | Çalışma yeri |
|---|---:|---:|---:|---|
| Script | 12 | 12 | 0 | Sunucu |
| LocalScript | 0 | 0 | 0 | İstemci (oyuncunun cihazı) |
| ModuleScript | 0 | 0 | 0 | `require` eden tarafın bağlamı |

## Script Envanteri (tüm scriptler)

| Yol | Sınıf | Durum | Rol (otomatik) | Satır | Remote işlem | require | Frame |
|---|---|---|---|---:|---:|---|---|
| `Workspace/DB HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | ok | Etkileşim / prompt (sunucu) | 69 | 0 | 1 | - |
| `Workspace/DB LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | ok | Etkileşim / prompt (sunucu) | 69 | 0 | 1 | - |
| `Workspace/DENETÄ°M HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | ok | Etkileşim / prompt (sunucu) | 72 | 0 | 1 | - |
| `Workspace/DENETÄ°M HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | ok | Etkileşim / prompt (sunucu) | 72 | 0 | 1 | - |
| `Workspace/GM HR & HC/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | ok | Etkileşim / prompt (sunucu) | 78 | 0 | 1 | - |
| `Workspace/GM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | ok | Etkileşim / prompt (sunucu) | 78 | 0 | 1 | - |
| `Workspace/GM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | ok | Etkileşim / prompt (sunucu) | 78 | 0 | 1 | - |
| `Workspace/GM MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | ok | Etkileşim / prompt (sunucu) | 78 | 0 | 1 | - |
| `Workspace/Model/DB MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | ok | Etkileşim / prompt (sunucu) | 69 | 0 | 1 | - |
| `Workspace/SM HR & HC/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | ok | Etkileşim / prompt (sunucu) | 72 | 0 | 1 | - |
| `Workspace/SM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | ok | Etkileşim / prompt (sunucu) | 75 | 0 | 1 | - |
| `Workspace/SM MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | ok | Etkileşim / prompt (sunucu) | 72 | 0 | 1 | - |

## Yön Özeti (kaynağı okunabilen scriptlerden)

Aşağıdaki sayılar **tekil çağrı noktalarıdır** (aynı remote'un kopyaları/yeniden kullanılan satırlar tekrar sayılmaz):

- İstemci → Sunucu çağrıları (`FireServer`/`InvokeServer`): **0**
- Sunucu → İstemci çağrıları (`FireClient`/`FireAllClients`/`InvokeClient`): **0**
- Sunucu dinleyicileri (`OnServerEvent`/`OnServerInvoke`): **0** (script.Parent üzerinden bağlanan A-Chassis Handler'ları dahil)
- İstemci dinleyicileri (`OnClientEvent`/`OnClientInvoke`): **0**

## Sunucu Tarafı: Yetki / Doğrulama Kontrolleri (statik ipuçları)

Her sunucu dinleyicisi için kaynakta geçen doğrulama anahtar kelimeleri listelenir. Bu bir **ipucudur**, tam güvenlik kanıtı değildir.

| Remote | Dinleyen sunucu scripti | Doğrulama ipuçları | Dinleyen istemciler | İstemci çağıranlar |
|---|---|---|---|---|

## Temizlik / Yaşam Döngüsü / Network Ownership

| Konu | Bulgular |
|---|---|
| PlayerRemoving | - |
| CharacterRemoving | - |
| Destroy() çağrısı | - |
| Disconnect çağrısı | - |
| SetNetworkOwner | - |
| PlayerAdded | - |

## Sistem Bazında Sunucu/İstemci Dağılımı

| Sistem | Sunucu Script (ok/stub) | LocalScript (ok/stub) | ModuleScript (ok/stub) |
|---|---|---|---|
| `Workspace/DB HR` | 1 (1/0) | 0 (0/0) | 0 (0/0) |
| `Workspace/Model` | 1 (1/0) | 0 (0/0) | 0 (0/0) |
| `Workspace/DB LR` | 1 (1/0) | 0 (0/0) | 0 (0/0) |
| `Workspace/SM LR` | 1 (1/0) | 0 (0/0) | 0 (0/0) |
| `Workspace/SM MR` | 1 (1/0) | 0 (0/0) | 0 (0/0) |
| `Workspace/SM HR & HC` | 1 (1/0) | 0 (0/0) | 0 (0/0) |
| `Workspace/GM HR & HC` | 1 (1/0) | 0 (0/0) | 0 (0/0) |
| `Workspace/GM MR` | 1 (1/0) | 0 (0/0) | 0 (0/0) |
| `Workspace/GM LR` | 1 (1/0) | 0 (0/0) | 0 (0/0) |
| `Workspace/DENETÄ°M HR` | 1 (1/0) | 0 (0/0) | 0 (0/0) |
| `Workspace/DENETÄ°M HR` | 1 (1/0) | 0 (0/0) | 0 (0/0) |
| `Workspace/GM LR` | 1 (1/0) | 0 (0/0) | 0 (0/0) |

Not: Roblox'ta `Script` sunucuda, `LocalScript` istemcide çalışır. `ModuleScript` nereden `require` edilirse orada çalışır. Fizik sahipliği (network ownership) Roblox tarafından otomatik atanır; `SetNetworkOwner` çağrısı yukarıdaki tabloda listelenir.


<!-- ==================== 05_remote_haritasi.md ==================== -->

# 05 — REMOTE / BINDABLE İLETİŞİM HARİTASI

Toplam **0** Remote/Bindable nesnesi, **0** farklı remote adı. Script içindeki kullanımlar `Degisken:Op(...)` kalıbı ve `local x = ...WaitForChild("RemoteAdi")` takma adları izlenerek çıkarıldı. Aynı adı taşıyan kopyalar (birden çok araçta aynı remote gibi) tek satırda birleştirildi; scriptler isimle çağırdığı için çağrılar ortaktır.

| Remote (ad / ilk yol) | Sınıf | Sistem | İstemci→Sunucu | Sunucu→İstemci | Sunucu dinleyici | İstemci dinleyici | Not |
|---|---|---|---|---|---|---|---|

## Ayrıntılı Kullanım (script + satır + parametre)


<!-- ==================== 06_fizik_baglantilari.md ==================== -->

# 06 — FİZİK VE BAĞLANTI HARİTASI

- Bağlantı nesnesi: **54**  |  Kuvvet/mover nesnesi: **0**  |  Koltuk (Seat/VehicleSeat): **0**

## Bağlantı Türleri

| Sınıf | Adet |
|---|---:|
| Weld | 54 |

## Kuvvet / Mover Türleri

| Sınıf | Adet |
|---|---:|

## Sistem Bazında Bağlantı Özeti

| Sistem | Motor6D | Weld/WeldConstraint | Constraint (Hinge/Spring/...) | Diğer | Kuvvet/Mover |
|---|---:|---:|---:|---:|---:|
| `Workspace/DB HR` | 0 | 6 | 0 | 0 | 0 |
| `Workspace/Model` | 0 | 6 | 0 | 0 | 0 |
| `Workspace/DB LR` | 0 | 6 | 0 | 0 | 0 |
| `Workspace/SM MR` | 0 | 6 | 0 | 0 | 0 |
| `Workspace/SM HR & HC` | 0 | 6 | 0 | 0 | 0 |
| `Workspace/GM HR & HC` | 0 | 6 | 0 | 0 | 0 |
| `Workspace/GM MR` | 0 | 6 | 0 | 0 | 0 |
| `Workspace/DENETÄ°M HR` | 0 | 6 | 0 | 0 | 0 |
| `Workspace/DENETÄ°M HR` | 0 | 6 | 0 | 0 | 0 |

## Koltuklar (Seat / VehicleSeat)

| Sistem | Sınıf | Yol |
|---|---|---|

## Kuvvet / Mover Nesneleri

| Sistem | Sınıf | Yol (sistem içi) |
|---|---|---|

## Tüm Bağlantılar (Part0 → Part1 çözümlenmiş)

Part0/Part1 referansları çözülür; Attachment kullanan constraint'lerde bağlı olduğu parça yolunun üst nesnesi yazılır. Yollar sistem içi görecelidir.

| Sistem | Sınıf | Yol (sistem içi) | Part0 / Attachment hedefi | Part1 / Attachment hedefi | Enabled |
|---|---|---|---|---|---|
| DB HR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Circle.004 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Circle.004 (1)` | true |
| DB HR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane (1)` | true |
| DB HR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.001 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.001 (1)` | true |
| DB HR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.002 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.002 (1)` | true |
| DB HR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.005 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.005 (1)` | true |
| DB HR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.006` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.006` | true |
| Model | Weld | `DB MR/KÄ±yafet/Kask/Middle/Meshes/Cap_Circle.004 (1)` | `DB MR/KÄ±yafet/Kask/Middle` | `DB MR/KÄ±yafet/Kask/Meshes/Cap_Circle.004 (1)` | true |
| Model | Weld | `DB MR/KÄ±yafet/Kask/Middle/Meshes/Cap_Plane (1)` | `DB MR/KÄ±yafet/Kask/Middle` | `DB MR/KÄ±yafet/Kask/Meshes/Cap_Plane (1)` | true |
| Model | Weld | `DB MR/KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.001 (1)` | `DB MR/KÄ±yafet/Kask/Middle` | `DB MR/KÄ±yafet/Kask/Meshes/Cap_Plane.001 (1)` | true |
| Model | Weld | `DB MR/KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.002 (1)` | `DB MR/KÄ±yafet/Kask/Middle` | `DB MR/KÄ±yafet/Kask/Meshes/Cap_Plane.002 (1)` | true |
| Model | Weld | `DB MR/KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.005 (1)` | `DB MR/KÄ±yafet/Kask/Middle` | `DB MR/KÄ±yafet/Kask/Meshes/Cap_Plane.005 (1)` | true |
| Model | Weld | `DB MR/KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.006` | `DB MR/KÄ±yafet/Kask/Middle` | `DB MR/KÄ±yafet/Kask/Meshes/Cap_Plane.006` | true |
| DB LR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Circle.004 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Circle.004 (1)` | true |
| DB LR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane (1)` | true |
| DB LR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.001 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.001 (1)` | true |
| DB LR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.002 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.002 (1)` | true |
| DB LR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.005 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.005 (1)` | true |
| DB LR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.006` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.006` | true |
| SM MR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Circle.004 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Circle.004 (1)` | true |
| SM MR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane (1)` | true |
| SM MR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.001 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.001 (1)` | true |
| SM MR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.002 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.002 (1)` | true |
| SM MR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.006` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.006` | true |
| SM MR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.005 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.005 (1)` | true |
| SM HR & HC | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Circle.004 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Circle.004 (1)` | true |
| SM HR & HC | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane (1)` | true |
| SM HR & HC | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.001 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.001 (1)` | true |
| SM HR & HC | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.002 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.002 (1)` | true |
| SM HR & HC | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.005 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.005 (1)` | true |
| SM HR & HC | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.006` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.006` | true |
| GM HR & HC | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Circle.004 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Circle.004 (1)` | true |
| GM HR & HC | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane (1)` | true |
| GM HR & HC | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.001 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.001 (1)` | true |
| GM HR & HC | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.002 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.002 (1)` | true |
| GM HR & HC | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.005 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.005 (1)` | true |
| GM HR & HC | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.006` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.006` | true |
| GM MR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Circle.004 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Circle.004 (1)` | true |
| GM MR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane (1)` | true |
| GM MR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.001 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.001 (1)` | true |
| GM MR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.002 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.002 (1)` | true |
| GM MR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.005 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.005 (1)` | true |
| GM MR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.006` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.006` | true |
| DENETÄ°M HR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Circle.004 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Circle.004 (1)` | true |
| DENETÄ°M HR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane (1)` | true |
| DENETÄ°M HR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.001 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.001 (1)` | true |
| DENETÄ°M HR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.002 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.002 (1)` | true |
| DENETÄ°M HR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.005 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.005 (1)` | true |
| DENETÄ°M HR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.006` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.006` | true |
| DENETÄ°M HR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane (1)` | true |
| DENETÄ°M HR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.006` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.006` | true |
| DENETÄ°M HR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.005 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.005 (1)` | true |
| DENETÄ°M HR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.001 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.001 (1)` | true |
| DENETÄ°M HR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Circle.004 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Circle.004 (1)` | true |
| DENETÄ°M HR | Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.002 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.002 (1)` | true |

## Notlar
- Attribute'lar (`AttributesSerialize`) ve `Tags` bu dosyada sınırlıdır; binary `.rbxm/.rbxl` dosyalarında Lune dönüşümü bazı Attribute'ları düşürebilir.
- `CanCollide`, `Anchored`, `Massless` gibi parça özellikleri XML'de varsa `full_data` yerine doğrudan dosyadan/Studio'dan bakılmalıdır; bu rapor bağlantı topolojisine odaklanır.


<!-- ==================== 07_tank_sistemi.md ==================== -->

# 07 — TANK SİSTEMİ

> Otomatik sınıflandırma: Tank / paletli zırhlı araç. Kaynak: dosyanın statik analizi; çalışma zamanı davranışı için 16_test_plani.md.

**Bu haritada bu türde bir sistem tespit edilmedi.**

Tespit edilen sistem türleri: Kıyafet dolabı (12)


<!-- ==================== 08_arac_sistemleri.md ==================== -->

# 08 — ARAÇ SİSTEMLERİ

> Otomatik sınıflandırma: Araç / şasi. Kaynak: dosyanın statik analizi; çalışma zamanı davranışı için 16_test_plani.md.

**Bu haritada bu türde bir sistem tespit edilmedi.**

Tespit edilen sistem türleri: Kıyafet dolabı (12)


<!-- ==================== 09_ucus_sistemi.md ==================== -->

# 09 — UÇUŞ SİSTEMİ

> Otomatik sınıflandırma: Uçuş sistemi (jet). Kaynak: dosyanın statik analizi; çalışma zamanı davranışı için 16_test_plani.md.

**Bu haritada bu türde bir sistem tespit edilmedi.**

Tespit edilen sistem türleri: Kıyafet dolabı (12)


<!-- ==================== 10_gui.md ==================== -->

# 10 — GUI, PROMPT VE KULLANICI ETKİLEŞİMLERİ

Toplam **14** GUI kabı (ScreenGui/BillboardGui/SurfaceGui) ve **12** ProximityPrompt.

## GUI Kapları

| Sınıf | Sistem | Yol (sistem içi) | Enabled | ResetOnSpawn | Nesne | Buton | Etiket/Buton metinleri (ilk 12) | Bağlı scriptler | Adornee |
|---|---|---|---|---|---:|---:|---|---|---|
| BillboardGui | DB HR | `KÄ±yafet DolabÄ±/Folder/KapÄ±/Nameplate` | true | true | 3 | 0 | DB HR | - | - |
| BillboardGui | DB LR | `KÄ±yafet DolabÄ±/Folder/KapÄ±/Nameplate` | true | true | 3 | 0 | DB LR | - | - |
| BillboardGui | DENETÄ°M HR | `KÄ±yafet DolabÄ±/Folder/KapÄ±/Nameplate` | true | true | 3 | 0 | DENETÄ°M LR MR | - | - |
| BillboardGui | DENETÄ°M HR | `KÄ±yafet DolabÄ±/Folder/KapÄ±/Nameplate` | true | true | 3 | 0 | DENETÄ°M HR | - | - |
| BillboardGui | GM HR & HC | `KÄ±yafet DolabÄ±/Folder/KapÄ±/Nameplate` | true | true | 3 | 0 | GM HR & HC | - | - |
| BillboardGui | GM LR | `KÄ±yafet DolabÄ±/Folder/KapÄ±/Nameplate` | true | true | 3 | 0 | GM LR | - | - |
| BillboardGui | GM LR | `KÄ±yafet DolabÄ±/Folder/KapÄ±/Nameplate` | true | true | 3 | 0 | GM LR | - | - |
| BillboardGui | GM MR | `KÄ±yafet DolabÄ±/Folder/KapÄ±/Nameplate` | true | true | 3 | 0 | GM MR | - | - |
| BillboardGui | Model | `DB MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/Nameplate` | true | true | 3 | 0 | DB MR | - | - |
| BillboardGui | SM HR & HC | `KÄ±yafet DolabÄ±/Folder/KapÄ±/Nameplate` | true | true | 3 | 0 | SM HR | - | - |
| BillboardGui | SM LR | `KÄ±yafet DolabÄ±/Folder/KapÄ±/Nameplate` | true | true | 3 | 0 | SM LR | - | - |
| SurfaceGui | SM LR | `KÄ±yafet/Kol/Part/SurfaceGui` | true | true | 2 | 0 | Kabin GÃ¶revlisi | - | - |
| SurfaceGui | SM LR | `KÄ±yafet/Kol/Part/SurfaceGui` | true | true | 2 | 0 | NO:59 | - | - |
| BillboardGui | SM MR | `KÄ±yafet DolabÄ±/Folder/KapÄ±/Nameplate` | true | true | 3 | 0 | SM MR | - | - |

Not: `Bağlı scriptler` = GUI altındaki scriptler + kaynağında bu GUI adını `WaitForChild/FindFirstChild` ile arayan scriptler. Adornee = BillboardGui/SurfaceGui'nin bağlandığı nesne (varsa).

## ProximityPrompt'lar (etkileşim noktaları)

| Sistem | Yol (sistem içi) | ActionText | ObjectText | HoldDuration | MaxActivationDistance | Enabled |
|---|---|---|---|---:|---:|---|
| DB HR | `KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` | Giy | - | 1 | 5 | true |
| Model | `DB MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` | Giy | - | 1 | 5 | true |
| DB LR | `KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` | Giy | - | 1 | 5 | true |
| SM LR | `KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` | Giy | - | 1 | 5 | true |
| SM MR | `KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` | Giy | - | 1 | 5 | true |
| SM HR & HC | `KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` | Giy | - | 1 | 5 | true |
| GM HR & HC | `KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` | Giy | - | 1 | 5 | true |
| GM MR | `KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` | Giy | - | 1 | 5 | true |
| GM LR | `KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` | Giy | - | 1 | 5 | true |
| DENETÄ°M HR | `KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` | Giy | - | 1 | 5 | true |
| DENETÄ°M HR | `KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` | Giy | - | 1 | 5 | true |
| GM LR | `KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` | Giy | - | 1 | 5 | true |

## Etkileşimli Butonlar (TextButton / ImageButton)

| Buton adı | Metin | Bulunduğu GUI | Sistem |
|---|---|---|---|
| - | - | - | - |

Butonların hangi fonksiyonu çağırdığı `MouseButton1Click:Connect` / `Activated:Connect` satırlarındaki callback'lerden anlaşılır; ilgili scriptin tam kaynağı `02_scriptler.md` içindedir (ilgili GUI scriptlerine yukarıdaki tablodan bak).


<!-- ==================== 11_ses_anim_asset.md ==================== -->

# 11 — SES, ANİMASYON VE GÖRSEL VARLIK HARİTASI

- Sound nesnesi: **0**  |  Animation: **0**  |  Görsel/doku farklı asset: **40**  |  Mesh farklı asset: **9**  |  Script içi farklı asset: **0**

## Sesler (Sound)

| Sistem | Yol (sistem içi) | Ad | SoundId | Ses | Looped | Playing |
|---|---|---|---|---:|---|---|

## Animasyonlar (Animation)

- Bu dosyada Animation nesnesi yok. (Animasyonlar script içinde `AnimationId`/`LoadAnimation` ile yükleniyor olabilir; script içi asset tablosuna bak.)

## Görsel / Doku Assetleri (Image, Texture, Particle, Beam, Trail, SurfaceAppearance...)

| Asset | Kullanan nesne sayısı | Örnek kullanımlar (ilk 3) |
|---|---:|---|
| `rbxassetid://321324755` | 66 | `Texture` [TextureContent]<br>`Texture` [TextureContent]<br>`Texture` [TextureContent] |
| `rbxassetid://88344885779935` | 36 | `KapÄ±` [Content]<br>`KapalÄ±` [Content]<br>`AÃ§Ä±k` [Content] |
| `rbxasset://textures/face.png` | 12 | `face` [TextureContent]<br>`face` [TextureContent]<br>`face` [TextureContent] |
| `rbxassetid://123150815512723` | 12 | `ParÃ§a` [Content]<br>`ParÃ§a` [Content]<br>`ParÃ§a` [Content] |
| `rbxassetid://411984775` | 10 | `Hair2` [Content]<br>`Hair2` [Content]<br>`Hair2` [Content] |
| `rbxassetid://563518024` | 10 | `Union` [Content]<br>`Union` [Content]<br>`Union` [Content] |
| `rbxassetid://2712429165` | 9 | `Union` [Content]<br>`Union` [Content]<br>`Union` [Content] |
| `rbxassetid://2712429241` | 9 | `Union` [Content]<br>`Union` [Content]<br>`Union` [Content] |
| `rbxassetid://18974305933` | 9 | `Union` [Content]<br>`Union` [Content]<br>`Union` [Content] |
| `rbxassetid://490359064` | 8 | `Boot1` [Content]<br>`Boot2` [Content]<br>`Boot1` [Content] |
| `rbxassetid://316374559` | 8 | `Pants` [Content]<br>`Pants` [Content]<br>`Pants` [Content] |
| `rbxassetid://316374570` | 8 | `Pouch` [Content]<br>`Pouch` [Content]<br>`Pouch` [Content] |
| `rbxassetid://316374564` | 8 | `Pouch` [Content]<br>`Pouch` [Content]<br>`Pouch` [Content] |
| `rbxassetid://302773093` | 4 | `Belt` [Content]<br>`Belt` [Content]<br>`Belt` [Content] |
| `rbxassetid://316374551` | 4 | `Sash` [Content]<br>`Sash` [Content]<br>`Sash` [Content] |
| `rbxassetid://4821410226` | 4 | `Union` [Content]<br>`Union` [Content]<br>`Union` [Content] |
| `rbxassetid://4821410193` | 4 | `Union` [Content]<br>`Union` [Content]<br>`Union` [Content] |
| `rbxassetid://4821410158` | 4 | `Union` [Content]<br>`Union` [Content]<br>`Union` [Content] |
| `rbxassetid://11918561733` | 3 | `Part` [Content]<br>`Part` [Content]<br>`Part` [Content] |
| `rbxassetid://13152798598` | 3 | `Pants` [PantsTemplateContent]<br>`Pants` [PantsTemplateContent]<br>`Pants` [PantsTemplateContent] |
| `rbxassetid://13152796994` | 3 | `Shirt` [ShirtTemplateContent]<br>`Shirt` [ShirtTemplateContent]<br>`Shirt` [ShirtTemplateContent] |
| `rbxassetid://294857785` | 2 | `Part` [Content]<br>`Part` [Content] |
| `rbxassetid://294857786` | 2 | `Part` [Content]<br>`Part` [Content] |
| `rbxassetid://358632068` | 2 | `Part` [Content]<br>`Part` [Content] |
| `rbxassetid://12497237975` | 2 | `Shirt` [ShirtTemplateContent]<br>`Shirt` [ShirtTemplateContent] |
| `rbxassetid://12497239501` | 2 | `Pants` [PantsTemplateContent]<br>`Pants` [PantsTemplateContent] |
| `rbxassetid://16267618782` | 1 | `Pants` [PantsTemplateContent] |
| `rbxassetid://16267632354` | 1 | `Shirt` [ShirtTemplateContent] |
| `rbxassetid://16267613306` | 1 | `Pants` [PantsTemplateContent] |
| `rbxassetid://16267627541` | 1 | `Shirt` [ShirtTemplateContent] |
| `rbxassetid://16267608734` | 1 | `Pants` [PantsTemplateContent] |
| `rbxassetid://16267623271` | 1 | `Shirt` [ShirtTemplateContent] |
| `rbxassetid://11781589018` | 1 | `Pants` [PantsTemplateContent] |
| `rbxassetid://11781583972` | 1 | `Shirt` [ShirtTemplateContent] |
| `rbxassetid://12497222017` | 1 | `Shirt` [ShirtTemplateContent] |
| `rbxassetid://12497226284` | 1 | `Pants` [PantsTemplateContent] |
| `rbxassetid://11766025394` | 1 | `Shirt` [ShirtTemplateContent] |
| `rbxassetid://11766026616` | 1 | `Pants` [PantsTemplateContent] |
| `rbxassetid://13759968112` | 1 | `Pants` [PantsTemplateContent] |
| `rbxassetid://13759967166` | 1 | `Shirt` [ShirtTemplateContent] |

## Mesh Assetleri (MeshId, TextureID)

| Asset | Kullanan nesne sayısı | Örnek kullanımlar (ilk 3) |
|---|---:|---|
| `rbxassetid://14011403146` | 9 | `Cap_Circle.004 (1)` [MeshContent]<br>`Cap_Circle.004 (1)` [MeshContent]<br>`Cap_Circle.004 (1)` [MeshContent] |
| `rbxassetid://14011401729` | 9 | `Cap_Plane (1)` [MeshContent]<br>`Cap_Plane (1)` [MeshContent]<br>`Cap_Plane (1)` [MeshContent] |
| `rbxassetid://14011402036` | 9 | `Cap_Plane.001 (1)` [MeshContent]<br>`Cap_Plane.001 (1)` [MeshContent]<br>`Cap_Plane.001 (1)` [MeshContent] |
| `rbxassetid://14011402417` | 9 | `Cap_Plane.002 (1)` [MeshContent]<br>`Cap_Plane.002 (1)` [MeshContent]<br>`Cap_Plane.002 (1)` [MeshContent] |
| `rbxassetid://14011403342` | 9 | `Cap_Plane.003 (1)` [MeshContent]<br>`Cap_Plane.003 (1)` [MeshContent]<br>`Cap_Plane.003 (1)` [MeshContent] |
| `rbxassetid://14011402237` | 9 | `Cap_Plane.005 (1)` [MeshContent]<br>`Cap_Plane.005 (1)` [MeshContent]<br>`Cap_Plane.005 (1)` [MeshContent] |
| `rbxassetid://14011403619` | 9 | `Cap_Plane.006` [MeshContent]<br>`Cap_Plane.006` [MeshContent]<br>`Cap_Plane.006` [MeshContent] |
| `rbxassetid://7865102867` | 1 | `SBS TV-102 PC` [MeshContent] |
| `rbxassetid://13783875241` | 1 | `Beret` [MeshContent] |

## Script İçi Asset Referansları (rbxassetid / rbxasset)

- Scriptlerde asset referansı bulunamadı.

## Asset - Script İlişkisi (ses/görsel ID'si scriptte geçiyor mu?)

Bir sesin/görselin hangi scriptten tetiklendiğini bulmak için Sound/Image nesnesinin adı veya ID'si script kaynağında aranır. Asset ID'leri yukarıdaki tablolarda; script kaynaklarında `SoundId`, `:Play()`, `Image` gibi kullanımlar `02_scriptler.md` / `03_fonksiyon_degisken.md` içinden izlenebilir.


<!-- ==================== 12_diger_sistemler.md ==================== -->

# 12 — DİĞER OYUN SİSTEMLERİ

## Ana Araç Sistemleri Dışındaki Workspace Grupları

| Sistem | Yol | Tür | Nesne | Part | Script (ok/stub) | Satır | Prompt | GUI | Ses | Not / sınıflandırma |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| GM HR & HC | `Workspace/GM HR & HC` | kiyafet | 78 | 40 | 1 (1/0) | 78 | 1 | 1 | 0 | script kaynagi Shirt/Pants iceriyor |
| GM MR | `Workspace/GM MR` | kiyafet | 78 | 40 | 1 (1/0) | 78 | 1 | 1 | 0 | script kaynagi Shirt/Pants iceriyor |
| SM LR | `Workspace/SM LR` | kiyafet | 61 | 23 | 1 (1/0) | 75 | 1 | 3 | 0 | script kaynagi Shirt/Pants iceriyor |
| Model | `Workspace/Model` | kiyafet | 58 | 24 | 1 (1/0) | 69 | 1 | 1 | 0 | script kaynagi Shirt/Pants iceriyor |
| SM MR | `Workspace/SM MR` | kiyafet | 58 | 24 | 1 (1/0) | 72 | 1 | 1 | 0 | script kaynagi Shirt/Pants iceriyor |
| SM HR & HC | `Workspace/SM HR & HC` | kiyafet | 58 | 24 | 1 (1/0) | 72 | 1 | 1 | 0 | script kaynagi Shirt/Pants iceriyor |
| DENETÄ°M HR ×2 | `Workspace/DENETÄ°M HR` | kiyafet | 58 | 24 | 1 (1/0) | 72 | 1 | 1 | 0 | script kaynagi Shirt/Pants iceriyor |
| DENETÄ°M HR ×2 | `Workspace/DENETÄ°M HR` | kiyafet | 58 | 24 | 1 (1/0) | 72 | 1 | 1 | 0 | script kaynagi Shirt/Pants iceriyor |
| DB HR | `Workspace/DB HR` | kiyafet | 57 | 24 | 1 (1/0) | 69 | 1 | 1 | 0 | script kaynagi Shirt/Pants iceriyor |
| DB LR | `Workspace/DB LR` | kiyafet | 57 | 24 | 1 (1/0) | 69 | 1 | 1 | 0 | script kaynagi Shirt/Pants iceriyor |
| GM LR ×2 | `Workspace/GM LR` | kiyafet | 56 | 31 | 1 (1/0) | 78 | 1 | 1 | 0 | script kaynagi Shirt/Pants iceriyor |
| GM LR ×2 | `Workspace/GM LR` | kiyafet | 56 | 31 | 1 (1/0) | 78 | 1 | 1 | 0 | script kaynagi Shirt/Pants iceriyor |

## GM HR & HC

- **Yol:** `Workspace/GM HR & HC`
- **Sınıflandırma:** Kıyafet dolabı — _script kaynagi Shirt/Pants iceriyor_
- **Özet:** 78 nesne, 40 part/mesh (7 MeshPart), 1 script (ok 1 / stub 0), 78 satır kod, 6 bağlantı, 0 kuvvet, 0 remote, 0 ses, 1 GUI, 0 koltuk, 1 prompt

### Scriptler

| Yol (sistem içi) | Sınıf | Rol | Satır | Durum | Özet / ilk yorum |
|---|---|---|---:|---|---|
| `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | Etkileşim / prompt (sunucu) | 78 | ok | local frame = script.Parent |

### Remote İletişimi

- Bu sistem altında RemoteEvent/RemoteFunction yok.

### Fizik / Bağlantılar

- Bağlantı türleri: Weld ×6
- Kuvvet/mover nesneleri: 0

| Sınıf | Yol (sistem içi) | Part0 | Part1 |
|---|---|---|---|
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Circle.004 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Circle.004 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.001 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.001 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.002 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.002 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.005 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.005 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.006` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.006` |

### GUI, Prompt ve Ses

- GUI kapları: `KÄ±yafet DolabÄ±/Folder/KapÄ±/Nameplate` (BillboardGui, 0 buton, 0 script)
- ProximityPrompt'lar: `KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` [Giy]
- Ses nesnesi: 0  |  ParticleEmitter: 0  |  Değer nesnesi: 1
- Değer nesneleri (ilk 1): `TakÄ±mDurumu=true`

### Dokunmadan Önce: Etki Analizi

- **Çekirdek scriptler (satırca en büyük):** `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`
- **Grup dışı nesne adlarına bağımlılık (WaitForChild):** `Açık`, `Kapalı`, `KıyafetModule`
- ℹ Bu sistemdeki bazı scriptler (78 satır) başka sistemlerle birebir aynı: `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`

### Test Adımları (Studio)

- [ ] Prompt ile dolaba yaklaş → kıyafet (Shirt/Pants/kask) doğru uygulanıyor mu?
- [ ] Hızlı iki kez tetiklemede debounce çalışıyor mu?
- [ ] Takım/grup kontrolü kaynakta 'Team' geçiyor; yanlış takımdaki oyuncu engelleniyor mu?

## GM MR

- **Yol:** `Workspace/GM MR`
- **Sınıflandırma:** Kıyafet dolabı — _script kaynagi Shirt/Pants iceriyor_
- **Özet:** 78 nesne, 40 part/mesh (7 MeshPart), 1 script (ok 1 / stub 0), 78 satır kod, 6 bağlantı, 0 kuvvet, 0 remote, 0 ses, 1 GUI, 0 koltuk, 1 prompt

### Scriptler

| Yol (sistem içi) | Sınıf | Rol | Satır | Durum | Özet / ilk yorum |
|---|---|---|---:|---|---|
| `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | Etkileşim / prompt (sunucu) | 78 | ok | local frame = script.Parent |

### Remote İletişimi

- Bu sistem altında RemoteEvent/RemoteFunction yok.

### Fizik / Bağlantılar

- Bağlantı türleri: Weld ×6
- Kuvvet/mover nesneleri: 0

| Sınıf | Yol (sistem içi) | Part0 | Part1 |
|---|---|---|---|
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Circle.004 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Circle.004 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.001 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.001 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.002 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.002 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.005 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.005 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.006` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.006` |

### GUI, Prompt ve Ses

- GUI kapları: `KÄ±yafet DolabÄ±/Folder/KapÄ±/Nameplate` (BillboardGui, 0 buton, 0 script)
- ProximityPrompt'lar: `KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` [Giy]
- Ses nesnesi: 0  |  ParticleEmitter: 0  |  Değer nesnesi: 1
- Değer nesneleri (ilk 1): `TakÄ±mDurumu=true`

### Dokunmadan Önce: Etki Analizi

- **Çekirdek scriptler (satırca en büyük):** `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`
- **Grup dışı nesne adlarına bağımlılık (WaitForChild):** `Açık`, `Kapalı`, `KıyafetModule`
- ℹ Bu sistemdeki bazı scriptler (78 satır) başka sistemlerle birebir aynı: `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`

### Test Adımları (Studio)

- [ ] Prompt ile dolaba yaklaş → kıyafet (Shirt/Pants/kask) doğru uygulanıyor mu?
- [ ] Hızlı iki kez tetiklemede debounce çalışıyor mu?
- [ ] Takım/grup kontrolü kaynakta 'Team' geçiyor; yanlış takımdaki oyuncu engelleniyor mu?

## SM LR

- **Yol:** `Workspace/SM LR`
- **Sınıflandırma:** Kıyafet dolabı — _script kaynagi Shirt/Pants iceriyor_
- **Özet:** 61 nesne, 23 part/mesh (2 MeshPart), 1 script (ok 1 / stub 0), 75 satır kod, 0 bağlantı, 0 kuvvet, 0 remote, 0 ses, 3 GUI, 0 koltuk, 1 prompt

### Scriptler

| Yol (sistem içi) | Sınıf | Rol | Satır | Durum | Özet / ilk yorum |
|---|---|---|---:|---|---|
| `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | Etkileşim / prompt (sunucu) | 75 | ok | local frame = script.Parent |

### Remote İletişimi

- Bu sistem altında RemoteEvent/RemoteFunction yok.

### Fizik / Bağlantılar

- Bu grupta fizik bağlantısı/koltuk yok.

### GUI, Prompt ve Ses

- GUI kapları: `KÄ±yafet DolabÄ±/Folder/KapÄ±/Nameplate` (BillboardGui, 0 buton, 0 script); `KÄ±yafet/Kol/Part/SurfaceGui` (SurfaceGui, 0 buton, 0 script); `KÄ±yafet/Kol/Part/SurfaceGui` (SurfaceGui, 0 buton, 0 script)
- ProximityPrompt'lar: `KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` [Giy]
- Ses nesnesi: 0  |  ParticleEmitter: 0  |  Değer nesnesi: 1
- Değer nesneleri (ilk 1): `TakÄ±mDurumu=true`

### Dokunmadan Önce: Etki Analizi

- **Çekirdek scriptler (satırca en büyük):** `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`
- **Grup dışı nesne adlarına bağımlılık (WaitForChild):** `Açık`, `Kapalı`, `KıyafetModule`

### Test Adımları (Studio)

- [ ] Prompt ile dolaba yaklaş → kıyafet (Shirt/Pants/kask) doğru uygulanıyor mu?
- [ ] Hızlı iki kez tetiklemede debounce çalışıyor mu?
- [ ] Takım/grup kontrolü kaynakta 'Team' geçiyor; yanlış takımdaki oyuncu engelleniyor mu?

## Model

- **Yol:** `Workspace/Model`
- **Sınıflandırma:** Kıyafet dolabı — _script kaynagi Shirt/Pants iceriyor_
- **Özet:** 58 nesne, 24 part/mesh (7 MeshPart), 1 script (ok 1 / stub 0), 69 satır kod, 6 bağlantı, 0 kuvvet, 0 remote, 0 ses, 1 GUI, 0 koltuk, 1 prompt

### Scriptler

| Yol (sistem içi) | Sınıf | Rol | Satır | Durum | Özet / ilk yorum |
|---|---|---|---:|---|---|
| `DB MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | Etkileşim / prompt (sunucu) | 69 | ok | local frame = script.Parent |

### Remote İletişimi

- Bu sistem altında RemoteEvent/RemoteFunction yok.

### Fizik / Bağlantılar

- Bağlantı türleri: Weld ×6
- Kuvvet/mover nesneleri: 0

| Sınıf | Yol (sistem içi) | Part0 | Part1 |
|---|---|---|---|
| Weld | `DB MR/KÄ±yafet/Kask/Middle/Meshes/Cap_Circle.004 (1)` | `DB MR/KÄ±yafet/Kask/Middle` | `DB MR/KÄ±yafet/Kask/Meshes/Cap_Circle.004 (1)` |
| Weld | `DB MR/KÄ±yafet/Kask/Middle/Meshes/Cap_Plane (1)` | `DB MR/KÄ±yafet/Kask/Middle` | `DB MR/KÄ±yafet/Kask/Meshes/Cap_Plane (1)` |
| Weld | `DB MR/KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.001 (1)` | `DB MR/KÄ±yafet/Kask/Middle` | `DB MR/KÄ±yafet/Kask/Meshes/Cap_Plane.001 (1)` |
| Weld | `DB MR/KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.002 (1)` | `DB MR/KÄ±yafet/Kask/Middle` | `DB MR/KÄ±yafet/Kask/Meshes/Cap_Plane.002 (1)` |
| Weld | `DB MR/KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.005 (1)` | `DB MR/KÄ±yafet/Kask/Middle` | `DB MR/KÄ±yafet/Kask/Meshes/Cap_Plane.005 (1)` |
| Weld | `DB MR/KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.006` | `DB MR/KÄ±yafet/Kask/Middle` | `DB MR/KÄ±yafet/Kask/Meshes/Cap_Plane.006` |

### GUI, Prompt ve Ses

- GUI kapları: `DB MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/Nameplate` (BillboardGui, 0 buton, 0 script)
- ProximityPrompt'lar: `DB MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` [Giy]
- Ses nesnesi: 0  |  ParticleEmitter: 0  |  Değer nesnesi: 1
- Değer nesneleri (ilk 1): `TakÄ±mDurumu=true`

### Dokunmadan Önce: Etki Analizi

- **Çekirdek scriptler (satırca en büyük):** `DB MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`
- **Grup dışı nesne adlarına bağımlılık (WaitForChild):** `Açık`, `Kapalı`, `KıyafetModule`
- ℹ Bu sistemdeki bazı scriptler (69 satır) başka sistemlerle birebir aynı: `DB MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`

### Test Adımları (Studio)

- [ ] Prompt ile dolaba yaklaş → kıyafet (Shirt/Pants/kask) doğru uygulanıyor mu?
- [ ] Hızlı iki kez tetiklemede debounce çalışıyor mu?
- [ ] Takım/grup kontrolü kaynakta 'Team' geçiyor; yanlış takımdaki oyuncu engelleniyor mu?

## SM MR

- **Yol:** `Workspace/SM MR`
- **Sınıflandırma:** Kıyafet dolabı — _script kaynagi Shirt/Pants iceriyor_
- **Özet:** 58 nesne, 24 part/mesh (7 MeshPart), 1 script (ok 1 / stub 0), 72 satır kod, 6 bağlantı, 0 kuvvet, 0 remote, 0 ses, 1 GUI, 0 koltuk, 1 prompt

### Scriptler

| Yol (sistem içi) | Sınıf | Rol | Satır | Durum | Özet / ilk yorum |
|---|---|---|---:|---|---|
| `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | Etkileşim / prompt (sunucu) | 72 | ok | local frame = script.Parent |

### Remote İletişimi

- Bu sistem altında RemoteEvent/RemoteFunction yok.

### Fizik / Bağlantılar

- Bağlantı türleri: Weld ×6
- Kuvvet/mover nesneleri: 0

| Sınıf | Yol (sistem içi) | Part0 | Part1 |
|---|---|---|---|
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Circle.004 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Circle.004 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.001 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.001 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.002 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.002 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.006` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.006` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.005 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.005 (1)` |

### GUI, Prompt ve Ses

- GUI kapları: `KÄ±yafet DolabÄ±/Folder/KapÄ±/Nameplate` (BillboardGui, 0 buton, 0 script)
- ProximityPrompt'lar: `KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` [Giy]
- Ses nesnesi: 0  |  ParticleEmitter: 0  |  Değer nesnesi: 1
- Değer nesneleri (ilk 1): `TakÄ±mDurumu=true`

### Dokunmadan Önce: Etki Analizi

- **Çekirdek scriptler (satırca en büyük):** `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`
- **Grup dışı nesne adlarına bağımlılık (WaitForChild):** `Açık`, `Kapalı`, `KıyafetModule`
- ℹ Bu sistemdeki bazı scriptler (72 satır) başka sistemlerle birebir aynı: `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`

### Test Adımları (Studio)

- [ ] Prompt ile dolaba yaklaş → kıyafet (Shirt/Pants/kask) doğru uygulanıyor mu?
- [ ] Hızlı iki kez tetiklemede debounce çalışıyor mu?
- [ ] Takım/grup kontrolü kaynakta 'Team' geçiyor; yanlış takımdaki oyuncu engelleniyor mu?

## SM HR & HC

- **Yol:** `Workspace/SM HR & HC`
- **Sınıflandırma:** Kıyafet dolabı — _script kaynagi Shirt/Pants iceriyor_
- **Özet:** 58 nesne, 24 part/mesh (7 MeshPart), 1 script (ok 1 / stub 0), 72 satır kod, 6 bağlantı, 0 kuvvet, 0 remote, 0 ses, 1 GUI, 0 koltuk, 1 prompt

### Scriptler

| Yol (sistem içi) | Sınıf | Rol | Satır | Durum | Özet / ilk yorum |
|---|---|---|---:|---|---|
| `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | Etkileşim / prompt (sunucu) | 72 | ok | local frame = script.Parent |

### Remote İletişimi

- Bu sistem altında RemoteEvent/RemoteFunction yok.

### Fizik / Bağlantılar

- Bağlantı türleri: Weld ×6
- Kuvvet/mover nesneleri: 0

| Sınıf | Yol (sistem içi) | Part0 | Part1 |
|---|---|---|---|
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Circle.004 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Circle.004 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.001 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.001 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.002 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.002 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.005 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.005 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.006` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.006` |

### GUI, Prompt ve Ses

- GUI kapları: `KÄ±yafet DolabÄ±/Folder/KapÄ±/Nameplate` (BillboardGui, 0 buton, 0 script)
- ProximityPrompt'lar: `KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` [Giy]
- Ses nesnesi: 0  |  ParticleEmitter: 0  |  Değer nesnesi: 1
- Değer nesneleri (ilk 1): `TakÄ±mDurumu=true`

### Dokunmadan Önce: Etki Analizi

- **Çekirdek scriptler (satırca en büyük):** `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`
- **Grup dışı nesne adlarına bağımlılık (WaitForChild):** `Açık`, `Kapalı`, `KıyafetModule`
- ℹ Bu sistemdeki bazı scriptler (72 satır) başka sistemlerle birebir aynı: `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`

### Test Adımları (Studio)

- [ ] Prompt ile dolaba yaklaş → kıyafet (Shirt/Pants/kask) doğru uygulanıyor mu?
- [ ] Hızlı iki kez tetiklemede debounce çalışıyor mu?
- [ ] Takım/grup kontrolü kaynakta 'Team' geçiyor; yanlış takımdaki oyuncu engelleniyor mu?

## DENETÄ°M HR

- **Yol:** `Workspace/DENETÄ°M HR`
- **Sınıflandırma:** Kıyafet dolabı — _script kaynagi Shirt/Pants iceriyor_
- **Özet:** 58 nesne, 24 part/mesh (7 MeshPart), 1 script (ok 1 / stub 0), 72 satır kod, 6 bağlantı, 0 kuvvet, 0 remote, 0 ses, 1 GUI, 0 koltuk, 1 prompt

### Scriptler

| Yol (sistem içi) | Sınıf | Rol | Satır | Durum | Özet / ilk yorum |
|---|---|---|---:|---|---|
| `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | Etkileşim / prompt (sunucu) | 72 | ok | local frame = script.Parent |

### Remote İletişimi

- Bu sistem altında RemoteEvent/RemoteFunction yok.

### Fizik / Bağlantılar

- Bağlantı türleri: Weld ×6
- Kuvvet/mover nesneleri: 0

| Sınıf | Yol (sistem içi) | Part0 | Part1 |
|---|---|---|---|
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Circle.004 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Circle.004 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.001 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.001 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.002 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.002 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.005 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.005 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.006` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.006` |

### GUI, Prompt ve Ses

- GUI kapları: `KÄ±yafet DolabÄ±/Folder/KapÄ±/Nameplate` (BillboardGui, 0 buton, 0 script)
- ProximityPrompt'lar: `KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` [Giy]
- Ses nesnesi: 0  |  ParticleEmitter: 0  |  Değer nesnesi: 1
- Değer nesneleri (ilk 1): `TakÄ±mDurumu=true`

### Dokunmadan Önce: Etki Analizi

- **Çekirdek scriptler (satırca en büyük):** `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`
- **Grup dışı nesne adlarına bağımlılık (WaitForChild):** `Açık`, `Kapalı`, `KıyafetModule`
- ℹ Bu sistemdeki bazı scriptler (72 satır) başka sistemlerle birebir aynı: `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`, `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`

### Test Adımları (Studio)

- [ ] Prompt ile dolaba yaklaş → kıyafet (Shirt/Pants/kask) doğru uygulanıyor mu?
- [ ] Hızlı iki kez tetiklemede debounce çalışıyor mu?
- [ ] Takım/grup kontrolü kaynakta 'Team' geçiyor; yanlış takımdaki oyuncu engelleniyor mu?

## DB HR

- **Yol:** `Workspace/DB HR`
- **Sınıflandırma:** Kıyafet dolabı — _script kaynagi Shirt/Pants iceriyor_
- **Özet:** 57 nesne, 24 part/mesh (7 MeshPart), 1 script (ok 1 / stub 0), 69 satır kod, 6 bağlantı, 0 kuvvet, 0 remote, 0 ses, 1 GUI, 0 koltuk, 1 prompt

### Scriptler

| Yol (sistem içi) | Sınıf | Rol | Satır | Durum | Özet / ilk yorum |
|---|---|---|---:|---|---|
| `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | Etkileşim / prompt (sunucu) | 69 | ok | local frame = script.Parent |

### Remote İletişimi

- Bu sistem altında RemoteEvent/RemoteFunction yok.

### Fizik / Bağlantılar

- Bağlantı türleri: Weld ×6
- Kuvvet/mover nesneleri: 0

| Sınıf | Yol (sistem içi) | Part0 | Part1 |
|---|---|---|---|
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Circle.004 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Circle.004 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.001 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.001 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.002 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.002 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.005 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.005 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.006` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.006` |

### GUI, Prompt ve Ses

- GUI kapları: `KÄ±yafet DolabÄ±/Folder/KapÄ±/Nameplate` (BillboardGui, 0 buton, 0 script)
- ProximityPrompt'lar: `KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` [Giy]
- Ses nesnesi: 0  |  ParticleEmitter: 0  |  Değer nesnesi: 1
- Değer nesneleri (ilk 1): `TakÄ±mDurumu=true`

### Dokunmadan Önce: Etki Analizi

- **Çekirdek scriptler (satırca en büyük):** `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`
- **Grup dışı nesne adlarına bağımlılık (WaitForChild):** `Açık`, `Kapalı`, `KıyafetModule`
- ℹ Bu sistemdeki bazı scriptler (69 satır) başka sistemlerle birebir aynı: `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`

### Test Adımları (Studio)

- [ ] Prompt ile dolaba yaklaş → kıyafet (Shirt/Pants/kask) doğru uygulanıyor mu?
- [ ] Hızlı iki kez tetiklemede debounce çalışıyor mu?
- [ ] Takım/grup kontrolü kaynakta 'Team' geçiyor; yanlış takımdaki oyuncu engelleniyor mu?

## DB LR

- **Yol:** `Workspace/DB LR`
- **Sınıflandırma:** Kıyafet dolabı — _script kaynagi Shirt/Pants iceriyor_
- **Özet:** 57 nesne, 24 part/mesh (7 MeshPart), 1 script (ok 1 / stub 0), 69 satır kod, 6 bağlantı, 0 kuvvet, 0 remote, 0 ses, 1 GUI, 0 koltuk, 1 prompt

### Scriptler

| Yol (sistem içi) | Sınıf | Rol | Satır | Durum | Özet / ilk yorum |
|---|---|---|---:|---|---|
| `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | Etkileşim / prompt (sunucu) | 69 | ok | local frame = script.Parent |

### Remote İletişimi

- Bu sistem altında RemoteEvent/RemoteFunction yok.

### Fizik / Bağlantılar

- Bağlantı türleri: Weld ×6
- Kuvvet/mover nesneleri: 0

| Sınıf | Yol (sistem içi) | Part0 | Part1 |
|---|---|---|---|
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Circle.004 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Circle.004 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.001 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.001 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.002 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.002 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.005 (1)` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.005 (1)` |
| Weld | `KÄ±yafet/Kask/Middle/Meshes/Cap_Plane.006` | `KÄ±yafet/Kask/Middle` | `KÄ±yafet/Kask/Meshes/Cap_Plane.006` |

### GUI, Prompt ve Ses

- GUI kapları: `KÄ±yafet DolabÄ±/Folder/KapÄ±/Nameplate` (BillboardGui, 0 buton, 0 script)
- ProximityPrompt'lar: `KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` [Giy]
- Ses nesnesi: 0  |  ParticleEmitter: 0  |  Değer nesnesi: 1
- Değer nesneleri (ilk 1): `TakÄ±mDurumu=true`

### Dokunmadan Önce: Etki Analizi

- **Çekirdek scriptler (satırca en büyük):** `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`
- **Grup dışı nesne adlarına bağımlılık (WaitForChild):** `Açık`, `Kapalı`, `KıyafetModule`
- ℹ Bu sistemdeki bazı scriptler (69 satır) başka sistemlerle birebir aynı: `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`

### Test Adımları (Studio)

- [ ] Prompt ile dolaba yaklaş → kıyafet (Shirt/Pants/kask) doğru uygulanıyor mu?
- [ ] Hızlı iki kez tetiklemede debounce çalışıyor mu?
- [ ] Takım/grup kontrolü kaynakta 'Team' geçiyor; yanlış takımdaki oyuncu engelleniyor mu?

## GM LR

- **Yol:** `Workspace/GM LR`
- **Sınıflandırma:** Kıyafet dolabı — _script kaynagi Shirt/Pants iceriyor_
- **Özet:** 56 nesne, 31 part/mesh (0 MeshPart), 1 script (ok 1 / stub 0), 78 satır kod, 0 bağlantı, 0 kuvvet, 0 remote, 0 ses, 1 GUI, 0 koltuk, 1 prompt

### Scriptler

| Yol (sistem içi) | Sınıf | Rol | Satır | Durum | Özet / ilk yorum |
|---|---|---|---:|---|---|
| `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | Etkileşim / prompt (sunucu) | 78 | ok | local frame = script.Parent |

### Remote İletişimi

- Bu sistem altında RemoteEvent/RemoteFunction yok.

### Fizik / Bağlantılar

- Bu grupta fizik bağlantısı/koltuk yok.

### GUI, Prompt ve Ses

- GUI kapları: `KÄ±yafet DolabÄ±/Folder/KapÄ±/Nameplate` (BillboardGui, 0 buton, 0 script)
- ProximityPrompt'lar: `KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` [Giy]
- Ses nesnesi: 0  |  ParticleEmitter: 0  |  Değer nesnesi: 1
- Değer nesneleri (ilk 1): `TakÄ±mDurumu=true`

### Dokunmadan Önce: Etki Analizi

- **Çekirdek scriptler (satırca en büyük):** `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`
- **Grup dışı nesne adlarına bağımlılık (WaitForChild):** `Açık`, `Kapalı`, `KıyafetModule`
- ℹ Bu sistemdeki bazı scriptler (78 satır) başka sistemlerle birebir aynı: `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`, `KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`

### Test Adımları (Studio)

- [ ] Prompt ile dolaba yaklaş → kıyafet (Shirt/Pants/kask) doğru uygulanıyor mu?
- [ ] Hızlı iki kez tetiklemede debounce çalışıyor mu?
- [ ] Takım/grup kontrolü kaynakta 'Team' geçiyor; yanlış takımdaki oyuncu engelleniyor mu?

## Dekor / Statik Modeller (script yok)

| Model | Yol | Nesne | Part | Adet |
|---|---|---:|---:|---:|

## Workspace Dışı Servisler / Konteynerler

| Servis | Doğrudan çocuk | Önemli içerik / not |
|---|---:|---|

## Attribute'lar ve CollectionService Tag'leri (XML'de kalanlar)

- XML'de çözülebilir Attribute/Tag bulunamadı. binary dosyalarda Lune dönüşümü Attribute'ları düşürebilir; orijinal XML ile tekrar analiz daha doğru sonuç verir.

## Kopyalanmış / Tekrar Eden Scriptler (bakım riski)

Aynı normalize kaynağa sahip script grupları (kopyala-yapıştır framework'ler):

| Satır | Kopya sayısı | Aynı kaynaklı yollar (ilk 6) |
|---:|---:|---|
| 78 | 4 | `Workspace/GM HR & HC/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`<br>`Workspace/GM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`<br>`Workspace/GM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`<br>`Workspace/GM MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` |
| 72 | 4 | `Workspace/DENETÄ°M HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`<br>`Workspace/DENETÄ°M HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`<br>`Workspace/SM HR & HC/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`<br>`Workspace/SM MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` |
| 69 | 3 | `Workspace/DB HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`<br>`Workspace/DB LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`<br>`Workspace/Model/DB MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` |

Birini değiştirmek diğer kopyaları etkilemez; ancak hata düzeltmeleri tüm kopyalara ayrı ayrı uygulanmalıdır.


<!-- ==================== 13_bagimlilik_haritasi.md ==================== -->

# 13 — SCRIPT BAĞIMLILIK HARİTASI

## require() Grafiği

**Özet:** 12 require kenarı — **0 çözüldü**, **12 çözülemedi** (1 farklı ifade). Çözülemeyenlerin dağılımı: çözülemedi: 12. `dinamik değişken`/`dinamik ifade` olanlar statik olarak bilinemeyen çalışma zamanı değerleridir; `harici model` olanlar rbxassetid ile yüklenen dış modüllerdir; `çözülemedi` olanlar eksik veya bağlantısı kopuk modül işaretidir.

| Kaynak script | Kaynak sınıf | Satır | İfade | Hedef (çözüm) | Durum |
|---|---|---:|---|---|---|
| `Workspace/DB HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 10 | `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` | çözülemedi | ⚠ çözülemedi |
| `Workspace/DB LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 10 | `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` | çözülemedi | ⚠ çözülemedi |
| `Workspace/DENETÄ°M HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 10 | `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` | çözülemedi | ⚠ çözülemedi |
| `Workspace/DENETÄ°M HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 10 | `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` | çözülemedi | ⚠ çözülemedi |
| `Workspace/GM HR & HC/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 10 | `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` | çözülemedi | ⚠ çözülemedi |
| `Workspace/GM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 10 | `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` | çözülemedi | ⚠ çözülemedi |
| `Workspace/GM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 10 | `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` | çözülemedi | ⚠ çözülemedi |
| `Workspace/GM MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 10 | `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` | çözülemedi | ⚠ çözülemedi |
| `Workspace/Model/DB MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 10 | `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` | çözülemedi | ⚠ çözülemedi |
| `Workspace/SM HR & HC/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 10 | `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` | çözülemedi | ⚠ çözülemedi |
| `Workspace/SM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 10 | `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` | çözülemedi | ⚠ çözülemedi |
| `Workspace/SM MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 10 | `game.ServerScriptService.Config:WaitForChild("KıyafetModule")` | çözülemedi | ⚠ çözülemedi |

## Nesne Adı Bağımlılıkları (WaitForChild / FindFirstChild) — Etki Sıcak Noktaları

Bir nesnenin adını değiştirmek veya silmek, onu `WaitForChild("...")` ile arayan tüm scriptleri etkiler. En çok referans alınan adlar:

| Nesne adı | Kaç script kullanıyor | Eşleşen nesne sayısı | İlk eşleşen yol | Kullanan scriptler (ilk 5) |
|---|---:|---:|---|---|
| `Açık` | 10 | 0 | `-` | `KapÄ±/KapÄ± Scripti`<br>`KapÄ±/KapÄ± Scripti`<br>`KapÄ±/KapÄ± Scripti`<br>`KapÄ±/KapÄ± Scripti`<br>`KapÄ±/KapÄ± Scripti` |
| `Kapalı` | 10 | 0 | `-` | `KapÄ±/KapÄ± Scripti`<br>`KapÄ±/KapÄ± Scripti`<br>`KapÄ±/KapÄ± Scripti`<br>`KapÄ±/KapÄ± Scripti`<br>`KapÄ±/KapÄ± Scripti` |
| `KıyafetModule` | 10 | 0 | `-` | `KapÄ±/KapÄ± Scripti`<br>`KapÄ±/KapÄ± Scripti`<br>`KapÄ±/KapÄ± Scripti`<br>`KapÄ±/KapÄ± Scripti`<br>`KapÄ±/KapÄ± Scripti` |
| `ProximityPrompt` | 10 | 12 | `Workspace/DB HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/ProximityPrompt` | `KapÄ±/KapÄ± Scripti`<br>`KapÄ±/KapÄ± Scripti`<br>`KapÄ±/KapÄ± Scripti`<br>`KapÄ±/KapÄ± Scripti`<br>`KapÄ±/KapÄ± Scripti` |

## Sistem Bazında Dış Bağımlılıklar

| Sistem | Kendi içinde olmayan nesne adları (ilk 12) | require ile bağlı olduğu dış modüller |
|---|---|---|
| `Workspace/DB HR` | `Açık`, `Kapalı`, `KıyafetModule` | - |
| `Workspace/Model` | `Açık`, `Kapalı`, `KıyafetModule` | - |
| `Workspace/DB LR` | `Açık`, `Kapalı`, `KıyafetModule` | - |
| `Workspace/SM LR` | `Açık`, `Kapalı`, `KıyafetModule` | - |
| `Workspace/SM MR` | `Açık`, `Kapalı`, `KıyafetModule` | - |
| `Workspace/SM HR & HC` | `Açık`, `Kapalı`, `KıyafetModule` | - |
| `Workspace/GM HR & HC` | `Açık`, `Kapalı`, `KıyafetModule` | - |
| `Workspace/GM MR` | `Açık`, `Kapalı`, `KıyafetModule` | - |
| `Workspace/GM LR` | `Açık`, `Kapalı`, `KıyafetModule` | - |
| `Workspace/DENETÄ°M HR` | `Açık`, `Kapalı`, `KıyafetModule` | - |
| `Workspace/DENETÄ°M HR` | `Açık`, `Kapalı`, `KıyafetModule` | - |
| `Workspace/GM LR` | `Açık`, `Kapalı`, `KıyafetModule` | - |

## Remote Bağlantıları

Remote ↔ script bağlantıları `05_remote_haritasi.md` içindedir. Her remote için istemci çağıranlar, sunucu dinleyicileri ve parametre imzaları oradadır.


<!-- ==================== 14_guvenlik_hata.md ==================== -->

# 14 — GÜVENLİK, HATA VE KAPSAMA İNCELEMESİ

> Bu bölüm statik tarama sonuçlarıdır. Kesin güvenlik açığı veya hata kanıtı değildir; şüpheli noktaları Studio testiyle doğrulayın.

## 1) Kaynağı Olmayan / Boş Scriptler (kapsama boşlukları)

- Kaynağı olmayan script yok.

## 2) Eski / Deprecated API Kullanımları (uyumluluk riski)

| Script | Sınıf | Satır | Eski API kullanımları |
|---|---|---:|---|
| `Workspace/DB HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 69 | wait() ×6 |
| `Workspace/DB LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 69 | wait() ×6 |
| `Workspace/DENETÄ°M HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 72 | wait() ×6 |
| `Workspace/DENETÄ°M HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 72 | wait() ×6 |
| `Workspace/GM HR & HC/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 78 | wait() ×6 |
| `Workspace/GM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 78 | wait() ×6 |
| `Workspace/GM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 78 | wait() ×6 |
| `Workspace/GM MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 78 | wait() ×6 |
| `Workspace/Model/DB MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 69 | wait() ×6 |
| `Workspace/SM HR & HC/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 72 | wait() ×6 |
| `Workspace/SM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 75 | wait() ×6 |
| `Workspace/SM MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti` | Script | 72 | wait() ×6 |

Not: `wait()`, `spawn()`, `BodyGyro/BodyVelocity`, `ReverbSoundEffect`, `Instance.new(ad, parent)` gibi API'ler eski A-Chassis / eski araç scriptlerinde yaygındır. Yeni Roblox sürümlerinde çalışır ama performans/uyumluluk açısından risklidir.

## 3) Remote Güvenlik Değerlendirmesi

- Otomatik taramada belirgin remote güvenlik uyarısı çıkmadı (yine de tüm istemci çağrıları sunucuda koltuk/yetki/argüman kontrolü açısından elle incelenmeli).

## 4) Özel API Kullanımları (script bazında)

- Kaynağı okunabilen scriptlerde özel API izi yok.

## 5) Grup / Rütbe / Yetki Kontrolleri (kaynakta geçenler)

- Kaynağı okunabilen scriptlerde grup/rütbe kontrolü bulunamadı.

## 6) Ayar / Yetki Değerleri (grup, rütbe, erişim, şifre...)

- Yetki/ayar anahtarı bulunamadı.

## 7) Kopyalanmış Scriptler (bakım / hata riski)

- **3** farklı kaynak kodu birden fazla yolda birebir kopyalanmış.
  - 78 satır, 4 kopya: `Workspace/GM HR & HC/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`, `Workspace/GM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`, `Workspace/GM LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`, `Workspace/GM MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`
  - 72 satır, 4 kopya: `Workspace/DENETÄ°M HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`, `Workspace/DENETÄ°M HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`, `Workspace/SM HR & HC/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`, `Workspace/SM MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`
  - 69 satır, 3 kopya: `Workspace/DB HR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`, `Workspace/DB LR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`, `Workspace/Model/DB MR/KÄ±yafet DolabÄ±/Folder/KapÄ±/KapÄ± Scripti`

## 8) Statik Hata / Tutarlılık Uyarıları

- Sunucu Script'i içinde `FireServer` veya LocalScript içinde `FireClient` gibi yanlış bağlam çağrıları:
  - Bulunamadı.
- Sunucu dinleyicisi olmayan istemci çağrıları ve `InvokeClient` kullanımı için 3. bölümdeki tabloya bakın.
- Remote isimleri aynı olan birden çok nesne varsa scriptler karışabilir: yok


<!-- ==================== 15_performans.md ==================== -->

# 15 — PERFORMANS ANALİZİ (statik ağırlık)

Bu bölüm dosyadaki nesne/script ağırlığına bakar; gerçek FPS ve sunucu yükü Studio MicroProfiler ile ölçülmelidir.

## En Ağır Workspace Grupları

| Sistem | Tür | Nesne | Part | MeshPart | Bağlantı | Ses | Particle | Koltuk | Script | Satır |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Workspace/GM HR & HC` | kiyafet | 78 | 40 | 7 | 6 | 0 | 0 | 0 | 1 | 78 |
| `Workspace/GM MR` | kiyafet | 78 | 40 | 7 | 6 | 0 | 0 | 0 | 1 | 78 |
| `Workspace/SM LR` | kiyafet | 61 | 23 | 2 | 0 | 0 | 0 | 0 | 1 | 75 |
| `Workspace/Model` | kiyafet | 58 | 24 | 7 | 6 | 0 | 0 | 0 | 1 | 69 |
| `Workspace/SM MR` | kiyafet | 58 | 24 | 7 | 6 | 0 | 0 | 0 | 1 | 72 |
| `Workspace/SM HR & HC` | kiyafet | 58 | 24 | 7 | 6 | 0 | 0 | 0 | 1 | 72 |
| `Workspace/DENETÄ°M HR` | kiyafet | 58 | 24 | 7 | 6 | 0 | 0 | 0 | 1 | 72 |
| `Workspace/DENETÄ°M HR` | kiyafet | 58 | 24 | 7 | 6 | 0 | 0 | 0 | 1 | 72 |
| `Workspace/DB HR` | kiyafet | 57 | 24 | 7 | 6 | 0 | 0 | 0 | 1 | 69 |
| `Workspace/DB LR` | kiyafet | 57 | 24 | 7 | 6 | 0 | 0 | 0 | 1 | 69 |
| `Workspace/GM LR` | kiyafet | 56 | 31 | 0 | 0 | 0 | 0 | 0 | 1 | 78 |
| `Workspace/GM LR` | kiyafet | 56 | 31 | 0 | 0 | 0 | 0 | 0 | 1 | 78 |

## Tekrarlanan Gruplar (aynı isimli modeller)

| Model adı | Adet | Toplam nesne | Toplam part |
|---|---:|---:|---:|
| GM LR | 2 | 112 | 62 |
| DENETÄ°M HR | 2 | 116 | 48 |

## Sürekli Çalışan Scriptler (döngü / frame olayı)

| Script | Sınıf | Satır | Sonsuz `while true` | Toplam döngü | Frame olayları | Servisler |
|---|---|---:|---:|---:|---|---|

Toplam sonsuz `while true` döngüsü: **0**, frame olayı kullanan script: **0**.

## Yüksek Riskli Desenler (script içi)

| Desen | Script sayısı | Örnek scriptler (ilk 5) |
|---|---:|---|
| BulkMoveTo (toplu parça taşıma) | 0 | - |
| TweenService (çok sayıda tween) | 12 | `KapÄ± Scripti`<br>`KapÄ± Scripti`<br>`KapÄ± Scripti`<br>`KapÄ± Scripti`<br>`KapÄ± Scripti` |
| RenderStepped (istemci her frame) | 0 | - |
| RunService (frame döngüsü) | 0 | - |
| Raycast (fizik sorgusu) | 0 | - |
| SetNetworkOwner | 0 | - |
| ParticleEmitter oluşturma/çoğaltma | 0 | - |
| Clone() (runtime kopyalama) | 0 | - |

## Öneri Niteliğinde Notlar (veriye dayalı)

- En çok MeshPart içeren gruplar: DB HR (7), Model (7), DB LR (7). Bu gruplarda `StreamingEnabled`, `RenderFidelity` ve uzak mesafe görünürlüğü kontrol edilmeli.
- En çok bağlantı içeren gruplar: DB HR (6), Model (6), DB LR (6). Çok sayıda Motor6D/eklem fizik maliyetini artırır.
- Kopya modeller (GM LR ×2, DENETÄ°M HR ×2) aynı geometriyi tekrar yükler; tek modele indirip örneklemek dosya boyutunu ve bellek kullanımını düşürür.
- Gerçek ölçüm: Studio → Test → Play (Server & Client) → View → Performance → MicroProfiler; ayrıca Output'ta kırmızı hatalar ve script zaman aşımı uyarıları izlenmeli.


<!-- ==================== 16_test_plani.md ==================== -->

# 16 — GERÇEK ÇALIŞMA TEST PLANI (Studio'da manuel)

> Bu program oyunu çalıştırmaz. Aşağıdaki adımlar Studio'da **Test → Play (Server & Client)** veya **Team Test** ile yapılmalıdır. Her sistem değişikliğinden sonra ilgili bölümü tekrarlayın.

## Genel Testler

- [ ] Oyuna giriş: sunucu ve istemci Output pencerelerinde kırmızı hata yok mu?
- [ ] İki oyuncu ile test: her oyuncunun HUD/etiket/araç yetkisi kendine ait mi?
- [ ] Respawn: ölüp yeniden doğunca GUI/scriptler düzgün yeniden kuruluyor mu (ResetOnSpawn/CharacterAdded)?
- [ ] Oyuncu çıkışı: PlayerRemoving sonrası bağlantılar ve nesneler temizleniyor mu?
- [ ] Uzaktan istismar: başka oyuncunun aracına/koltuğuna erişim ve sahte remote çağrıları reddediliyor mu?
- [ ] Mobil + PC: dokunmatik butonlar ve klavye/fare kontrolleri ayrı ayrı çalışıyor mu?
- [ ] Performans: 4+ oyuncu ile FPS ve sunucu CPU (MicroProfiler) kabul edilebilir mi?

## Remote Testleri (istemci → sunucu çağrıları)

Kaynakta istemciden çağrılan her remote için: geçerli çağrı, yanlış argüman, yetkisiz oyuncu ve hızlı ardışık çağrı (spam) denenmeli.

| Remote | Sistem | İstemci çağrıları (işlem/parametre) | Sunucu dinleyicisi | Test notu |
|---|---|---|---|---|
| - | - | - | - | Kaynağı okunabilen istemci→sunucu remote çağrısı yok (stub scriptler olabilir) |

- [ ] Her remote için: geçerli çağrı çalışıyor.
- [ ] Her remote için: yanlış türde/sayıda argüman gönderince sunucu hata vermeden reddediyor.
- [ ] Her remote için: koltuğunda olmayan / yetkisiz oyuncu çağırınca işlem reddediliyor.
- [ ] Her remote için: aynı çağrı saniyede onlarca kez gönderilince sunucu kilitlenmiyor/limit uyguluyor.

## Sistem Bazlı Testler

### Kıyafet dolabı

- **GM HR & HC** (`Workspace/GM HR & HC`)
  - [ ] Prompt ile kıyafet uygulanıyor (Shirt/Pants/kask); debounce ve takım kontrolü çalışıyor.
- **GM MR** (`Workspace/GM MR`)
  - [ ] Prompt ile kıyafet uygulanıyor (Shirt/Pants/kask); debounce ve takım kontrolü çalışıyor.
- **SM LR** (`Workspace/SM LR`)
  - [ ] Prompt ile kıyafet uygulanıyor (Shirt/Pants/kask); debounce ve takım kontrolü çalışıyor.
- **Model** (`Workspace/Model`)
  - [ ] Prompt ile kıyafet uygulanıyor (Shirt/Pants/kask); debounce ve takım kontrolü çalışıyor.
- **SM MR** (`Workspace/SM MR`)
  - [ ] Prompt ile kıyafet uygulanıyor (Shirt/Pants/kask); debounce ve takım kontrolü çalışıyor.
- **SM HR & HC** (`Workspace/SM HR & HC`)
  - [ ] Prompt ile kıyafet uygulanıyor (Shirt/Pants/kask); debounce ve takım kontrolü çalışıyor.
- **DENETÄ°M HR** (`Workspace/DENETÄ°M HR`)
  - [ ] Prompt ile kıyafet uygulanıyor (Shirt/Pants/kask); debounce ve takım kontrolü çalışıyor.
- **DENETÄ°M HR** (`Workspace/DENETÄ°M HR`)
  - [ ] Prompt ile kıyafet uygulanıyor (Shirt/Pants/kask); debounce ve takım kontrolü çalışıyor.
- **DB HR** (`Workspace/DB HR`)
  - [ ] Prompt ile kıyafet uygulanıyor (Shirt/Pants/kask); debounce ve takım kontrolü çalışıyor.
- **DB LR** (`Workspace/DB LR`)
  - [ ] Prompt ile kıyafet uygulanıyor (Shirt/Pants/kask); debounce ve takım kontrolü çalışıyor.
- **GM LR** (`Workspace/GM LR`)
  - [ ] Prompt ile kıyafet uygulanıyor (Shirt/Pants/kask); debounce ve takım kontrolü çalışıyor.
- **GM LR** (`Workspace/GM LR`)
  - [ ] Prompt ile kıyafet uygulanıyor (Shirt/Pants/kask); debounce ve takım kontrolü çalışıyor.

## Hata / Kapsama Kontrol Listesi

## Test Sonuçlarını Kaydetme

Her değişiklikten sonra: hangi dosya/script değişti, hangi testler yapıldı, Output çıktısı ve performans notu kaydedilmeli. Değişiklik öncesi orijinal `.rbxlx` yedeği alınmalı.


---

# 📤 BUNU ATACAKSIN — ChatGPT / AI'ya Gönderilecek Dosyalar

- **Oyun / dosya:** `aktarilacak kiyafetler.rbxlx`
- **Analiz klasörü:** `C:\Users\kanputer\Desktop\aktarilacak kiyafetler_analiz` (her analizde dosya adına göre otomatik oluşturulur)
- **Kural:** Dosyaları **kopyala-yapıştır yapma, dosya olarak yükle** (yapıştırılan uzun metin kesilir).

## Kısaca: Ne Atacaksın? (sırayla)

1. **İlk mesaj:** `ai_ozet_kisa.md` (65.3 KB) dosyasını yükle + aşağıdaki promptu yapıştır. Kod yok; tüm mimari, remote haritası, bağımlılık, risk ve test özeti bunun içinde.
2. **Hangi sistemle çalışacaksan onun dosyasını ekle:** tank için `07_tank_sistemi.md`, araçlar için `08_arac_sistemleri.md`, jet için `09_ucus_sistemi.md`, diğerleri için `12_diger_sistemler.md`.
3. **İletişim / bağımlılık / güvenlik gerekiyorsa:** `05_remote_haritasi.md`, `13_bagimlilik_haritasi.md`, `14_guvenlik_hata.md` dosyalarını ekle.
4. **Tam kaynak kod lazımsa:** `ai_ozet.md` (145.0 KB, 16 bölüm + bütün script kaynakları) **veya** sadece kaynaklar için `02_scriptler.md` (33.5 KB) dosyasını dosya olarak yükle. 5 MB üstüyse ChatGPT tek seferde tamamını okuyamayabilir; o zaman hedef sistemin dosyasını + `02_scriptler.md` içinden ilgili scriptin kaynağını iste.
5. **Studio testine geçmeden:** `16_test_plani.md` dosyasını yükle; gerçek davranış/fizik/performans için test sonuçlarını (Output hataları, MicroProfiler) AI'ya ver.

## Yapıştırılacak Prompt (kopyala)

```text
Sen kıdemli bir Roblox (Luau) mimari analisti ve yazılım mühendisisin. Sana "aktarilacak kiyafetler" oyununun statik analiz dosyalarını veriyorum.

Kurallar:
1. Sadece sana verdiğim dosyalardaki bilgilere dayan. Dosyada olmayan bir şeyi uydurma; emin değilsen "bu dosyada yok / doğrulanamıyor" de.
2. Her önemli iddiada kaynak göster: dosya adı + bölüm + script yolu + satır numarası (varsa). Satır yoksa dosyadaki ifadeyi kısa alıntıla.
3. Statik analiz ile çalışma zamanı davranışını karıştırma. "KAYNAK YOK / stub", "sadece yorum/README", "LIGHT MODE", "dinamik değişken/ifade" ve "runtime'da Instance.new ile oluşuyor" notlarını dikkate al. "Dinleyici bulunamadı" gibi uyarıları kesin hata/açık değil, ihtimal olarak yaz.
4. Eksik kaynağı olan scriptler hakkında tahmin yürütme; hangi scriptin kaynağının eksik olduğunu açıkça söyle.
5. Gereksiz genel tavsiye verme; kısa, teknik ve net ol. Türkçe cevap ver; teknik terimin ilk geçtiği yerde İngilizcesini parantez içinde yaz.

İlk cevabında şunları yap:
A) Hangi dosyaları tam okuyabildin, hangileri eksik/kesik? (Okumadıysan açıkça söyle.)
B) Oyunun mimarisini kendi kelimelerinle özetle: sunucu/istemci katmanı, ana sistemler, sistemler arası iletişim (RemoteEvent / ModuleScript / require).
C) Sistem tablosu: sistem adı | konum (tam yol) | script sayısı (okunabilir / eksik) | giriş-çıkışları | en önemli dosyalar.
D) Kritik riskler ve kapsama boşlukları: kaynağı olmayan scriptler, çözülmeyen require'lar, runtime'da oluşturulan nesneler/remote'lar, güvenlik ve performans uyarıları.
E) "Şu an neyi kesin biliyoruz, neyi bilmiyoruz" tablosu çıkar.
F) Bu dosyalarla cevaplayabileceğin 5 örnek soru öner ve sonda hangi sistemden başlamak istediğimi sor.

Bundan sonraki sorularımda:
- Bir değişiklik istediğimde önce "Etki Analizi" ver: değişecek dosyalar (tam yol + satır), dokunulmaması gerekenler, bağlı remote'lar/modüller, riskler. Sonra adım adım plan + Studio test adımları (Server & Client) ver.
- Kod vereceksen mevcut koda uyumlu, kısa ve açıklamalı ver; dosyada olmayan bir fonksiyonu varmış gibi kullanma.
- Bir bilgi dosyada yoksa kodu tahminle tamamlama; önce bana ilgili scriptin kaynağını veya eksik dosyayı sor.

Attığım dosyalar: [DOSYA ADLARINI YAZ — örn. ai_ozet_kisa.md + 07_tank_sistemi.md]
```

## Bu Analizle İlgili Bilinen Durum (AI yanlış anlamasın)

- Toplam nesne: **734**  |  Script: **12** (kaynağı okunabilen **12**, gerçekten eksik/boş **0**, sadece yorum/README **0**)
- Remote: **0** farklı ad; require: **12** kenar, **0** çözüldü, **12** çözülemedi (1 farklı ifade: çözülemedi: 12)
- Bu rapor statiktir; oyunu çalıştırmaz. Gerçek davranış, fizik hissi, gecikme ve exploit testi Roblox Studio'da `16_test_plani.md` ile yapılmalıdır. "Yüzde 100 biliyor" iddiası doğru değildir.

## Tüm Dosyalar ve Gönderim Tablosu

| Dosya | Boyut | Ne işe yarar | AI'ya gönder? |
|---|---:|---|---|
| `ai_ozet_kisa.md` | 65.3 KB | İLK BUNU GÖNDER — kod yok; tüm mimari/remote/bağımlılık/risk özeti | ✅ İlk mesaj |
| `00_MASTER.md` | 7.2 KB | Genel bakış + bu rehber (kısa özetin içinde de var) | ✅ (istersen) |
| `ai_ozet.md` | 145.0 KB | TAM: 16 bölüm + bütün script kaynakları tek dosyada | ⭐ Tam kaynak istersen |
| `02_scriptler.md` | 33.5 KB | Sadece bütün script kaynakları + analizleri | ⭐ ai_ozet.md yerine |
| `05_remote_haritasi.md` | 641 B | RemoteEvent/Bindable iletişim haritası | ✅ |
| `13_bagimlilik_haritasi.md` | 5.1 KB | require grafiği + nesne adı etki sıcak noktaları | ✅ |
| `14_guvenlik_hata.md` | 3.8 KB | Eksik kaynaklar, eski API, güvenlik/ayar bulguları | ✅ |
| `04_server_client.md` | 4.2 KB | Sunucu/istemci mimarisi ve yetki kontrolleri | ✅ opsiyonel |
| `07_tank_sistemi.md` | 284 B | Tank sistemi dokümanı | ✅ tankla çalışacaksan |
| `08_arac_sistemleri.md` | 272 B | Araç sistemleri dokümanı | ✅ araçla çalışacaksan |
| `09_ucus_sistemi.md` | 277 B | Uçuş sistemi dokümanı | ✅ jetle çalışacaksan |
| `12_diger_sistemler.md` | 26.6 KB | Diğer sistemler, dekor, kopya scriptler | ✅ opsiyonel |
| `16_test_plani.md` | 3.7 KB | Studio'da manuel test planı | ✅ testten önce |
| `01_hiyerarsi.md` | 25.0 KB | Tam nesne ağacı | Opsiyonel (büyük) |
| `03_fonksiyon_degisken.md` | 5.3 KB | Fonksiyon/sabit/değer haritası | Opsiyonel |
| `06_fizik_baglantilari.md` | 9.6 KB | Bağlantı/koltuk/kuvvet haritası | Opsiyonel |
| `10_gui.md` | 3.8 KB | GUI/prompt haritası | Opsiyonel |
| `11_ses_anim_asset.md` | 5.8 KB | Ses/animasyon/asset haritası | Opsiyonel |
| `15_performans.md` | 2.9 KB | Statik performans ağırlık analizi | Opsiyonel |
| `00_BUNU_AT.md` | 6.5 KB | Bu rehber | Göndermene gerek yok |
| `full_data.json` | 47.6 KB | Makine okunur veri | AI'ya gerekmez |
| `tam_yollar.txt` | 37.3 KB | Düz nesne yolu listesi | AI'ya gerekmez |
