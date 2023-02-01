❗ ✅ ❌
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
       * Hirdető neve, szakterület, vonzáskörzet, rövid leírás, értékelés
       * Kedvencekhez adás
       * Bővebben
    * Szakember
       * Új hirdetés
* Hirdetés felület
    * Információk kiírása
       * Hirdető neve (profil), szakterület, vonzáskörzet, leírás, értékelés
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

# DB funkciók:
* users (Logikai)
    * ✅ createUserWorker - regisztrációnál az adakokkal létrehoz Szakember szintű felhasználót
    * ✅ createUser - regisztrációnál az adakokkal létrehoz megrendelői szintű felhasználót
    * ✅ validateEmailByToken - a felhasználó címére kiküldött validációs linket érvényesíti az adatbázisban a generált token alapján, majd ha érvényes NULL-ra állítja a tokent és a lejárati időt is (status módosítás)
    * ✅ changePassword - user jelszavának módosítása (ID-alapján)
    * ✅ updateUser - a user alap adatainak módosítása (ID-alapján, e-mail, telefonszám, firstname, lastname)
    * ✅ getUserById - userhez tartozó adatok lekérése ID alapján
    * ✅ getAllUsers - Összes User lekérése (Admin) 
    * ❗ ✅ (?) loginUser - User loginnál használt adatai alapján a szükséges információk visszaadása, módosítja az utolsó bejelentkezést és státuszát
    * ✅ logoutUser - user státuszának módosítása
    * ✅ changeAccess - alap User szakemberré változtatása, szakember adatok módosítása
    * ✅ deleteUser - user LOGIKAI törlése
* users_jobs ✅
    * ✅ addNewJobToUser - Új User - Jobs_tag kapcsolat a users_jobs táblába (szakember)
    * ✅ deleteUserJob - User egy szakmájának eltávolítása (szakember)
    * ✅ getAllJobsByUser - egy user összes szakmájának lekérése (szakember)
    * (Update nem szükséges update = meglévő törlése új hozzáadása)
* ads (Logikai,elfogadás)
    * ✅ createAd - Új hirdetés létrehozása (szakember által, beszúrás ❗ ads_counties táblába)
    * ✅ deleteAd - Hirdetés LOGIKAI törlése
    * ✅ updateAd - Hirdetés módosítása
    * ✅ getAllAcceptedAds - Minden elfogadott hirdetés lekérése (elfogadott, nem törölt)
    * ✅ getAllAds - Összes hirdetés lekérése (Admin)
    * ✅ getAdsById - Egy Hirdetés lekérése ID alapján
    * ✅ getJobFilteredAds - Hirdetések lekérése job feltételeknek megfelelően
    * ✅ getCountyFilteredAds - Hirdetések lekérése megye feltételeknek megfelelően
    * ✅ getFilteredAds - Hirdetések lekérése együttes szűrési feltétellel
    * ✅ getAllNonAcceptedAds - Elfogadásra váró hirdetések lekérése (Admin)
    * ✅ acceptAds - Hirdetés "érvényesítése" (Admin)
    * ✅ getAllAdsByUserId - Hirdetések lekérése UserId alapján (nem törölt, nem elfogadott is)
* ads_counties ✅
    * ✅ addNewCountyToAd - Megye kapcsolat létrehozása az ads_counties táblában (Megye hozzáadaása a hirdetéshez)
    * ✅ deleteCountyFromAd - Megye kapcsolat az ads_counties táblából (Megye törlése a hirdetésből)
    * ✅ getAllCountiesByAd - Egy hirdetéshez tartozó megyék lekérése
    * (update nem szükséges)
* ✅ jobs (Logikai)
    * ✅ createJob - Munka létrehozása (Megrendelő hozza létre)
    * ✅ deleteJob - Munka LOGIKAI törlése (mindkét fél által elfogadott munkát nem lehet felhasználó által törölni)
    * ✅ updateJobByWorker - Munka módosítása szakember részről (végösszeg, megrendelő engedélyét módosítja)
    * ✅ updateJobByCustomer - Munka módosítása megrendelői részről (munka leírás, szakember engedélyét módosítja)
    * ✅ getAllJobsByCustomer - Minden adott megrendelőhöz köthető munka lekérése
    * ✅ getAllJobsByWorker - Minden adott szakemberhez tartozó munka lekérése
    * ✅ getAllJobs - Minden munka lekérése (Admin)
    * ✅ changeJobStatus - Munka státuszának módosítása
    * ✅ acceptByWorker - Szakember elfogadta
    * ✅ acceptByCustomer - Megrendelő elfogadta
