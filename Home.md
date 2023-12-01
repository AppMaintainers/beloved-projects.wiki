## MVP for BelovedProjects

* [x] design (július 13-ig Attila elkészíti őket egy-egy sablonba)
  * [x] listázások
  * [x] formok
  * [x] toast
  * [x] header
  * [x] login oldal / regisztrációs oldal
  * [x] error oldalak
  * [x] kezdőlap: projektek kompakt formában
  * [x] projekt page oldal
* [ ] kritikus szolgáltatások (accounts)
  * [x] projekthez tartozik
  * [x] a meglévő táblázat leképezése egy formba
  * [x] a ki adhat hozzáférést kérdésre userek (shadow userek) legyenek kötve
  * ~~ha csak egy valakinek van hozzáférése, akkor az is legyen userrel hivatkozva~~ a "Who manages the account?" tartalmazza a usert / usereket, nincs szükség további kapcsolatokra
* [x] linkek
  * [x] egy lista ami a projekthez tartozik
  * [x] csak egy név és egy url
  * [ ] abc sorrendben listázva
* [ ] user management deaktiválás
  * [x] név, email
  * [ ] (nincs profilkép)
  * [x] shadow user, létrehozás, listázás, szerkesztés
  * [ ] shadow user deaktiválás
* [ ] meghívók kezelése regisztráció helyett
  * [x] shadow usereket készítünk mielőtt meghívjuk őket belépni
  * [ ] emailben kiküldött invitation
  * [ ] normál password bejelentkezés helyett magic link
* [x] projekt létrehozása, listázása, szerkesztése, törlése
  * [x] csak a nevét tartjuk meg, a többi oszlopot kitörölhetjük

* [ ] szerepek
  * [ ] cégvezetés
    * [ ] meg tud hívni embereket
    * [x] projektet hozhat létre
    * [x] hozzáadhat embereket projektekhez
    * [x] levehet embereket projektekről
    * [x] látja az összes projektet (hozzákötés nélkül)
    * [x] látja az összes felhasználót
    * [ ] deaktiválni tud más felhasználókat
    * [x] minden mást tud, amit egy fejlesztő (normál felhasználó)
  * [x] normál user (fejlesztők és ügyfelek)
    * [x] csak a számára elérhető projekteket látja
    * [x] accountokat tudja kezelni a saját projektjein
    * [x] linkeket tudja kezelni a saját projektjein
