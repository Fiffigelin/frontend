# Övning 4 – SmartPark Admin Dashboard

Ett adminverktyg för ett parkeringsgarage, byggt i två versioner med samma innehåll: en med Bootstrap 5.3.9 och en med Tailwind CSS 4.

Temat är inspirerat av trafiken: asfaltgrått som grund och trafikljusens färger för att visa status.

## Versioner

- [Bootstrap](bootstrap/README-BS.md)
- [Tailwind](tailwind/README-TW.md)

## Innehåll

- Huvudmeny med Översikt, Kameravyer och Prisinställningar
- Nyckeltal för intäkter, beläggning och felanmälda rutor
- Tabell med senaste aktivitet
- Aktuella felanmälningar med en bekräftelsedialog

## Färger

| Användning | Färg |
| --- | --- |
| Accent, aktiv menylänk | `rgb(255, 196, 0)` |
| Sidhuvud och sidfot | `rgb(31, 35, 40)` |
| Meny | `rgb(52, 55, 58)` |
| Mörk text på accent | `rgb(24, 28, 32)` |

Grönt, gult och rött används för statusmarkeringar.

## Begränsningar

All data är exempeldata. Knapparna i menyn leder inte vidare, och "Bekräfta" uppdaterar inte felanmälans status.