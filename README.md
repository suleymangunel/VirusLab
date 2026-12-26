Türkçe | [English](README.en.md)

<div class="sag">
    <th><img alt="GitHub License" src="https://img.shields.io/github/license/suleymangunel/VirusLab?style=plastic&label=License"></th>
    <th><img alt="Static Badge" src="https://img.shields.io/badge/Language-QuickBASIC-red?style=plastic"></th>
    <th><img alt="Static Badge" src="https://img.shields.io/badge/Platform-x86-blue?style=plastic"></th>
    <th><img alt="Static Badge" src="https://img.shields.io/badge/OS-MS─DOS-black?style=plastic"></th>
</div>

# Virus Laboratory (VL)

VL'yi 1999'da, MS-DOS için QuickBASIC ile yazdım. Menüden seçilen davranışlara göre bir bilgisayar virüsünün
assembly iskeletini (`.ASM`) üreten bir programdır. Üretilen dosya, Turbo Assembler ve Turbo Link ile `.COM` virüsüne
derleniyordu.

Bu depoyu güzelleştirmeye çalışmadım. Ne olduğunu olduğu gibi anlatıyorum, çünkü o dönemin bir parçası ve kendi geçmiş
işim.

## ⚠️ Önce bunu okuyun

- **Bu, gerçekten yıkıcı kod üreten bir araçtır.** Ürettiği `.ASM`, derlendiğinde dosya silen, boot ve partition
  tablosunu bozan, CMOS'u sıfırlayan, sistemi kilitleyen bir `.COM` programına dönüşür. "Zararsız iskelet" değildir.
- **Burada tarihsel bir kayıt olarak duruyor.** Üretilen çıktıyı derlemeyin, çalıştırmayın. Merak eden yalnızca kaynağı
  ve arayüzü incelesin.
- **Bugünün bilgisayarlarında çalışmaz.** VL ve ürettiği kod, doğrudan BIOS kesmelerine ve donanıma dayanıyor. NT tabanlı
  Windows (2000, XP ve sonrası) bu erişimlere izin vermez.

## Ne yapıyordu?

Ana ekran bir tablodur. Her satır bir **aktivite**, yanında onu ne zaman çalıştıracağını belirleyen **tetikleyiciler**
(tarih, saat, sayaç) vardır. Aktiviteler arasında dosya silme ve bozma, boot ve partition silme, CMOS sıfırlama, klavye
ve sistem kilitleme, cold reset, ekrana ve yazıcıya mesaj yazma gibi işlemler var. Seçimlerinize göre program, bu
davranışların assembly karşılığını bir `.ASM` dosyasına yazıyordu.

## Nasıl yazdım?

QuickBASIC 4.5 ile yazdım. Donanıma ve BIOS'a `INTERRUPTX` ile ulaşıyorum; o dönemin DOS ekranında Türkçe harfler hazır
gelmediği için kendi fontunu `INT 10h` ile yüklüyor. Tam ekran, Türkçe bir metin arayüzü var. Hepsi tek dosyada:
[`VL.BAS`](VL.BAS).

## Ekranlar

VL, Windows üzerinde DOSBox-X ve QuickBASIC 4.5 ile çalışırken alındı. Yalnızca programın arayüzü gösteriliyor;
ürettiği virüs derlenmedi.

| Açılış | Şartname | Üretim menüsü | Yardım |
|:---:|:---:|:---:|:---:|
| <img src="docs/screens/splash.png" alt="Açılış ekranı" width="320"> | <img src="docs/screens/disclaimer.png" alt="Sorumluluk reddi ekranı" width="320"> | <img src="docs/screens/menu.png" alt="Üretim menüsü" width="320"> | <img src="docs/screens/help.png" alt="Yardım ekranı" width="320"> |

## Lisans

GPL v3. Ayrıntısı [`LICENSE`](LICENSE) dosyasında.

Ben Süleyman Günel. Sonraki yıllarda yazdıklarımı merak ederseniz [LOCKUP](https://github.com/suleymangunel/LOCKUP),
[SIMan](https://github.com/suleymangunel/SIMan) ve
[OnlineBillingMobileClient](https://github.com/suleymangunel/OnlineBillingMobileClient) projelerime göz atabilirsiniz.
