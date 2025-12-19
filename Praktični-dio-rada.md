![alt](url)# 3. Praktični dio rada

## 3.1. Instalacija i pokretanje Kubernetes klastera

## 3.2. Pokretanje višeslojne aplikacije na klasteru

## 3.3. Instalacija alata za skeniranje ranjivosti

### 3.3.1. Trivy

U ovom dijelu praktičnog rada opisan je postupak instalacije alata Trivy, koji se koristi za provjeru sigurnosti kontejnerskih slika prije i nakon uvođenja ranjivosti. Trivy je alat otvorenog koda razvijen od strane tvrtke Aqua Security, a njegova osnovna namjena je automatsko otkrivanje poznatih sigurnosnih ranjivosti u Docker slikama i njihovim ovisnostima. Zbog jednostavnog korištenja i jasnog prikaza rezultata, Trivy je posebno pogodan za primjenu u edukativnim i razvojnim okruženjima.
Budući da se praktični dio rada izvodi na operacijskom sustavu Windows, Trivy je instaliran korištenjem službenih instalacijskih datoteka dostupnih na službenim stranicama projekta. Ovakav način instalacije preporučen je u službenoj dokumentaciji i omogućuje stabilno korištenje alata bez potrebe za dodatnim paketnim menadžerima ili složenim konfiguracijama.

Prije same instalacije Trivy alata bilo je potrebno osigurati da je na sustavu instaliran i pokrenut Docker Desktop. Docker je nužan jer Trivy koristi Docker okruženje za pristup i analizu kontejnerskih slika. Također je bilo potrebno imati administratorska prava na računalu kako bi se alat mogao pravilno instalirati i dodati u sistemsku putanju operacijskog sustava.

Postupak instalacije započinje preuzimanjem odgovarajuće verzije Trivy alata sa službene dokumentacije. Za operacijski sustav Windows dostupna je arhiva u .zip formatu koja sadrži izvršnu datoteku trivy.exe. Nakon preuzimanja, arhiva se raspakira u odabrani direktorij na lokalnom računalu, primjerice C:\trivy.



Kako bi se Trivy mogao pokretati iz bilo kojeg direktorija u naredbenom retku, potrebno je dodati putanju do raspakirane datoteke u PATH varijablu okruženja. Na taj način omogućuje se jednostavno korištenje alata bez potrebe za upisivanjem pune putanje do izvršne datoteke. Nakon dodavanja direktorija u PATH varijablu, promjene se primjenjuju ponovnim pokretanjem Command Prompt ili PowerShell prozora.

Nakon završetka instalacije, ispravnost instalacije provjerava se pokretanjem naredbe trivy version u naredbenom retku. Ako je instalacija uspješno provedena, naredba ispisuje verziju Trivy alata čime se potvrđuje da je alat pravilno instaliran i spreman za korištenje.



U nastavku praktičnog dijela rada Trivy se koristi isključivo za skeniranje Docker slika frontend i backend aplikacije. Analizom se identificiraju sigurnosne ranjivosti različitih razina ozbiljnosti, uključujući LOW, MEDIUM, HIGH i CRITICAL, što omogućuje jasnu usporedbu sigurnosnog stanja kontejnerskih slika prije i nakon uvođenja namjernih ranjivosti. Na taj način Trivy predstavlja temeljni alat za procjenu sigurnosti kontejnerskih slika u okviru ovoga rada.

### 3.3.2. Kube-bench

### 3.3.3. Kube-hunter

## 3.4. Analiza sigurnosnog stanja prije uvođenja ranjivosti


## 3.5. Uvođenje ranjivosti u sustav

