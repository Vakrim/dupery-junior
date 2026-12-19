# Dupery Junior 🔍

Przyjazny dzieciom klon gry [Dupery: A Game of Solo Deduction](https://store.steampowered.com/app/3845070/Dupery_A_Game_of_Solo_Deduction/).

Gra logiczna dla młodych detektywów. Z planszy zniknęło ciastko 🍪. Zwierzęta coś wiedzą, ale złodziej może kłamać. Przeczytaj, co mówią, i znajdź winnego.

**[▶ Zagraj w przeglądarce](https://vakrim.github.io/dupery-junior/)**

Bez instalacji i bez logowania. Cała gra po polsku.

## Jak się gra

1. Utwórz profil: pseudonim i awatar. Nie wpisuj imienia i nazwiska.
2. Wybierz trudność i kliknij „Zacznij sprawę”.
3. Kliknij zwierzę, żeby przeczytać, co mówi. Zdanie opisuje inne zwierzę na planszy, na przykład „Złodziej jest psem” albo „Złodziej ma czapkę”.
4. Kliknij to samo zwierzę jeszcze raz, żeby je zaznaczyć. Możesz oznaczyć je jako ✅ niewinne albo ❓ podejrzane.
5. Gdy wiesz, kto ukradł, kliknij „aresztuj”. Gra pyta jeszcze „na pewno?”.

Każda sprawa ma dokładnie jedno rozwiązanie. Pomyłka kosztuje jedno życie. Gdy życia się skończą, gra pokazuje złodziei na czerwono.

### Co mówią zwierzęta

Zdanie opisuje cechę złodzieja:

- gatunek: pies, żaba, miś, królik, sowa, świnia, słoń, pingwin,
- kolor tła: czerwony, niebieski, zielony, żółty,
- dodatek: czapka, okulary, szalik,
- miejsce: obok mnie, nad mną, pod mną, na górze, na dole, po lewej, po prawej.

Zdanie może być też przeczące: „Złodziej nie ma szalika”. Kolory mają tylko formę twierdzącą.

Zwierzęta niewinne zawsze mówią prawdę. Gdy włączysz opcję „Złodzieje kłamią”, każdy złodziej mówi nieprawdę. Przy kilku złodziejach zdanie twierdzące znaczy „dokładnie jeden złodziej pasuje”, a przeczące „żaden złodziej nie pasuje”.

## Ustawienia trudności

| Ustawienie | Wartości |
|---|---|
| Plansza | 3×3, 4×3, 4×4 |
| Złodzieje | 1 do 3 (na planszy 3×3 najwyżej 2) |
| Złodzieje kłamią | nie, tak |
| Strzałki i kolory | włączone, wyłączone |
| Sylaby | włączone, wyłączone |
| Życia | 5, 3, 1 |

„Strzałki i kolory” podpowiadają kierunek i kolorują nazwę koloru w zdaniu. „Sylaby” dzielą słowa na kolorowe sylaby, żeby łatwiej je czytać. Pole „WIELKIE LITERY” zmienia pisownię zdań w trakcie gry.

## Stemple i album

Po wygranej gracz dostaje stemple za wybrane ustawienia. Im trudniejsza sprawa, tym więcej stempli. Album pokazuje, ile razy zdobyto każdy z 15 stempli. Najtrudniejszy to 🏆 Mistrz detektywów: plansza 4×4, trzech kłamiących złodziei, bez pomocy i jedno życie.

## Profile i dane

Profile (pseudonim, awatar, stemple, ustawienia) zapisują się w `localStorage` przeglądarki pod kluczem `dupery-junior:v1`. Gra nie wysyła żadnych danych na serwer. Przycisk „Zapisz profile do pliku” tworzy kopię zapasową, a „Wczytaj z pliku” ją przywraca. Dzięki temu profile przeniesiesz na inne urządzenie.

## Uruchomienie lokalnie

Potrzebujesz Node.js 22 i pnpm 10.

```sh
pnpm install
pnpm dev        # serwer deweloperski Vite
pnpm test       # testy Vitest
pnpm typecheck  # sprawdzenie typów
pnpm build      # typy i build do dist/
```

## Jak to działa

Gra to TypeScript i Vite, bez frameworka. Interfejs powstaje z szablonów HTML w `src/ui/`.

| Folder | Zawartość |
|---|---|
| `src/game/` | Logika bez interfejsu: plansza, generator spraw, zdania, stemple, przebieg gry. |
| `src/state/` | Profile, zapis w `localStorage`, kopia zapasowa. |
| `src/ui/` | Widoki: profile, ustawienia, plansza, album. |
| `public/assets/` | Zwierzęta (PNG) i dodatki (SVG). |

Generator (`src/game/generate.ts`) losuje planszę i złodziei. Potem każde zwierzę dostaje zdanie, które jest prawdziwe (albo fałszywe, gdy złodzieje kłamią). Z kilku losowych zdań generator wybiera to, które odrzuca najwięcej podejrzanych układów. Sprawa jest gotowa, gdy zostaje dokładnie jeden układ złodziei. Jeśli nie uda się po 300 próbach, gra pokazuje komunikat i prosi o ponowną próbę.

Dane do zdań (gatunki, kolory, odmiana słów, podział na sylaby) są w `src/game/data.ts`. Nowy stempel dodasz w `src/game/stamps.ts`.

## Wdrożenie

Workflow [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) uruchamia testy i build, a potem publikuje stronę na GitHub Pages przy każdym pushu do `main`.

## Licencja grafik

Zwierzęta pochodzą z pakietu Animal Pack Redux autorstwa Kenneya (kenney.nl), na licencji CC0. Szczegóły: [`public/assets/animals/License.txt`](public/assets/animals/License.txt).
