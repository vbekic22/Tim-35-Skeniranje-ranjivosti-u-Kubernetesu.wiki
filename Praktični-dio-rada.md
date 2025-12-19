# 3. Praktični dio rada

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

## 3.6. Analiza sigurnosnog stanja nakon uvođenja ranjivosti

## 3.7. Uklanjanje ranjivosti i jačanje sustava

## 3.8.  Analiza sigurnosnog stanja nakon jačanja sustava

## 3.9. Skripta za automatsko pokretanje i skeniranje 


