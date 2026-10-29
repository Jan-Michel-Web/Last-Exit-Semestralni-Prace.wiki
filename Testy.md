# Testy

Projekt používa **JUnit 5**. Testy sú v priečinku `src/test/java/logika`.

## Ako spustiť testy
- **V IntelliJ:** zelená šípka vedľa názvu testovej triedy, alebo pravý klik na priečinok `src/test/java` → **Run 'All Tests'**.
- **Cez Maven:** panel **Maven → Lifecycle → test**.
- Všetky testy majú byť zelené. Ak nejaký padne, v okne Run je vidieť, ktorý a prečo.

## Čo testy pokrývajú

| Testová trieda | Testuje | Čo overuje |
|---|---|---|
| `PomocnikTest` | `Pomocnik` | rozdelenie príkazu, odstránenie diakritiky, hľadanie podľa časti názvu aj s preklepom |
| `MiestnostTest` | `Miestnost` | pridanie a odobratie predmetov, hľadanie predmetu, ochrana zoznamu pred zmenou zvonku |
| `VedecTest` | `Vedec` | dlhý prvý rozhovor, stručné ďalšie, kód zámku sa berie z parametra |
| `UloziskoHryTest` | `UloziskoHry` | načítanie uloženej hry, odmietnutie neplatných údajov |
| `CasovacTest` | `Casovac` | (OVERIŤ: odpočítavanie času) |
| `HracTest` | `Hrac` | (OVERIŤ: pohyb a predmety hráča) |
| `HraMechanikyTest` | herné mechaniky | (OVERIŤ: napr. odomykanie zámkov, oprava chladenia) |

## Ako testy fungujú
Každý test pripraví stav (napr. nového vedca), vykoná akciu (napr. rozhovor) a skontroluje výsledok pomocou `assertTrue`, `assertFalse` alebo `assertEquals`. Testy sú na sebe nezávislé, pred každým sa pripraví nový stav. Test ukladania používa dočasný súbor, takže neprepíše skutočnú uloženú hru.

## Pravidlá pre tím
1. Pred pushom spusti všetky testy.
2. Nový kód doplň novým testom.
3. Testy sa spúšťajú aj automaticky na