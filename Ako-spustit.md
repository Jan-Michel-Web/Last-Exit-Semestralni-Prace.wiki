# Ako spustiť

## Požiadavky
- Java 17 alebo novšia (overíš príkazom `java -version`)

## Spustenie hotovej hry
1. Stiahni súbor `last-exit-finale-1.0.0.jar` (OVERIŤ názov a verziu v `pom.xml`).
2. Otvor terminál v priečinku, kde je súbor.
3. Spusti:

    java -jar last-exit-finale-1.0.0.jar

## Spustenie z IntelliJ
1. Otvor projekt (`last-exit-finale/pom.xml`).
2. Otvor súbor `Main.java` (`src/main/java/main`).
3. Klikni na zelenú šípku vedľa `main` a vyber **Run 'Main.main()'**.

## Vytvorenie .jar súboru
1. V IntelliJ otvor panel **Maven** vpravo.
2. Rozbaľ **Lifecycle** a dvojklikni na **package**.
3. Hotový súbor je v priečinku `target`.

## Spustenie testov
Panel **Maven → Lifecycle → test**, alebo zelená šípka pri danej testovacej triede.

## Uloženie hry
Hra sa ukladá do súboru `last_exit_save.properties` v priečinku, odkiaľ ju spúšťaš.