U ovom dijelu rada fokus je stavljen na namjerno uvođenje sigurnosnih ranjivosti unutar Kubernetes okruženja, s ciljem demonstracije pogrešnih konfiguracija. Takav pristup omogućuje jasniji uvid u posljedice loših sigurnosnih odluka te služi kao osnova za kasniju analizu i skeniranje ranjivosti pomoću sigurnosnih alata. Zadatak je zahtijevao namjerno pogrešno konfiguriranje određenih aspekata sustava, uključujući korištenje zastarjelih kontejnerskih slika, pokretanje kontejnera s povišenim privilegijama (ili kao root), izlaganje nepotrebnih servisa i portova te onemogućavanje ili pogrešnu konfiguraciju sigurnosnih politika kao što su RBAC i mrežne politike. Ove promjene su rezultirale u značajno povećanom broju ranjivosti u odnosu na originalnu implementaciju aplikacije Chatty, što nam omogućuje bolje razumijevanje kako pogrešne konfiguracije mogu ugroziti sigurnost Kubernetes klastera. U nastavku ćemo opisati svaku uvedenu ranjivost, uz primjere promjene.

Prvi korak uvođenja ranjivosti odnosio se na namjerno korištenje zastarjelih verzija kontejnerskih slika. U Dockerfile konfiguracijama za backend i frontend dio aplikacije, umjesto novijih i sigurnijih verzija, korištene su starije verzije _Node.js_ i _Nginx_ slika. Konkretno, _Node.js_ verzija 16 zamijenila je prethodno korištenu verziju 18-alpine, dok je za frontend produkcijsku fazu korištena zastarjela verzija _Nginx_ 1.16. U nastavku možemo vidjeti promjene u backend-u na slici 17, i frontend-a na slici 18.

<p align="center">
  <img src="https://github.com/user-attachments/assets/71418c7c-9717-4a01-806d-26b797436cc5" width="715" height="187" alt="Slika 19"/>
  <br>
  <em>Slika 17. Uvođenje starijih verzija slika u backend/Dockerfile</em>
</p>


<p align="center">
  <img width="729" height="1306" alt="image_2025-12-19_11-30-13" src="https://github.com/user-attachments/assets/47fccf1f-06db-436a-b6db-623ffd1f4cf1" />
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
  <img src="https://github.com/user-attachments/assets/b914cba7-1ba2-4ffd-afa5-8861877262f2" width="655" height="961" alt="Slika 21"/>
  <br>
  <em>Slika 21. Izvršavanje pod-a s root privilegijama, eskalacije privilegija, Linux capabilities</em>
</p>

Još jedna od namjerno uvedenih ranjivosti odnosi se i na izlaganje nepotrebnih portova. Backend dio aplikacije konfiguriran je tako da, uz standardni aplikacijski port, izlaže i dodatne debug port koji se koristi za _Node.js inspector_ te mongoDB port koji omogučava pregled cijele baze, prikazano u nastavku na slici 22. Takvi portovi nikada ne bi smjeli biti dostupni u produkcijskom okruženju jer mogu omogućiti neovlašteno „zavirivanje“ i debugiranje aplikacije te curenje osjetljivih informacija. Osim toga, u početnim konfiguracijama baze podataka korištene su slabe i lako pogodite vjerodajnice (korisničko ime i lozinka) koje su zapisane u otvorenom tekstu unutar _.yaml_ datoteka, u nastavku prikazano na slici 23. Izostavljanjem korištenja Kubernetes _secrets_ mehanizma dodatno naglašava sigurnosni propust i predstavlja čestu grešku u loše dizajniranim sustavima.

<p align="center">
  <img src="https://github.com/user-attachments/assets/46f0c5ee-d88f-40f9-9566-6c4595815357" width="384" height="145" alt="Slika 22"/>
  <br>
  <em>Slika 22. Dodani debug i mongoDB portovi koji su izloženi</em>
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
  <img src="https://github.com/user-attachments/assets/59e61793-cbab-4e6b-91b6-c7887d657231" width="983" height="608" alt="Slika 25"/>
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

## 3.7. Uklanjanje ranjivosti i jačanje sustava

## 3.8.  Analiza sigurnosnog stanja nakon jačanja sustava

## 3.9. Skripta za automatsko pokretanje i skeniranje 


