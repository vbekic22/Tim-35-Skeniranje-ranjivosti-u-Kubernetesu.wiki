# 3. Praktični dio rada

## 3.1. Instalacija i pokretanje Kubernetes klastera

## 3.2. Pokretanje višeslojne aplikacije na klasteru

## 3.3. Instalacija alata za skeniranje ranjivosti

### 3.3.1. Trivy

U ovom dijelu praktičnog rada opisan je postupak instalacije alata Trivy, koji se koristi za provjeru sigurnosti kontejnerskih slika prije i nakon uvođenja ranjivosti. Trivy je alat otvorenog koda razvijen od strane tvrtke Aqua Security, a njegova osnovna namjena je automatsko otkrivanje poznatih sigurnosnih ranjivosti u Docker slikama i njihovim ovisnostima. Zbog jednostavnog korištenja i jasnog prikaza rezultata, Trivy je posebno pogodan za primjenu u edukativnim i razvojnim okruženjima.
Budući da se praktični dio rada izvodi na operacijskom sustavu Windows, Trivy je instaliran korištenjem službenih instalacijskih datoteka dostupnih na službenim stranicama projekta. Ovakav način instalacije preporučen je u službenoj dokumentaciji i omogućuje stabilno korištenje alata bez potrebe za dodatnim paketnim menadžerima ili složenim konfiguracijama.

Prije same instalacije Trivy alata bilo je potrebno osigurati da je na sustavu instaliran i pokrenut Docker Desktop. Docker je nužan jer Trivy koristi Docker okruženje za pristup i analizu kontejnerskih slika. Također je bilo potrebno imati administratorska prava na računalu kako bi se alat mogao pravilno instalirati i dodati u sistemsku putanju operacijskog sustava.

Postupak instalacije započinje preuzimanjem odgovarajuće verzije Trivy alata sa službene dokumentacije. Za operacijski sustav Windows dostupna je arhiva u .zip formatu koja sadrži izvršnu datoteku trivy.exe. Nakon preuzimanja, arhiva se raspakira u odabrani direktorij na lokalnom računalu, primjerice C:\trivy.

<p align="center">
<img width="756" height="72" alt="SIS1" src="https://github.com/user-attachments/assets/42c38de6-9562-4925-8a85-52c7ca5591c0" />
  <br>
  <em>Slika 18. Provjera ispravnosti instalcije</em>
</p>

Kako bi se Trivy mogao pokretati iz bilo kojeg direktorija u naredbenom retku, potrebno je dodati putanju do raspakirane datoteke u PATH varijablu okruženja. Na taj način omogućuje se jednostavno korištenje alata bez potrebe za upisivanjem pune putanje do izvršne datoteke. Nakon dodavanja direktorija u PATH varijablu, promjene se primjenjuju ponovnim pokretanjem Command Prompt ili PowerShell prozora.

Nakon završetka instalacije, ispravnost instalacije provjerava se pokretanjem naredbe trivy version u naredbenom retku. Ako je instalacija uspješno provedena, naredba ispisuje verziju Trivy alata čime se potvrđuje da je alat pravilno instaliran i spreman za korištenje.

