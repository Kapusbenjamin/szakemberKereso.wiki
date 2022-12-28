## DB-terv
[SzakemberKeresoDB.sql](https://github.com/Kapusbenjamin/szakemberKereso/blob/main/SzakemberKeresoDB.sql)
## Tartalomlista
* Regisztráció
    * Név, Jelszó, E-mail cím, Telefonszám, Lakhely, Felhasználó típus, ÁSZF
    * Reg. gomb
    * Bej. gomb
* Bejelentkezés
    * E-mail cím/Telefonszám, Jelszó
    * Reg. gomb
    * Bej. gomb
* Navigációs sáv
    * Ikon
    * Keresősáv
    * Keresőfelület
    * Üzenetek felület
    * Kedvencek felület
    * Aktív munkák
    * Profil adatok
    * Értesítés
    * Kijelentkezés
* Keresőfelület
    * Keresősáv
    * Szűrés
       * Lokalizáció alapján
       * Szakterület
    * Hirdetések kilistázása
       * Hirdető neve, szakterület, vonzáskörzet, (cím), rövid leírás, értékelés
       * Kedvencekhez adás
       * Bővebben
    * Szakember
       * Új hirdetés
* Hirdetés felület
    * Információk kiírása
       * Hirdető neve (profil), szakterület, vonzáskörzet, (cím), leírás, értékelés
    * Kedvencekhez adás
    * Kapcsolatfelvétel
* Üzenetek felület
    * Másik fél neve
       * Profil oldal
    * (Üzenetek kiírása)
    * Új üzenet
* Profil felület
    * Név, Elérhetőségek
    * Adatok megváltoztatása
    * Felhasználó típus megváltoztatása
    * Befejezett munkák
    * Szakember
       * Referencia, Szakterület
       * Új hirdetés
       * Átlag értékelés
    * Ügyfél
       * Értékelések

# Funkciólista
* Regisztráció
    * Validálás
    * Aktivációs email küldés
    * Átirányítás a bejelentkezéshez
* Email aktiválása
* Bejelentkezés
    * Regisztrációk lekérdezése
    * Vizsgálat Email aktiválva lett, adatok egyezése
    * Átirányítás a főoldalra
    * Átirányítás a regisztrációhoz
* 15 perc inaktivitás után kijelentkeztetés
* Navigációs sáv
    * Hirdetések keresése 
    * Átirányítás a Keresőfelület
    * Átirányítás a Üzenetek
    * Átirányítás a Kedvencek 
    * Átirányítás a Aktív munkák
    * Átirányítás a Profil adatok
    * Értesítések
        * Mennyi értesítés
        * Kilistázás
        * Navigálás
    * Kijelentkezés
* Keresőfelület
    * Hirdetés keresés szűrés alapján
    * Lekért hirdetések kilistázása
    * Hirdetés kedvencekhez adása
    * Hirdetés törlése a kedvencekből
    * Átirányítás a Hirdetés felületre
    * Popup új hirdetés feladása
* Hirdetés felület
    * Hirdetés kedvencekhez adása
    * Hirdetés törlése a kedvencekből
    * Átirányítás a Üzenetekre
* Üzenetek felület
    * Előző üzenetek résztvevői
    * Előző üzenetek (jelenlegi résztvevővel)
    * Új üzenet
* Profil felület
    * Adatlekérés
    * Adat megváltoztatás validálása
    * Adat megváltoztatása
    * Felhasználó típus megváltoztatása
    * Befejezett munkák lekérése
    * Értékelések lekérése
    * Popup új hirdetés feladása
    * Átlag értékelés kiszámolása

# Business logic:
* Regisztráció
   * Név: max 200 karakter
   * Email: legyen email szabványú, max 200 k
   * Jelszó: min 8 karakter, kis-és nagybetű, szám, speciális karakter
   * Telefonszám: telefonszám szabványú, max 12 k (+al)
* Adatok megváltoztatása
   * Üres mező
   * Már meglévő feltételek teljesülése
* Leírások max 2000 karakter

> Naptár a szakembereknek mikor dolgoznak