* ✅ companies
    * ✅ createCompany - cég létrehozása
    * ✅ getAllCompanies - Összes cég lekérése
    * ✅ getCompanyById - Egy cég lekérése
    * ✅ updateCompanyById - cég adatainak módosítása
    * ✅ deleteCompanyById - cég törlése
* counties
    * ✅ getAllCounties - Összes lekérése
* cities
    * (külső forrás https://www.turabazis.hu/telepules_lista )
* Streets
    * https://data2.openstreetmap.hu/utcanev.php?utcanevek=Moh%C3%A1cs
* adresses
    * ✅ createAddress - Új cím hozzáadása
    * ✅ getAddressById - Cím lekérése id alapján
    * ✅ updateAddressById - Cím módosítása id alapján
    * ✅ deleteAddressById - Cím törlése
* ✅ jobtags
    * ✅ getAllJobTags - összes Jobtag lekérése
    * ✅ getJobTagById - Jobtagek lekérése
* ✅ messages (chats)
    * ✅ createMessage - Üzenet létrehozása
    * ✅ checkMessage - Üzenet lecsekkolása
    * ✅ getAllMessagesBetweenUsers - User1 és user2 között lezajló üzenetek lekérése
    * ✅ getAllMessages - Minden Üzenet lekérése (Admin)
* ✅ chats
    * ✅ createChat - Chat létrehozása 2 user között, csak ha még nincs
    * ✅ getAllChatsByUserId - Chatek lekérése ami 1 userhez köthető
* ✅ ratings (logikai,elfogadás)
    * ✅ createRating - Értékelés létrehozása
    * ✅ getAllRatings - Összes Értékelés lekérése (Admin)
    * ✅ getRatingById - Egy Értékelés lekérése
    * ✅ getAllRatingsByRatinger - Értékelések lekérése User (értékelő) alapján 
      (❗ Ha, a user aki értékelt láthatja az elfogadásra váró értékeléseket, akkor itt módosítani kell az eljárást)
    * ✅ getAllRatingsByRatinged - Értékelések lekérése User (értékelt) alapján 
    * ✅ updateRatingById - Értékelés adatainak módosítása
    * ✅ getAllNotAcceptedRatings - Minden nem elfogadott értékelés lekérése (Admin)
    * ✅ acceptRating - Értékelés "érvényesítése" (Admin)
    * ✅ deleteRatingById - Értékelés LOGIKAI törlése
* ✅ favorites
    * ✅ addFavorite - Kedvenc "létrehozása"
    * ✅ getAllfavoritesByUserId - Összes Kedvenc lekérése UserId alaján
    * ✅ getFavoriteById - Egy Kedvenc lekérése
    * ✅ deleteFavorite - Kedvenc eltávolítása
* ✅ Images (elfogadás)
    * ✅ addNewImage - Kép hozzáadása
    * ✅ deleteImage - Kép Törlése
    * ✅ getAllAcceptedImagesByUserId - Minden elfogadott kép lekérése
    * ✅ getImagesByUserId - Képek lekérése UserId alapján (szakember saját képei)
    * ✅ getAllImages - Összes Kép lekérése (Admin)
    * ✅ acceptImage - kép érvényesítése (Admin)
    * ✅ getAllNotAcceptedImages - Összes elfogadásra váró kép lekérése (Admin)
* ✅ Mindenhez:
    * ✅ integerToNull - a backendről kapott -1-et NULL-ra alakítja
    * ✅ stringToNull - a backendről kapott üres ""-et NULL-ra alakítja

* End-pointok:
    * addresses:
        * ✅ getAddressById
        * ✅ createAddress
        * ✅ deleteAddressById
        * ✅ updateAddressById 
    * users (Logikai)
        * ❗✅ createUserWorker (hiányzik a tokenes rész)
        * ❗✅ createUser (hiányzik a tokenes rész)
        * ✅ validateEmailByToken
        * ✅ changePassword
        * ✅ updateUser
        * ✅ getUserById
        * ✅ getAllUsers
        * ✅ loginUser
        * ✅ logoutUser
        * ✅ changeAccess
        * ✅ deleteUser
    * users_jobs
        * ✅ addNewJobToUser
        * ✅ deleteUserJob
        * ✅ getAllJobsByUser
    * ads (Logikai,elfogadás)
        * ✅ createAd - (szakember által, beszúrás ❗ ads_counties táblába)
        * ✅ deleteAd
        * ✅ updateAd
        * ✅ getAllAcceptedAds
        * ✅ getAllAds
        * ✅ getAdsById
        * ✅ filteringAds - 4 eljárás beleépítve (getAllAcceptedAds, getJobFilteredAds, getCountyFilteredAds, getFilteredAds)
        * ✅ getAllNonAcceptedAds
        * ✅ acceptAds
        * ✅ getAllAdsByUserId
    * ads_counties 
        * ✅ addNewCountyToAd
        * ✅ deleteCountyFromAd
        * ✅ getAllCountiesByAd
    * jobs (Logikai)
        * createJob - Munka létrehozása (Megrendelő hozza létre)
        * deleteJob - Munka LOGIKAI törlése (mindkét fél által elfogadott munkát nem lehet felhasználó által törölni)
        * updateJobByWorker - Munka módosítása szakember részről (végösszeg, megrendelő engedélyét módosítja)
        * updateJobByCustomer - Munka módosítása megrendelői részről (munka leírás, szakember engedélyét módosítja)
        * getAllJobsByCustomer - Minden adott megrendelőhöz köthető munka lekérése
        * getAllJobsByWorker - Minden adott szakemberhez tartozó munka lekérése
        * getAllJobs - Minden munka lekérése (Admin)
        * changeJobStatus - Munka státuszának módosítása
        * acceptByWorker - Szakember elfogadta
        * acceptByCustomer - Megrendelő elfogadta
    * companies
        * createCompany - cég létrehozása
        * getAllCompanies - Összes cég lekérése
        * getCompanyById - Egy cég lekérése
        * updateCompanyById - cég adatainak módosítása
        * deleteCompanyById - cég törlése
    * counties
        * getAllCounties - Összes lekérése
    * cities
        * (külső forrás https://www.turabazis.hu/telepules_lista )
    * Streets
        * https://data2.openstreetmap.hu/utcanev.php?utcanevek=Moh%C3%A1cs
    * jobtags
        * getAllJobTags - összes Jobtag lekérése
        * getJobTagById - Jobtagek lekérése
    * messages (chats)
        * createMessage - Üzenet létrehozása
        * checkMessage - Üzenet lecsekkolása
        * getAllMessagesBetweenUsers - User1 és user2 között lezajló üzenetek lekérése
        * getAllMessages - Minden Üzenet lekérése (Admin)
    * chats
        * createChat - Chat létrehozása 2 user között, csak ha még nincs
        * getAllChatsByUserId - Chatek lekérése ami 1 userhez köthető
    * ratings (logikai,elfogadás)
        * createRating - Értékelés létrehozása
        * getAllRatings - Összes Értékelés lekérése (Admin)
        * getRatingById - Egy Értékelés lekérése
        * getAllRatingsByRatinger - Értékelések lekérése User (értékelő) alapján 
          (❗ Ha, a user aki értékelt láthatja az elfogadásra váró értékeléseket, akkor itt módosítani kell az eljárást)
        * getAllRatingsByRatinged - Értékelések lekérése User (értékelt) alapján 
        * updateRatingById - Értékelés adatainak módosítása
        * getAllNotAcceptedRatings - Minden nem elfogadott értékelés lekérése (Admin)
        * acceptRating - Értékelés "érvényesítése" (Admin)
        * deleteRatingById - Értékelés LOGIKAI törlése
    * favorites
        * addFavorite - Kedvenc "létrehozása"
        * getAllfavoritesByUserId - Összes Kedvenc lekérése UserId alaján
        * getFavoriteById - Egy Kedvenc lekérése
        * deleteFavorite - Kedvenc eltávolítása
    * Images (elfogadás)
        * addNewImage - Kép hozzáadása
        * deleteImage - Kép Törlése
        * getAllAcceptedImagesByUserId - Minden elfogadott kép lekérése
        * getImagesByUserId - Képek lekérése UserId alapján (szakember saját képei)
        * getAllImages - Összes Kép lekérése (Admin)
        * acceptImage - kép érvényesítése (Admin)
        * getAllNotAcceptedImages - Összes elfogadásra váró kép lekérése (Admin)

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
* Egy hirdetéshez tartozhat egy job_tag és több County
   * Egy hirdetéshez többször, nem adható hozzá ugyan az a county
* Egy Userhez tartozhat több foglalkozás
   * Egy Userhez tartozhat több job_tag

> Naptár a szakembereknek mikor dolgoznak