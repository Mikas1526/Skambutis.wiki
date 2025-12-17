Jei skambutis patyrė fizinių gedimų ir reikalingas pilnas atstatymas, atlikite tolimesnius veiksmus.
## Operacinės sistemos įdiegimas
Įdiekite [Raspberry Pi OS su grafine vartotojo sąsaja (darbalaukiu)](https://www.raspberrypi.com/software/operating-systems/). Vadovaukitės oficialiomis „Raspberry Pi“ OS diegimo [instrukcijomis](https://www.raspberrypi.com/documentation/).
## Skambučio programos įdiegimas
Nukopijuokite „Skambučio“ programą iš [GitHub saugyklos](https://github.com/Mikas1526/Skambutis), paleiskite diegimo scenarijų naudodami šias komandas terminale:
```sh
git clone https://github.com/Mikas1526/Skambutis
cd Skambutis
chmod +x _setup.sh
./_setup.sh
```
Šios komandos sukurs aplanką pavadinimu „Skambutis“ jūsų pasirinktoje vietoje, į jį įeis bei paleis parengimą, kurio pagalba skambutis galės pasileisti tiek rankiniu, tiek automatiniu būdu.
## Programos paleidimas rankiniu būdu
Norint paleisti „Skambučio“ programą rankiniu būdu, atlikite šiuos veiksmus:
1. Dukart spustelėkite failą „skambutis.sh“.
2. Spustelėkite mygtuką „Run file as a program“.