<p align="center">
  ![SIS2](https://github.com/user-attachments/assets/2e4f3efd-166a-461d-a2ac-e53322f942f5)
  <br>
  <em>Slika 18. Provjera ispravnosti instalcije</em>
</p>

U nastavku praktičnog dijela rada Trivy se koristi isključivo za skeniranje Docker slika frontend i backend aplikacije. Analizom se identificiraju sigurnosne ranjivosti različitih razina ozbiljnosti, uključujući LOW, MEDIUM, HIGH i CRITICAL, što omogućuje jasnu usporedbu sigurnosnog stanja kontejnerskih slika prije i nakon uvođenja namjernih ranjivosti. Na taj način Trivy predstavlja temeljni alat za procjenu sigurnosti kontejnerskih slika u okviru ovoga rada.

### 3.3.2. Kube-bench

### 3.3.3. Kube-hunter

## 3.4. Analiza sigurnosnog stanja prije uvođenja ranjivosti


## 3.5. Uvođenje ranjivosti u Kubernetes klaster

U ovom dijelu rada fokus je stavljen na namjerno uvođenje sigurnosnih ranjivosti unutar Kubernetes okruženja, s ciljem demonstracije pogrešnih konfiguracija. Takav pristup omogućuje jasniji uvid u posljedice loših sigurnosnih odluka te služi kao osnova za kasniju analizu i skeniranje ranjivosti pomoću sigurnosnih alata. Zadatak je zahtijevao namjerno pogrešno konfiguriranje određenih aspekata sustava, uključujući korištenje zastarjelih kontejnerskih slika, pokretanje kontejnera s povišenim privilegijama (ili kao root), izlaganje nepotrebnih servisa i portova te onemogućavanje ili pogrešnu konfiguraciju sigurnosnih politika kao što su RBAC i mrežne politike. Ove promjene su rezultirale u značajno povećanom broju ranjivosti u odnosu na originalnu implementaciju aplikacije Chatty, što nam omogućuje bolje razumijevanje kako pogrešne konfiguracije mogu ugroziti sigurnost Kubernetes klastera. U nastavku ćemo opisati svaku uvedenu ranjivost, uz primjere promjene.

Prvi korak uvođenja ranjivosti odnosio se na namjerno korištenje zastarjelih verzija kontejnerskih slika. U Dockerfile konfiguracijama za backend i frontend dio aplikacije, umjesto novijih i sigurnijih verzija, korištene su starije verzije _Node.js_ i _Nginx_ slika. Konkretno, _Node.js_ verzija 16 zamijenila je prethodno korištenu verziju 18-alpine, dok je za frontend produkcijsku fazu korištena zastarjela verzija _Nginx_ 1.16. U nastavku možemo vidjeti promjene u backend-u na slici 17, i frontend-a na slici 18.

<p align="center">
  <img src="https://github.com/user-attachments/assets/a08b3842-6d2e-4659-80d3-b6e93176672c" width="729" height="1000" alt="Slika 19"/>
  <br>
  <em>Slika 17. Uvođenje starijih verzija slika u backend/Dockerfile</em>
</p>

<p align="center">
  <img width="729" height="1000" alt="slika 18" src="https://github.com/user-attachments/assets/47fccf1f-06db-436a-b6db-623ffd1f4cf1" />
  <br>
  <em>Slika 18. Uvođenje starijih verzija slika u frontend/Dockerfile</em>
</p>




Takav pristup značajno povećava sigurnosni rizik jer starije verzije softvera sadrže poznate ranjivosti (CVE-ove) koje su u novijim izdanjima već „zakrpane“. Osim toga, korištenje _Debian_-baziranih slika umjesto minimalnih _alpine_ slika dodatno povećava površinu napada zbog većeg broja instaliranih paketa. Sličan pristup primijenjen je i kod baze podataka, gdje je _MongoDB_ slika namjerno zaključana na verziju 4.0, koja je znatno starija i sadrži poznate kritične sigurnosne propuste. Time je stvoren realističan scenarij aplikacije koja koristi zastarjeli softver, što je čest problem u dugotrajno održavanim sustavima. Prikaz promjene slike možemo vidjeti u nastavku.

<p align="center">
  <img src="https://github.com/user-attachments/assets/71418c7c-9717-4a01-806d-26b797436cc5" width="715" height="187" alt="Slika 19"/>
  <br>
  <em>Slika 19. Uvođenje starijih verzija slika za MongoDB</em>
</p>

Sljedeći korak bio je uvođenje ranjivosti kroz nesigurne _runtime_ konfiguracije. U Dockerfile-ovima je uklonjena praksa kreiranja korisnika s ograničenim privilegijama, čime su kontejneri ostavljeni da se izvršavaju kao root korisnik, što je prikazano u nastavku na slici 20. Takva konfiguracija predstavlja značajan sigurnosni rizik jer potencijalni napadač, u slučaju kompromitacije aplikacije, dobiva root pristup unutar kontejnera. Dodatno, u Kubernetes deployment _.yaml_ datotekama je definiran _securityContext_ s postavkom _runAsUser: 0_, čime se potvrđuje izvršavanje pod-ova s root privilegijama. Također su omogućene eskalacije privilegija, dopušten je upis u root filesystem te su dodijeljene sve Linux capabilities, bez ikakvog ograničavanja, što je prikazano na slici 21. Ovakva konfiguracija predstavlja primjer izrazito nesigurne prakse koja može dovesti do potpunog preuzimanja kontrole nad kontejnerom, a u određenim slučajevima i nad samim čvorom klastera.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c0c17b2a-6820-422d-9954-dab3d86cfb51" width="1009" height="772" alt="Slika 20"/>
  <br>
  <em>Slika 20. Uklonjena praksa kreiranja korisnika s ograničenim privilegijama</em>
</p>

<p align="center">
  <img width="709" height="732" alt="image_2025-12-19_11-32-32" src="https://github.com/user-attachments/assets/fd38b11c-3918-42bb-8b38-cb8daa4e3a1c" />
  <br>
  <em>Slika 21. Izvršavanje pod-a s root privilegijama, eskalacije privilegija, Linux capabilities</em>
</p>


Još jedna od namjerno uvedenih ranjivosti odnosi se i na izlaganje nepotrebnih portova. Backend dio aplikacije konfiguriran je tako da, uz standardni aplikacijski port, izlaže i dodatan debug port koji se koristi za _Node.js inspector_, prikazano u nastavku na slici 22. Takvi portovi nikada ne bi smjeli biti dostupni u produkcijskom okruženju jer mogu omogućiti neovlašteno „zavirivanje“ i debugiranje aplikacije te curenje osjetljivih informacija. Osim toga, u početnim konfiguracijama baze podataka korištene su slabe i lako pogodite vjerodajnice (korisničko ime i lozinka) koje su zapisane u otvorenom tekstu unutar _.yaml_ datoteka, u nastavku prikazano na slici 23. Izostavljanjem korištenja Kubernetes _secrets_ mehanizma dodatno naglašava sigurnosni propust i predstavlja čestu grešku u loše dizajniranim sustavima.

<p align="center">
  <img width="457" height="647" alt="image_2025-12-19_11-30-56" src="https://github.com/user-attachments/assets/dc472397-3c8d-4674-8445-db31fa2a0d95" />
  <br>
  <em>Slika 22. Dodani debug porto koji je izložen</em>
</p>



<p align="center">
  <img src="https://github.com/user-attachments/assets/e46494f1-68c6-4ea1-95f7-a846ac9ed227" width="298" height="92" alt="Slika 23"/>
  <br>
  <em>Slika 23. Korištenje lako pogodivih vjerodajnica</em>
</p>

Posljednji dio namjernog uvođenja ranjivosti odnosi se na sigurnosne politike klastera. Kreirane su _RBAC Role_ i _ClusterRole_ konfiguracije koje omogućuju pristup svim API grupama, resursima i akcijama, prikazano u nastavku na slici 24. Takav pristup u potpunosti krši princip najmanjih privilegija i omogućuje potpunu kontrolu nad namespace-om, odnosno cijelim klasterom. Uz _RBAC_, uvedene su i namjerno loše konfigurirane mrežne politike. Jedna od _NetworkPolicy_ konfiguracija dopušta sav ulazni i izlazni promet, čime se u potpunosti poništava svrha mrežne segmentacije, što možemo vidjeti u nastavku na slici 24. S druge strane, druga mrežna politika blokira sav promet prema određenim pod-ovima, što rezultira nefunkcionalnošću aplikacije. Oba primjera jasno demonstriraju kako pogrešno postavljene mrežne politike mogu ili potpuno ukloniti sigurnost ili onemogućiti rad aplikacije. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/5219cc96-41ef-49b5-bb20-e036945fa87b" width="1278" height="686" alt="Slika 24"/>
  <br>
  <em>Slika 24. Kreirane RBAC Role i ClusterRole konfiguracije</em>
</p>

<p align="center">
  <img width="692" height="858" alt="image_2025-12-19_11-31-26" src="https://github.com/user-attachments/assets/0d3c698b-5084-4ca3-b2ea-614e718a7500" />
  <br>
  <em>Slika 25. NetworkPolicy konfiguracije</em>
</p>


Dodatno, kreiran je namespace s oznakama koje omogućuju pokretanje privilegiranih pod-ova, čime su onemogućeni Pod Security standardi, prikazano u nastavku na slici 24. Takva konfiguracija služi kao primjer okruženja bez ikakvih sigurnosnih ograničenja na razini pod-ova. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/cf1068cb-82f5-4c4b-a0ae-7734ffeba68f" width="686" height="229" alt="Slika 26"/>
  <br>
  <em>Slika 26. Kreiran namespace za omogućavanje pokretanje privilegiranih podova</em>
</p>

Namjernim uvođenjem navedenih ranjivosti stvoren je kontrolirani, ali realistično nesiguran Kubernetes sustav. Time su ispunjeni svi zahtjevi zadatka, a dobivena konfiguracija predstavlja kvalitetnu osnovu za daljnje poglavlje rada u kojem se provodi analiza i skeniranje sigurnosnih propusta pomoću predstavljenih alata. Ovakav pristup omogućuje jasnu usporedbu između sigurnih i nesigurnih konfiguracija te naglašava važnost pravilnog dizajna i održavanja Kubernetes okruženja.

## 3.6. Analiza sigurnosnog stanja nakon uvođenja ranjivosti

## 3.7. Jačanje sigurnosti Kubernetes klastera

Nakon namjernog uvođenja sigurnosnih ranjivosti opisanih u 3.5. poglavlju te skeniranja stanja, sljedeći korak rada bio je primjena najboljih sigurnosnih vježbi s ciljem mitigacije identificiranih rizika i jačanja sigurnosti Kubernetes klastera. Fokus ovog dijela rada bio je na uklanjanju pogrešnih konfiguracija i implementaciji preporučenih sigurnosnih mehanizama, uključujući ažuriranje kontejnerskih slika na ne-ranjive verzije, uvođenje potrebnih _RBAC_ pravila, implementaciju _NetworkPolicy_ konfiguracija za mrežnu segmentaciju te primjenu pod sigurnosnih administracija _(engl. Pod Security Admission - PSA)_ mehanizma za provođenje sigurnosnih standarda na razini pod-ova. Ovim pristupom omogućena je jasna usporedba između namjerno nesigurne i ojačane verzije sustava, čime se demonstrira kako pravilne konfiguracije značajno smanjuju površinu napada i ukupni sigurnosni rizik Kubernetes okruženja.

Prvi korak jačanja sigurnosti odnosio se na ažuriranje kontejnerskih slika na novije i sigurnije verzije. U Dockerfile konfiguracijama za backend i frontend dio aplikacije zamijenjene su zastarjele verzije _Node.js_ i _Nginx_ slika novijim _LTS_ izdanjima. Konkretno, _Node.js_ verzija 16 zamijenjena je verzijom 20, dok je za frontend produkcijsku fazu korištena novija stabilna verzija _Nginx_ 1.27. Ove promjene prikazane su u nastavku na slici xx za backend i slici XX za frontend.

<p align="center">
  <img width="643" height="987" alt="image_2025-12-19_12-04-40" src="https://github.com/user-attachments/assets/4f63d7a3-8473-4b52-8c2d-77d678c50dd4" />
  <br>
  <em>Slika xx. Ažuriranje starijih verzija slika u backend/Dockerfile</em>
</p>

<p align="center">
  <img width="703" height="1159" alt="image_2025-12-19_12-04-59" src="https://github.com/user-attachments/assets/7b64310f-9251-4fca-a218-a9fa1f59a845" />
  <br>
  <em>Slika xx. Ažuriranje starijih verzija slika u frontend/Dockerfile</em>
</p>

Ažuriranjem kontejnerskih slika uklonjen je velik broj poznatih sigurnosnih ranjivosti (CVE-ova) prisutnih u starijim verzijama softvera. Također, korištenje aktivno održavanih _LTS_ verzija osigurava redovita sigurnosna ažuriranja i dugoročnu podršku. Sličan pristup primijenjen je i na bazu podataka, gdje je _MongoDB_ slika ažurirana s verzije 4.0 na verziju 7.0, čime su uklonjeni poznati kritični sigurnosni propusti prisutni u starijem izdanju. Prikaz promjene _MongoDB_ slike prikazan je u nastavku na slici XX.

<p align="center">
  <img width="338" height="88" alt="image_2025-12-19_12-07-47" src="https://github.com/user-attachments/assets/52a4cc8e-d0a7-4462-9a3d-667ea3e740f7" />
  <br>
  <em>Slika xx. Ažuriranje stare verzije slike mongoDB</em>
</p>

Sljedeći korak odnosio se na implementaciju _RBAC_ mehanizma u skladu s principom najmanjih privilegija. Za svaki dio aplikacije (backend, frontend i MongoDB) definiran je zaseban _ServiceAccount_, čime je izbjegnuto korištenje defaultnog _ServiceAccount-a_ s potencijalno preširokim dozvolama (svaki dio je isti, tako da se neće svaki zasebno prikazivati). Backend aplikaciji dodijeljena je posebna _Role_ s minimalnim potrebnim ovlastima, konkretno dozvolom za čitanje Kubernetes _secret_ resursa potrebnih za dohvat _JWT_ tajne. Ovaj _Role_ je zatim povezana s backend _ServiceAccount-om_ pomoću _RoleBinding-a_. Frontend i MongoDB podovi nemaju dodijeljene dodatne _Role_ ili dozvole jer ne komuniciraju s Kubernetes _API-jem_, čime se dodatno smanjuje rizik od zloupotrebe u slučaju kompromitacije pojedinog pod-a. Ovakav _RBAC_ model značajno ograničava potencijalne posljedice napada i sprječava neovlašten pristup resursima unutar namespace-a. U nastavku je prikazan _RBAC_ konfiguracija na slici xx.

<p align="center">
  <img width="568" height="1402" alt="image_2025-12-19_12-11-43" src="https://github.com/user-attachments/assets/1e960316-53d6-4b5c-9acc-5a30f171a5cc" />
  <br>
  <em>Slika xx. Postavljanje RBAC konfiguracija</em>
</p>

U svrhu dodatne izolacije i kontrole mrežnog prometa implementirane su _NetworkPolicy_ konfiguracije. Prvo je definirana _default deny_ politika koja blokira sav ulazni i izlazni promet između pod-ova unutar namespace-a, čime je onemogućena implicitna komunikacija između servisa, kasnije prikazano na slici xx. Nakon toga su definirane eksplicitne dozvole za nužne mrežne tokove: promet s Ingress controllera prema frontend pod-ovima, komunikacija između frontend i backend servisa te komunikacija između backend servisa i MongoDB baze podataka. Što je prikazano u nastavku na slikama xx i xx.

<p align="center">
  <img width="494" height="1011" alt="image_2025-12-19_12-13-46" src="https://github.com/user-attachments/assets/042a98d5-c48f-41d6-aa90-27104db779f6" />
  <br>
  <em>Slika xx. Definirana default deny politika koja blokira sav ulazni i izlazni promet između pod-ova</em>
</p>

<p align="center">
  <img width="536" height="1408" alt="image_2025-12-19_12-13-57" src="https://github.com/user-attachments/assets/7f5ba46b-03bc-44ea-a5f4-835e93b0f64f" />
  <br>
  <em>Slika xx. Prikaz definiranih eksplicitnih dozvola za nužne mrežne tokove</em>
</p>

Na ovaj način postignuta je mikro segmentacija mreže unutar klastera, čime se sprječava kretanje napadača u slučaju kompromitacije jednog od servisa. _NetworkPolicy_ konfiguracije osiguravaju da svaki servis može komunicirati isključivo s onim komponentama koje su mu nužno potrebne za ispravan rad aplikacije.

Posljednji korak jačanja sigurnosti odnosio se na implementaciju _PSA_ mehanizma. Na razini _namespace-a_ postavljene su oznake koje nameću korištenje _restricted_ sigurnosnog profila. Time Kubernetes automatski provjerava i blokira pokretanje pod-ova koji ne zadovoljavaju stroge sigurnosne zahtjeve, poput zabrane izvršavanja kao root korisnik, onemogućavanja eskalacije privilegija, uklanjanja svih Linux capabilities te korištenja defaultnog _seccomp profila_.

<p align="center">
  <img width="701" height="343" alt="image_2025-12-19_12-17-23" src="https://github.com/user-attachments/assets/9364bb4a-2cb2-4daa-acd6-4b5a28ef6f3b" />
  <br>
  <em>Slika xx. Implementacija PSA mehanizma</em>
</p>

Kako bi se zadovoljili zahtjevi restricted profila, u deployment konfiguracijama za backend, frontend i MongoDB dodani su odgovarajući _securityContext_ parametri. Pod-ovi se izvršavaju kao ne-root korisnici s eksplicitno definiranim UID-ovima, onemogućene su privilegirane operacije, a pristup root filesystem-u je ograničen u mjeri u kojoj to funkcionalnost aplikacije dopušta, prikazano kasnije u nastavku na slici xx, u deploymentu su iste promjene tako da će se samo jedna prikazati. Ove mjere značajno smanjuju mogućnost eskalacije privilegija i potencijalnog kompromitiranja host sustava.

<p align="center">
  <img width="660" height="1100" alt="image_2025-12-19_12-19-26" src="https://github.com/user-attachments/assets/d4231bdd-f952-4a47-9bce-22e98a10aa26" />
  <br>
  <em>Slika xx. Postavljanje zahtjeva restricted profila</em>
</p>

Primjenom navedenih sigurnosnih mjera uspješno su ispunjeni svi zahtjevi zadatka koji se odnose na primjenu najboljih sigurnosnih vježbi u Kubernetes okruženju. Rezultirajuća konfiguracija predstavlja ojačanu i sigurnu verziju aplikacije Chatty, koja je znatno otpornija na poznate napade i pogrešne konfiguracije u odnosu na ranije predstavljenu ranjivu implementaciju. Ovakav pristup jasno demonstrira važnost pravilne konfiguracije Kubernetes resursa te pruža kvalitetnu osnovu za usporednu analizu sigurnih i nesigurnih sustava u nastavku rada.

## 3.8.  Analiza sigurnosnog stanja nakon jačanja sustava

## 3.9. Skripta za automatsko pokretanje i skeniranje 


