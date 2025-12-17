Norint pakeisti skambučio pranešimų laikus, būtina koreguoti konfigūracijos failą „skambuciuLaikai.txt“ ir spustelėti programoje mygtuką „Išsaugoti”. Šis failas yra atsakingas už skambučio veikimo laiko nustatymus.
## Konfigūracijos failo formatas
Kiekviena failo eilutė atitinka vieną skambučio pranešimą.
Eilutė turi būti sudaryta iš dviejų dalių, atskirtų tarpu:
- Pranešimo tipas: Skaičius nuo 1 iki 3, nurodantis pranešimo tipą:
> - 1 – Įspėjimas
> - 2 – Pradžia
> - 3 – Pabaiga
- Laikas: Laikas 24 valandų formatu (HH:MM), kada pranešimas turi būti paleistas.
### Konfigūracijos failo pavyzdys
```txt
1 08:00
2 08:30
3 15:00
```
Šie pavyzdžiai reiškia:
- Įspėjimas bus paleistas 8 valandą;
- Pradžios pranešimas bus paleistas 8 valandą 30 minučių;
- Pabaigos pranešimas bus paleistas 15 valandą.