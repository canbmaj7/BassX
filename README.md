# BassX

**Sarix Studio** · Tuşa bas, bas çalsın. Bas çizgisi yazmayı bilmene gerek yok.

> Deneme sürümü: geri bildirimlerinle gelişiyor.

## Ne yapar?

DAW'da bir enstrüman kanalına takılır ve seçtiğin tarzda bas çizgisi çalar. Sesler BassX içinde üretilir.

- **Tuşa bas:** klavyede bir tuşa ya da akora bas, bas o akoru tarzına uygun çalar (La, Do, Mi'ye basınca La minör).
- **Tuş yoksa:** anahtarı (ör. La minör) ve ruh hâlini (Neşeli, Hüzünlü, Romantik, Güçlü) seç, BassX 4 akorluk yürüyüşü kendisi çalar. Akorlara tıklayıp istediğini seçebilirsin.

| Bölüm | Ne yapar |
|---|---|
| **Tarz** | BeatX ile aynı 10 tarz: Pop, Rock, Trap, Hip-hop, Reggaeton, Afro, Çiftetelli, Roman 9/8, Halay, Arabesk |
| **Ses** | 808, Synth bas, Elektro bas, Sub bas |
| **Doluluk** | Sadeden doluya; her 4. ölçüde bir sonraki akora geçiş notaları |
| **Ton / Kayma / Oktav** | Sesin sertliği, notadan notaya kayma, bir oktav aşağı ya da yukarı |

DAW çalınca BassX onun temposuna uyar; BeatX ile aynı tarzda birlikte iyi oturur. **MIDI'yi sürükle** ile 4 ölçülük bas çizgisini DAW'ına MIDI olarak bırakabilirsin.

## İndir

**[Releases](../../releases)** sayfasındaki en yeni sürüm (şimdilik deneme sürümü).

| Sistem | Dosya |
|---|---|
| macOS (Apple Silicon + Intel) | `BassX-macos.pkg`: çift tıkla, kur |
| Windows 10/11 (64-bit) | `BassX-windows.exe`: çift tıkla, kur |
| Linux | `BassX-linux.zip`: aç, `install.sh` çalıştır |

Kurulumla iki şey gelir: DAW'da kullanılan **plugin** ve DAW'sız açılan **BassX uygulaması**.

**Bir kez kurman yeter.** Yeni sürüm çıkınca BassX'in üstünde **Güncelle** düğmesi görünür; basınca yeni sürüm iner ve kurulur.

## macOS

1. `BassX-macos.pkg` dosyasına çift tıkla.
2. "Doğrulanamayan geliştirici" uyarısı çıkarsa: **Sistem Ayarları → Gizlilik ve Güvenlik → Yine de Aç**, sonra dosyayı tekrar aç.
3. Devam → Yükle (Mac şifren istenir).
4. Plugin AU ve VST3 olarak kurulur (VST3: `/Library/Audio/Plug-Ins/VST3/Sarix Studio`). Uygulama: **Uygulamalar → Sarix Studio → BassX**.

## Windows

1. `BassX-windows.exe` dosyasına çift tıkla.
2. "Windows bilgisayarınızı korudu" uyarısı çıkarsa: **Ek bilgi → Yine de çalıştır**.
3. Kur. Plugin `C:\Program Files\Common Files\VST3\Sarix Studio` klasörüne gider. Uygulama: **Başlat menüsü → Sarix Studio → BassX**.

## Linux

Zip'i aç, klasörde `./install.sh` çalıştır. VST3 `~/.vst3/Sarix Studio`, LV2 `~/.lv2` içine kurulur (sudo gerekmez).

## DAW'da açma

Bütün Sarix uygulamaları bilgisayarında ve DAW'ın plugin listesinde **Sarix Studio** adı altında toplanır.


Plugin listesini yeniden tara. FL Studio: **Options → Manage plugins → Find plugins**. Logic: açılışta kendisi tarar. Reaper: **Preferences → Plug-ins → VST → Re-scan**. BassX, *Sarix Studio* altında **enstrüman** olarak görünür; yeni bir enstrüman kanalına ekle ve DAW'da çal'a bas.
