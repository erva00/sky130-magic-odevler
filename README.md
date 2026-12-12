# SKY130 Standart Hücre Ödevleri (Magic VLSI)

SkyWater SKY130A açık PDK'sı ile Magic, netgen ve ngspice kullanılarak (IIC-OSIC-TOOLS ortamında) yapılan CMOS VLSI tasarım ödevleri.

| Klasör | İçerik |
|---|---|
| [`odev1-2/`](odev1-2) | Inverter (`mylib__inv_1`) ve tap (`mylib__tap_1`) hücreleri: çizim, DRC, LVS, parazitik çıkarım ve ngspice testi |
| [`odev3/`](odev3) | NAND2 ve NOR2 hücreleri: layout, DRC, LVS, PEX ve fonksiyonel simülasyon |
| [`odev4/`](odev4) | 2:1 MUX ve tam toplayıcı (full adder): hiyerarşik layout, PEX ve fonksiyonel simülasyon |

Her klasörde:
- `*.mag` – Magic layout dosyaları, `*.gds` – GDS çıktısı
- `*_sch.spice`, `*_lvs.spice`, `*_pex.spice` – şematik, LVS ve parazitik netlistler
- `*_lvs.log`, `*_drc_sonuc.txt` – doğrulama sonuçları
- `*_func.spice`, `*.png`, `*_sonuc.txt` – ngspice simülasyonları ve sonuçları
- `notes.txt` – adım adım çalışma notları
