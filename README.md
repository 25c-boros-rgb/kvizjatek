# Kvízjáték
 
Egyszerű, konzolos kvízjáték C# nyelven. A program feltesz 10 kérdést, a játékos a négy válaszlehetőség közül választ, a végén pedig megkapja az eredményét.
 
## Funkciók
 
- Legalább 10 kérdés
- Kérdésenként 4 válaszlehetőség (A–D vagy 1–4)
- Pontszámítás: minden helyes válasz 1 pontot ér
- Az eredmény megjelenítése a játék végén

## Telepítés és futtatás
 
```bash
git clone https://github.com/felhasznalonev/kviz-jatek.git
cd kviz-jatek
dotnet run
```
 
Visual Studióban: nyisd meg a projektet, majd nyomd meg az **F5** billentyűt.
 
## Használat
 
1. Indítsd el a programot.
2. A program kiírja a kérdést és a négy válaszlehetőséget.
3. Add meg a választott válasz számát (1–4), majd nyomj Entert.
4. A 10 kérdés után megjelenik az elért pontszám.
### Példa a működésre
 
```
1. kérdés: Mi Magyarország fővárosa?
1) Debrecen
2) Budapest
3) Szeged
4) Pécs
Válaszod: 2
Helyes!
 
...
 
Játék vége!
Elért pontszám: 8 / 10
```
 
## Pontozás
 
| Elért pont | Értékelés |
|-----------|-----------|
| 9–10 | Kiváló |
| 7–8 | Jó |
| 5–6 | Közepes |
| 0–4 | Gyakorolj még! |
 
## Projekt felépítése
 
```
kviz-jatek/
├── Program.cs
├── kviz-jatek.csproj
└── README.md
```
 
## Hogyan működik?
 
- A kérdések, a válaszlehetőségek és a helyes válaszok külön tömbökben vannak tárolva.
- Egy ciklus végigmegy a kérdéseken, beolvassa a játékos válaszát, és összehasonlítja a helyes megoldással.
- Helyes válasz esetén a pontszám növekszik.
- A ciklus végén a program kiírja az eredményt.
## Készítette
 
Név: *ide írd a neved*
Iskola / osztály: *ide írd*
 
