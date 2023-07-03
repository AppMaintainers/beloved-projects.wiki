## MVP for BelovedProjects

* [ ] design (július 13-ig Attila elkészíti őket egy-egy sablonba)
  * [ ] listázások
  * [ ] formok
  * [ ] toast #58
  * [x] header
  * [ ] login oldal / regisztrációs oldal
  * [ ] error oldalak
  * [ ] kezdőlap: projektek kompakt formában
  * [ ] projekt page oldal
* [ ] kritikus szolgáltatások (accounts)
  * [x] projekthez tartozik
  * [ ] a meglévő táblázat leképezése egy formba #61
  * [ ] a ki adhat hozzáférést kérdésre userek (shadow userek) legyenek kötve
  * [ ] ha csak egy valakinek van hozzáférése, akkor az is legyen userrel hivatkozva
* [ ] linkek
  * [ ] egy lista ami a projekthez tartozik
  * [ ] csak egy név és egy url
  * [ ] abc sorrendben listázva
* [ ] user létrehozás, shadow user, listázás, szerkesztés, deaktiválás
  * [ ] név, email
  * [ ] (nincs profilkép)
* [ ] meghívók kezelése regisztráció helyett
  * [ ] shadow usereket készítünk mielőtt meghívjuk őket belépni
  * [ ] emailben kiküldött invitation
  * [ ] normál password bejelentkezés helyett magic link
* [ ] projekt létrehozása, listázása, szerkesztése, törlése
  * [ ] csak a nevét tartjuk meg, a többi oszlopot kitörölhetjük

* [ ] szerepek
  * [ ] cégvezetés
    * [ ] meg tud hívni embereket
    * [ ] projektet hozhat létre
    * [ ] hozzáadhat embereket projektekhez
    * [ ] levehet embereket projektekről
    * [ ] látja az összes projektet (hozzákötés nélkül)
    * [ ] látja az összes felhasználót
    * [ ] deaktiválni tud más felhasználókat
    * [ ] minden mást tud, amit egy fejlesztő (normál felhasználó)
  * [ ] normál user (fejlesztők és ügyfelek)
    * [ ] csak a számára elérhető projekteket látja
    * [ ] accountokat tudja kezelni a saját projektjein
    * [ ] linkeket tudja kezelni a saját projektjein
