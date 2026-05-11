 Projektas Nr. 31 – Talpumo matavimas

Šiame projekte realizuotas dviejų kanalų talpos matuoklis naudojant STM32L073 mikrovaldiklį. Sistema matuoja dviejų kondensatorių talpą, apskaičiuoja kanalų vidurkį ir skirtumą, rezultatus atvaizduoja 7 segmentų indikatoriuje ir perduoda į kompiuterį per UART sąsają.

 Projekto funkcijos:
- Matuojama pirmojo kanalo talpa C1.
- Matuojama antrojo kanalo talpa C2.
- Apskaičiuojamas abiejų kanalų talpos vidurkis AVG.
- Apskaičiuojamas kanalų talpų skirtumas DIFF.
- Rezultatai atvaizduojami 7 segmentų indikatoriuje.
- Režimai perjungiami mygtuku.
- Duomenys perduodami į kompiuterį per UART kas 1 sekundę.
- Jei kondensatorius neaptinkamas, indikatoriuje rodoma „----“, o kompiuteryje išvedama „NERA C“.

 Naudojama įranga:
- STM32L073RZTx mikrovaldiklis
- STM32 Nucleo ir shieldas KAMAMI
- 7 segmentų indikatorius
- Du matavimo kanalai kondensatoriams
- 100 kΩ matavimo rezistoriai
- Bandomieji kondensatoriai
- ST-Link Virtual COM Port duomenų perdavimui į kompiuterį

 Matavimo principas:
Talpa matuojama netiesioginiu būdu pagal RC grandinės įkrovimo laiką. Mikrovaldiklis įkrauna kondensatorių per žinomos varžos rezistorių (100kOhm) ir matuoja laiką, per kurį ADC įėjimo įtampa pasiekia nustatytą slenkstinę reikšmę. Pagal šį laiką apskaičiuojama kondensatoriaus talpa.

Naudojama formulė:
C = t / (R · k)

 C – kondensatoriaus talpa;
 t – laikas, per kurį ADC reikšmė pasiekia slenkstį;
 R – matavimo rezistoriaus varža;
k = -ln(1 - ADC_THRESHOLD / ADC_MAX_VALUE) skaiciavimas.

Duomenų perdavimas:

Duomenys į kompiuterį perduodami per UART sąsają. Tera Term lange kas 1 sekundę pateikiama tokia informacija:

MODE=C1 | C1=4.72 uF | C2=4.68 uF | AVG=4.70 uF | DIFF=0.04 uF | T1=130 ms | T2=128 ms
