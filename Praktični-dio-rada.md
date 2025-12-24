# 3. Praktični dio rada

## 3.1. Instalacija i pokretanje Kubernetes klastera

U ovom dijelu započinjemo našu implementaciju praktičnog dijela projekta gdje ćemo u početku prikazati na koji način se kreira i pokreće Kubernetes klaster na lokalnom računalu. Ovaj početni dio manje-više prati osnovnu stranicu za preuzimanje i pokretanje klastera na minikube-ovim službenim stranicama. (Minikube Start, 2025).
Najprije započinjemo sa instalacijom minikube-a na lokalno računalo. S obzirom da su sva računala članova tima na operacijskom sustavu Windows radi jednostavnosti smo odabrali da se sve odvija na tom OS-u. S time i odabiremo opciju za instalaciju koju možemo vidjeti na sljedećoj slici.
<p align="center">
<img width="765" height="479" alt="image" src="https://github.com/user-attachments/assets/f9740390-0bfc-490a-9453-729b6c5722fe" />
<br>
  <em>Slika 2. Prikaz instalacije minikube-a</em>
</p>
<br>
Nakon što smo preuzeli instalacijsku datoteku (ako smo odabrali tu opciju) pokreće se installer za minikube distribuciju. Installer samo predstavlja jednostavno click-through sučelje gdje samo potvrdimo lokaciju instalacije i odaberemo jezik. Nakon toga kao što vidimo na prethodnoj slici je potrebno pokrenuti PowerShell aplikaciju na računalu kao administrator sustava. Nakon pokretanja PowerShell-a kopiramo sljedeću naredbu unutar njega:
<br><br>

```javascript
$oldPath = [Environment]::GetEnvironmentVariable('Path', [EnvironmentVariableTarget]::Machine)
if ($oldPath.Split(';') -inotcontains 'C:\minikube'){
  [Environment]::SetEnvironmentVariable('Path', $('{0};C:\minikube' -f $oldPath), [EnvironmentVariableTarget]::Machine)
}
```
<br>
Ono što ova naredba izvodi je postavljanje varijable okruženja na lokalnom računalu na kojem pokrećemo Kubernetes klaster putem minikube-a. To je potrebno da prilikom pokretanja minikube distribucije da minikube zna gdje naći potrebnu izvršnu datoteku. 

Nakon osnovne instalacije potrebno je još prikazati na koji način možemo pokrenuti naš prvi klaster koristeći novoinstaliranu distribuciju. Za osnovnu komunikaciju i pokretanje bilo čega koristeći minikube se koristi CMD (engl. Command Line Interface) na lokalnom računalu. Nakon što pokrenemo CMD kao administrator na računalu možemo započeti stvaranjem prvog klastera. 


S obzirom da je minikube Kubernetes distribucija primarno namijenjena učenju i razvoju i postavljanju jednostavnih aplikacija primarna mu je namjena pokretanje jednog klastera na lokalnom računalu. Iako se može koristiti za pokretanje više klastera za takve vrste poslova postoje prikladniji i robusniji alati. S obzirom na to pokretanje klastera na minikube-u se provodi jednostavnom naredbom: <br>

```javascript
minikube start
```
<br>
Nakon pokretanja ove naredbe i njenog završetka dobijamo sljedeći zaslon.
<br>
<p align="center">
<img width="945" height="293" alt="image" src="https://github.com/user-attachments/assets/b148404e-4036-4130-8f93-3cc0c3facb4d" />
<br>
<em>Slika 3. Prikaz uspješnog stvaranja klastera</em>
</p>
Kao što vidimo samim pokretanjem naredbe minikube je odradio mnog stvari sam. Među njima su pokretanje na dockeru, stvaranje kontrolne ravni, konfiguracija mreže te usmjeravanje alata kubectl na naš novostvoreni klaster. Kubectl je kontrolni alat za sve zadatke koji su potrebni prilikom stvaranja, uređivanja i brisanja bilo kakvih resursa za klaster. Koristit će se više kasnije prilikom pokretanja aplikacije na klasteru.

Za sada možemo vidjeti status naše aplikacije pomoću komande : minikube status 
Ona ispisuje ovakav rezultat za stvoreni klaster: <br><br>

```javascript
minikube status
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

<br><br>
Kao što vidimo naš klaster je pokrenut i trenutno je u stanju „Running“ na lokalnom uređaju. Ako pokrenemo komandu: kubectl get pods možemo vidjeti i sve pod-ove koje smo spominjali ranije u teorijskim dijelovima projekta. Rezultat komande je sljedeći: <br><br>

```javascript
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   10m   v1.34.0
```

<br><br>

Kao što vidimo jedini pod koji je trenutno pokrenut je tipa control-plane, odnosno pod kontrolne ravni. S obzirom da još ništa ne deploy-amo putem minikube-a to je i očekivano stanje. Možemo također uz pomoć naredbe: kubectl get po -A izlistati sve druge pod-ove koje ne možemo vidjeti sa prvotnom naredbom. Oni se koriste za izvršavanje i menadžiranje klastera na načine koje smo objasnili u teorijskom dijelu. Njihovi dijelovi su <br><br>

```javascript
NAMESPACE     NAME                                READY   STATUS    RESTARTS   AGE
kube-system   coredns-66bc5c9577-hsdkv               1/1     Running   0          12m
kube-system   etcd-minikube                                    1/1     Running   0          12m
kube-system   kube-apiserver-minikube                  1/1     Running   0          12m
kube-system   kube-controller-manager-minikube  1/1     Running   0          12m
kube-system   kube-proxy-8vp5d                           1/1     Running   0          12m
kube-system   kube-scheduler-minikube               1/1     Running   0          12m
kube-system   storage-provisioner                        1/1     Running   0          12m

NAMESPACE     NAME                                READY   STATUS    RESTARTS   AGE
kube-system   coredns-66bc5c9577-hsdkv               1/1     Running   0          12m
kube-system   etcd-minikube                                    1/1     Running   0          12m
kube-system   kube-apiserver-minikube                  1/1     Running   0          12m
kube-system   kube-controller-manager-minikube  1/1     Running   0          12m
kube-system   kube-proxy-8vp5d                           1/1     Running   0          12m
kube-system   kube-scheduler-minikube               1/1     Running   0          12m
kube-system   storage-provisioner                        1/1     Running   0          12m
```

<br><br>
Tu vidimo razne dijelove koji se koriste za upravljanje našim klasterom kao što su etcd, apiserver, proxy, controller-manager, scheduler i storage-provisioner. 

Osim toga postoje druge jednostavne naredbe za upravljanje našim klasterom. Naredba: minikube pause se koristi za trenutno pauziranje rada našeg klastera ukoliko želimo zaustaviti rad klastera, ali ne izbrisati ga. Rezultira sljedećim izlazom: <br>
<p align="center">
<img width="945" height="81" alt="image" src="https://github.com/user-attachments/assets/d69c4f47-0ce3-4afb-b369-8ca88d29082c" />
<br>
<em>Slika 4. Izlaz naredbe minikube pause </em>
</p>

Kao što možemo vidjeti sve one komponente koje se koriste za upravljanje klasterom uključujući i kontrolnu ravan se nalaze u zasebnim kontejnerima te ih sve pauzira ova naredba. Naredba koja ponovno pokreće naš Kubernetes klaster je minikube unpause koja rezultira relativno sličnim izlazom: <br>
<p align="center">
<img width="945" height="83" alt="image" src="https://github.com/user-attachments/assets/b58c1a6f-fead-453a-828d-627912bfff53" /> <br>
<em>Slika 5. Izlaz naredbe minikube pause </em>
</p>

Ako želimo totalno zaustaviti rad klastera na našem računalu bez pauziranja koristimo naredbu minikube stop. Ta naredba rezultira jednostavnim ispisom poruke o zaustavljanju jednog čvora kao što vidimo na sljedećoj slici <br>
<p align="center">
<img width="411" height="122" alt="image" src="https://github.com/user-attachments/assets/afa1b102-39ef-4b4a-8182-9ee57c29698a" /> 
<br>
<em>Slika 6. Rezultat naredbe minikube stop</em>
</p>

Također ako želimo izbrisati Kubernetes klaster sa računala pokrenuli bi naredbu minikube delete minikube jer se naš trenutni klaster naziva minikube. S obzirom da nam to ne treba nećemo ni demonstrirati rad te naredbe jer bi to značilo ponovni proces dizanja klastera na računalu.

Još jedna važna stvar koju moramo spomenuti pod osnovne jest da postoji još veliki broj naredbi i uz pomoć komande minikube i kubectl koji se mogu koristiti za rukovanje klasterima, podovima, slikama kontejnera unutar tih podova i slično. Neke od važnijih u tom konekstu su: minikube addons, kubectl logs, kubectl create deployment/service/pod, kubectl describe -vrsta resursa -ime resursa, kubectl exec i slične komande. No upravo radi većeg broja komandi ovdje ćemo u sljedećem dijelu prilikom demonstracije pokretanja višeslojne aplikacije na našem klasteru prikazati i objasniti samo one relevantne za naš primjer. 
Osim navedenih postoji još jedna iznimno korisna komanda za vizualni pregled resursa koji su unutar našeg klastera, a to je komanda minikube dashboard. Pokretanjem te komande nam minikube otvara u našem zadanom osnovnom browseru cijeli GUI kojim možemo pregledavati naš klaster. Prikaz toga možemo vidjeti na sljedećoj slici. <br>
<p align="center">
<img width="945" height="464" alt="image" src="https://github.com/user-attachments/assets/e8678a93-1f14-404d-b5d7-9bb48b8d5633" />
<br>

<em>Slika 7. Prikaz minikube dashboard browser alata</em>
<br>
</p>
Kao što vidimo na prethodnoj slici trenutno nam jedino što možemo vidjeti je prikaz samo jednog čvora koji smo stvorili u osnovnom klasteru koji je u biti čvor kontrolne ravni. Osim toga ne možemo trenutno puno vidjeti na Dashboard alatu, međutim kasnije kada napravimo deployment-e na naš klaster ovaj pogled će biti drugačiji i imati ćemo više informacija o našem klasteru. 

To je bio osnovni pregled stvaranja i jednostavnog upravljanja klasterom u minikube distribuciji Kubernetesa. U sljedećem poglavlju radimo pregled deployment-a višeslojne aplikacije na lokalni minikube klaster.
<br>


## 3.2. Pokretanje višeslojne aplikacije na klasteru

U ovom poglavlju ćemo proučiti jedan od načina pokretanja višeslojne aplikacije na minikube distribuciji. S obzirom na to da je primarni zadatak ovog rada pregled, rad i skeniranje ranjivosti u Kubernetesu našli smo već implementiranu aplikaciju koju ćemo koristiti kao primjer načina postavljanja aplikacija na minikube distribuciju. Aplikacija se nalazi na repozitoriju https://github.com/krishna26605/Chat-app-K8s-minikube. Predstavlja implementaciju chat aplikacije koja se može koristiti za real-time razgovor između raznih prijavljenih klijenata. Na sljedećoj slici vidimo aplikaciju u akciji.

<p align="center">
<img width="872" height="444" alt="image" src="https://github.com/user-attachments/assets/38d01062-ee51-47ac-bd2c-856b74e9c6ea" />
<br>
<em>Slika 8. Slika razgovora između 2 klijenta</em>
</p>

Kao što možemo vidjeti na prethodnoj slici aplikacija Chatty implementirana od strane autora - Krishna Nikam sa čijeg smo repozitorija preuzeli kod za aplikaciju omogućuje real-time razgovor između svih klijenata na mreži prijavljenih u aplikaciju. Na prethodnoj slici imamo 2 aktivna klijenta prijavljena u 2 različita browsera koji simuliraju aplikaciju za razgovor. Aplikacija je dizajnirana kao višeslojna i raspoređena je na klasične 3 razine. Na prvoj razini, odnosno frontend-u je aplikacija pisana u React-u. Na drugoj razini – backend-u je aplikacija pisana u Node.js-u dok je na posljednjem sloju, odnosno sloju baze implementirana baza u obliku MongoDB baze podataka. Pri postavljanju ove aplikacije na naš Kubernetes klaster je bilo najprije potrebno klonirati repozitorij u neku lokalnu datoteku. 
<br>
Nakon kloniranja repozitorija imamo pristup kodu i potrebno je najprije pokrenuti Dockerfile-ove koji su spremljeni unutar direktorija frontend i backend unutar samog repozitorija. To radimo sa sljedećim naredbama nakon što uđemo u direktorij preuzetog repozitorija: <br>

```javascript
cd backend
docker build -t krishna026/chat-app-backend-image:latest . 
```
<br>
Ovim naredbama se pokreće docker build koji služi za gradnju slike na lokalnom računalu iz Dockerfile datoteke koja se nalazi u backend direktoriju ovog repozitorija. Time se stvara nova slika na našem računalu koja sadrži okruženje za pokretanje backend dijela projekta. <br>
<p align="center">
<img width="943" height="837" alt="image" src="https://github.com/user-attachments/assets/18592c54-dfb3-482b-818f-b7ec31f759d0" /> <br>
<em>Slika 9. Pokretanje naredbe docker build nad backend Dockerfile-om</em>
</p>
<br>
<p align="center">
<img width="768" height="1052" alt="image" src="https://github.com/user-attachments/assets/86c41d05-b90f-4f58-aba1-ef600659f4b5" />
<br>
<em>Slika 10. Prikaz Dockerfile-a za stvaranje slike backenda</em>
</p>
<br>
Kao što možemo vidjeti na prethodnoj slici izlaz docker build metode u konzoli nam prikazuje stvaranje slike za backend dio projekta. U sljedećoj slici možemo zapravo vidjeti Dockerfile koji je korišten za stvaranje te slike.<br>
 
Višefazna izgradnja Node.js aplikacije nalazi se u ovoj Dockerfile datoteci. U prvoj fazi instalira sve ovisnosti potrebne u produkciji i priprema aplikaciju. U drugoj fazi (Stage 2) izrađuje se slika uz pomoć nginx slike, koja se koristi za frontend okruženja u Dockeru. Nakon toga se kopira izlaz prve faze, postavlja se radni direktorij i aplikacija se postavlja u produkciju. Uvodi se korisnik nižih privilegija radi poboljšanja sigurnosti i otvara se port 5001 koji koristi backend. Na kraju backend dio se pokreće pomoću naredbe npm run start. <br>

Što se tiče pokretanja frontenda proces je manje-više isti. Dakle slično kao pokretanje backenda pokrećemo naredbe: <br>

```javascript
cd frontend
docker build -t krishna026/chat-app-frontend-image:latest .
```
<br>
Ovim naredbama ćemo stvoriti sliku iz Dockerfile datoteke koja se nalazi u frontend direktoriju. Pokretanjem dobijamo sličan izlaz kao i u pokretanju stvaranja slike za backend pa nećemo to ni prikazivati ovdje. Jedino što nam je ostalo je prikazati datoteku koja se koristi za stvaranje spomenute slike za frontend. To možemo vidjeti na sljedećoj slici. <br>
<p align="center">
<img width="740" height="930" alt="image" src="https://github.com/user-attachments/assets/73644458-ca05-4100-bced-a463843c514b" /> <br>
<em>Slika 11. Prikaz slike Dockerfile-a za stvaranje slike frontenda</em>
<br>
</p>
Ova Dockerfile konfiguracija koristi Node 18-alpine sliku za instaliranje svih potrebnih ovisnosti u izoliranom sloju "buildera", stvaranje produkcijskog paketa frontenda i postavljanje rezultata izgradnje u /app/dist. S tim, konačna slika miče osnovne ngnix resurse koji uključuju Node.js, izvorne datoteke ili ostale ovisnosti, što dodatno značajno smanjuje veličinu stvorene slike na lokalnom računalu. 

U drugoj fazi pokreće potpuno novu i čistu sliku temeljenu na nginx:stable-alpine, a zadani statički sadržaj Nginxa se uklanja kako bi se spriječilo posluživanje neželjenih i nepotrebnih datoteka. Zatim se izgrađeni frontend artefakti iz prve faze kopiraju u /usr/share/nginx/html, što je direktorij iz kojeg Nginx obično poslužuje statičke resurse.

Osim toga, prepisuje nginx konfiguraciju-nginx.conf- kako bi se ispravno postavila pravila usmjeravanja, predmemoriranja ili rezervna pravila, kao što su rezervna pravila SPA index.html. Konačno, port 80 je otvoren za pristup aplikaciji, a nginx se pokreće u "daemon off" načinu rada kako bi se zadržao kao proces broj 1 unutar kontejnera, što je standardna praksa za Docker okruženja. Time smo stvorili sliku frontenda i backenda na našem računalu. Prikaz tih slika imamo i unutar naše Docker Desktop aplikacije koja omogućuje kontejnerizaciju na našem računalu. To također možemo vidjeti na sljedećoj slici.
<br>
<p align="center">
<img width="945" height="74" alt="image" src="https://github.com/user-attachments/assets/ec321286-f613-4578-a917-facd99877fe6" />

<br>
<em>Slika 12. Prikaz stvorenih slika iz Dockerfile-ova</em>
</p>

<br>
Nakon osnovnog stvaranja slika potrebno je pokrenuti naredbe za pokretanje tih slika u minikube klasteru. Vlasnik repozitorija je složio to sve u yaml datoteke koje stvaraju sve minikube resurse te navodi da se sve pokreće sa sljedećim naredbama.
<br>

```javascript
kubectl apply -f namespace.yaml
kubectl apply -f mongo-pv.yaml
kubectl apply -f mongo-pvc.yaml
kubectl apply -f .
```
<br>

Naredba apply koja se koristi u kubectl alatu služi za primjenu konfiguracije koja je zapisana u nekoj yaml datoteci u ovom slučaju. Može se koristiti i sa drugim vrstama resursa u minikube-u. Datoteke namespace, mongo-pv i mongo-pvc se koriste za postavljanje osnovnih konfiguracija. Tu se definira ime namespace-a, te u druge dvije datoteke se stvara PersistentVolume i PersistentVolumeClaim za MongoDB bazu. PersistenVolume definira veličinu i vrstu baze na disku. PersistentVolumeClaim predstavlja zahtjeve aplikacije koja koristi tu bazu. MongoDB pod koristi PVC te se njegovi podaci trajno spremaju u putanji /mnt/data hosta, i ne gube se čak ni ako se pod obriše ili ponovno kreira. Dakle otporan je na padanje pod-ova projekta. Naposljetku se koristi naredba  kubectl apply -f . Tom naredbom se pokreću sve preostale konfiguracije koje se nalaze u preostalim yaml datotekama. Od preostalih yaml datoteka tu su one koje pokreću backend deployment i servis, frontend deployment i servis i mongoDB deployment i servis. Osim toga imamo pomoćne yaml konfiguracije za secrets aplikacije (pristupne podatke bazi) te ingress koji se koristi za rukovanje ulazno/izlaznim HTTP prometom.
<br>
Sada ćemo samo kratko prikazati sadržaje glavnih yaml datoteka da dobijemo osjećaj kako zapravo aplikacija funkcionira „ispod haube“ po pitanju minikube postavki. Bitno je naglasiti da s ovim nećemo raditi pregled koda Chatty aplikacije, nego samo postavki koji se tiču teme ovog rada, odnosno Kubernetes konfiguracije. Spomenuto je bilo u ranijem dijelu da se preostale konfiguracijske datoteke sastoje on frontend/backend deploymenta i servisa te postavki za bazu. S obzirom da su deployment i servis datoteke za slučajeve frontenda i backenda jako slične odabrati ćemo samo jednu da prikažemo način na koji funkcionira postavljanje konfiguracije za te resurse. Prikaz backend deploymenta i servisa imamo na sljedećim slikama. <br>

<p align="center">
<img width="724" height="806" alt="image" src="https://github.com/user-attachments/assets/3b912b8d-a655-459a-a176-bce7cb6dca22" />
<br>
<em>Slika 13. Prikaz yaml konfiguracijske datoteke za backend deployment</em>
</p>

Vidimo da se na početku definiraju neke osnovne stvari poput vrste definiranog resursa i namespace-a unutar kojeg će biti kreiran. Prvi zanimljiv tag je zapravo template koji definira u sebi sve ostalo. On u biti predstavlja nacrt za to kako će izgledati naš stvoreni pod i njegovi kontejneri unutar klastera. Kao što vidimo preuzima se slika koju smo ranije buildali za backend - krishna026/chat-app-backend-image. Autor također definira i resurse memorije i cpu-a za ovaj kontejner. Nakon toga slijedi izlaganje backend kontejnera na portu 5001 da se može komunicirati sa njim te nakon toga provodi postavljanje okruženja za spajanje sa bazom. Slijedi postavljanje dostupnih environment varijabli unutar ovog kontejnera koje u biti predstavljaju varijable za spajanje i komunikaciju sa bazom podataka i definiranje varijable za port backenda.Slijedi prikaz servisa za ovaj deployment. <br>

<p align="center">
<img width="340" height="381" alt="image" src="https://github.com/user-attachments/assets/8ec5d681-2ed7-416b-a005-fa4b05e7481a" />
<br>
<em>Slika 14. Prikaz servisa za deployment za backend</em>
</p>

Kao što vidimo servis ima puno kraću konfiguraciju. S obzirom da servis u Kubernetes minikube distribuciji predstavlja stabilnu mrežnu “adresu” (IP + port) koja pokazuje prema pod-ovima. Budući da se pod-ovi stalno brišu i kreiraju, mijenjaju svoje interne IP adrese. Da bi im mogli pristupiti neovisno o tome na kojoj su trenutno adresi koristi se servis u Kubernetesu. Dakle zato imamo ovakvu konfiguraciju. Osim toga je vrijedno još pogledati ingress konfiguraciju koju možemo vidjeti na sljedećoj slici.
<br>
<p align="center">
<img width="596" height="744" alt="image" src="https://github.com/user-attachments/assets/f94567ef-2d78-4a1c-b7bc-e6e11fb0b8b6" />
<br>
<em>Slika 15. Prikaz ingress mrežne konfiguracije</em>
</p>

Možemo vidjeti da su na početku definirani osnovni elementi, poput vrste resursa (Ingress) i imenskog prostora unutar kojeg će se kreirati. Nakon toga slijede oznake i napomene, koje se koriste za dodatnu konfiguraciju, poput pravila preusmjeravanja i onemogućavanja HTTPS preusmjeravanja u lokalnom okruženju. Najzanimljiviji dio je unutar oznake spec, gdje su definirana pravila usmjeravanja. Ovdje se određuje da će sav promet koji dolazi na korijensku rutu (/) biti poslan na frontend servis, dok će svi zahtjevi koji počinju s /api biti preusmjereni na backend servis na portu 5001. Na taj način, Ingress služi kao sloj koji omogućuje jednostavno usmjeravanje HTTP prometa na različite komponente aplikacije unutar klastera.
<br>
Naposljetku kada smo primjenili sve konfiguracije koje smo morali primijeniti da aplikacija može raditi možemo je pokrenuti sa sljedećim komandama.
<br>

```javascript
kubectl apply -f ingress.yml
minikube addons enable ingress
sudo -E kubectl port-forward service/ingress-nginx-controller -n ingress-nginx 80:80 &  --- exposing ingress controller svc
```
<br>

Nakon ovoga naša aplikacija je pokrenuta i možemo je vidjeti ili kroz CMD preglednom komandom kubectl get pods -n chat-app gdje će nam prikazati pod-ove pokrenute na našem minikube klasteru ili koristeći browser na localhostu (http://localhost/login) s time da se u datoteci ingress.yaml opcija host pretvori iz chat-app.com u localhost. Nakon toga kada pokrenemo localhost u nekom od naših browsera prikazuje nam se osnovni login prozor kojeg možemo vidjeti na sljedećoj slici.
<br>
<p align="center">
<img width="742" height="811" alt="image" src="https://github.com/user-attachments/assets/e3d96ec3-64c0-47c8-aad1-68d4cae7212f" />
<em>Slika 16. Prikaz login ekrana nakon pokretanja aplikacije</em>
</p>

## 3.3. Instalacija alata za skeniranje ranjivosti

### 3.3.1. Trivy

U ovom dijelu praktičnog rada opisan je postupak instalacije alata Trivy, koji se koristi za provjeru sigurnosti kontejnerskih slika prije i nakon uvođenja ranjivosti. Trivy je alat otvorenog koda razvijen od strane tvrtke Aqua Security, a njegova osnovna namjena je automatsko otkrivanje poznatih sigurnosnih ranjivosti u Docker slikama i njihovim ovisnostima. Zbog jednostavnog korištenja i jasnog prikaza rezultata, Trivy je posebno pogodan za primjenu u edukativnim i razvojnim okruženjima.
Budući da se praktični dio rada izvodi na operacijskom sustavu Windows, Trivy je instaliran korištenjem službenih instalacijskih datoteka dostupnih na službenim stranicama projekta. Ovakav način instalacije preporučen je u službenoj dokumentaciji i omogućuje stabilno korištenje alata bez potrebe za dodatnim paketnim menadžerima ili složenim konfiguracijama.

Prije same instalacije Trivy alata bilo je potrebno osigurati da je na sustavu instaliran i pokrenut Docker Desktop. Docker je nužan jer Trivy koristi Docker okruženje za pristup i analizu kontejnerskih slika. Također je bilo potrebno imati administratorska prava na računalu kako bi se alat mogao pravilno instalirati i dodati u sistemsku putanju operacijskog sustava.

Postupak instalacije započinje preuzimanjem odgovarajuće verzije Trivy alata sa službene dokumentacije. Za operacijski sustav Windows dostupna je arhiva u _.zip_ formatu koja sadrži izvršnu datoteku _trivy.exe_. Nakon preuzimanja, arhiva se raspakira u odabrani direktorij na lokalnom računalu, primjerice _C:\trivy_.

<p align="center">
<img width="945" height="90" alt="image" src="https://github.com/user-attachments/assets/44ced1a9-027a-4c41-a0ca-5ad48873b957" />
  <br>
  <em>Slika 17. Verzija Trivy alata sa službene dokumentacije</em>
</p>

Kako bi se Trivy mogao pokretati iz bilo kojeg direktorija u naredbenom retku, potrebno je dodati putanju do raspakirane datoteke u PATH varijablu okruženja. Na taj način omogućuje se jednostavno korištenje alata bez potrebe za upisivanjem pune putanje do izvršne datoteke. Nakon dodavanja direktorija u PATH varijablu, promjene se primjenjuju ponovnim pokretanjem Command Prompt ili PowerShell prozora.

Nakon završetka instalacije, ispravnost instalacije provjerava se pokretanjem naredbe _trivy version_ u naredbenom retku. Ako je instalacija uspješno provedena, naredba ispisuje verziju Trivy alata čime se potvrđuje da je alat pravilno instaliran i spreman za korištenje.

<p align="center">
<img width="508" height="69" alt="image" src="https://github.com/user-attachments/assets/8d855a5e-0f42-42cf-aa86-88165c3e4a6e" />
  <br>
  <em>Slika 18. Provjera ispravnosti instalcije</em>
</p>

U nastavku praktičnog dijela rada Trivy se koristi isključivo za skeniranje Docker slika frontend i backend aplikacije. Analizom se identificiraju sigurnosne ranjivosti različitih razina ozbiljnosti, uključujući LOW, MEDIUM, HIGH i CRITICAL, što omogućuje jasnu usporedbu sigurnosnog stanja kontejnerskih slika prije i nakon uvođenja namjernih ranjivosti. Na taj način Trivy predstavlja temeljni alat za procjenu sigurnosti kontejnerskih slika u okviru ovoga rada.

### 3.3.2. Kube-bench

U ovom dijelu praktičnog rada opisan je postupak instalacije i korištenja alata kube-bench, koji se koristi za provjeru sigurnosne konfiguracije Kubernetes klastera u skladu s preporukama CIS Kubernetes Benchmark smjernica. Kube-bench je alat otvorenog koda razvijen od strane tvrtke Aqua Security, a njegova glavna svrha je automatizirana provjera postavki Kubernetes klastera kako bi se utvrdilo koliko su one usklađene s preporučenim sigurnosnim praksama.
Prema službenoj dokumentaciji, kube-bench se može koristiti na više različitih načina, primjerice instalacijom binarnih datoteka, kompajliranjem iz izvornog koda ili pokretanjem unutar kontejnera. Odabir načina korištenja ovisi o vrsti Kubernetes okruženja i dostupnosti pristupa čvorovima klastera. U produkcijskim okruženjima često se koristi izravna instalacija na čvorove, dok su u razvojnim okruženjima dostupne jednostavnije metode.
S obzirom na to da se u ovom radu koristi Minikube kao lokalni Kubernetes klaster na operacijskom sustavu Windows, nije moguće koristiti metode koje zahtijevaju izravan pristup Linux čvorovima ili instalaciju binarnih datoteka na sam sustav klastera. Zbog toga je odabrano pokretanje kube-bench alata unutar samog Kubernetes klastera, što je ujedno i najjednostavniji te preporučeni način za ovakva okruženja.

Kube-bench se u ovom radu pokreće kao Kubernetes Job, što omogućuje izvođenje sigurnosnih provjera izravno u kontekstu aktivnog klastera bez dodatne instalacije alata na računalu domaćina. Ovakav pristup pojednostavljuje cijeli postupak i omogućuje ponovljivo izvođenje analize sigurnosti u različitim fazama rada.
Pokretanje alata provodi se primjenom unaprijed pripremljene YAML konfiguracijske datoteke koja je dostupna u službenom repozitoriju projekta. Analiza se započinje izvršavanjem naredbe:
_kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/v0.6.7/job.yaml_, nakon čega Kubernetes klaster automatski pokreće job koji izvršava sigurnosne provjere prema CIS Kubernetes Benchmark standardu koji odgovara verziji klastera.

<p align="center">
<img width="945" height="127" alt="image" src="https://github.com/user-attachments/assets/b2993f53-f4a7-4abb-be63-57ec710fdb8a" />
  <br>
  <em>Slika 19. Pokretanje alata kube-bench</em>
</p>

Status izvođenja kube-bench job-a može se provjeriti pomoću naredbe _kubectl get pods_. Nakon što se job završi, rezultati provedenih sigurnosnih provjera dostupni su u zapisima (logovima) job-a, koje je moguće dohvatiti pomoću naredbe _kubectl logs job/kube-bench_. Izlaz naredbe sadrži pregled svih provedenih kontrola, pri čemu su rezultati jasno označeni kao PASS, FAIL ili WARN, ovisno o tome zadovoljava li određena postavka preporučene sigurnosne zahtjeve.

U ovom radu kube-bench se koristi za analizu sigurnosne konfiguracije Kubernetes klastera prije i nakon uvođenja ranjivosti, čime se omogućuje usporedba sigurnosnog stanja klastera u različitim fazama. Iako se analiza provodi u razvojnome Minikube okruženju, rezultati kube-bench alata jasno prikazuju koje bi sigurnosne postavke bilo potrebno dodatno prilagoditi u stvarnom produkcijskom Kubernetes klasteru kako bi se postigla viša razina sigurnosti.

### 3.3.3. Kube-hunter

U ovom dijelu praktičnog rada opisano je korištenje alata kube-hunter, koji služi za otkrivanje sigurnosnih slabosti Kubernetes klastera iz perspektive potencijalnog napadača. Kube-hunter je alat otvorenog koda koji je razvila tvrtka Aqua Security, a njegova osnovna namjena je aktivno traženje konfiguracijskih propusta, izloženih servisa i mogućih vektora napada unutar Kubernetes okruženja.
Za razliku od alata Trivy i kube-bench, koji se prvenstveno bave analizom poznatih ranjivosti i provjerom usklađenosti konfiguracije sa sigurnosnim preporukama, kube-hunter pristupa sigurnosti na drugačiji način. On simulira stvarne napadačke scenarije i pokušava otkriti koje su komponente klastera dostupne ili slabo zaštićene, čime se dobiva dodatna razina uvida u sigurnost sustava iz ofenzivne perspektive.

U praktičnom dijelu rada kube-hunter nije pokretan kao lokalni CLI alat niti direktno putem Docker naredbe, već je korišten službeni Kubernetes Job način pokretanja, što je u skladu s preporučenim postupkom za analizu klastera iznutra. Ovaj pristup je posebno prikladan u okruženjima poput Minikube klastera koji se koristi u ovom radu, jer omogućuje alatu da se izvršava kao pod unutar samog klastera i da analizu provodi s realnim privilegijama koje ima jedan Kubernetes workload.

Pokretanje kube-huntera započinje primjenom službenog YAML manifesta pomoću naredbe _kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-hunter/main/job.yaml_. Ovom naredbom u klasteru se kreira Kubernetes Job pod nazivom kube-hunter, koji automatski preuzima službenu Docker sliku alata i započinje sigurnosno skeniranje klastera. Nakon uspješnog kreiranja posla, stanje izvršavanja provjerava se naredbom kubectl get pods, pri čemu je vidljivo da je kube-hunter pod pokrenut i nalazi se u stanju Running ili Completed, ovisno o fazi izvođenja analize.

<p align="center">
<img width="945" height="153" alt="image" src="https://github.com/user-attachments/assets/f412fad5-5ecd-4630-bced-7fa244291f7c" />
  <br>
  <em>Slika 20. Pokretanje alata kube-hunter</em>
</p>

U nastavku praktičnog dijela rada kube-hunter se koristi za procjenu izloženosti Kubernetes klastera potencijalnim napadima prije i nakon uvođenja namjernih ranjivosti. Dobiveni rezultati omogućuju usporedbu sigurnosnog stanja klastera u različitim fazama rada te analizu kako promjene u konfiguraciji klastera i aplikacije utječu na sigurnosni profil sustava iz perspektive napadača. Rezultati dobiveni pomoću kube-hunter alata nadopunjuju analize provedene alatima Trivy i kube-bench te zajedno pružaju cjelovit pregled sigurnosti Kubernetes okruženja.

## 3.4. Analiza sigurnosnog stanja prije uvođenja ranjivosti

### 3.4.1. Trivy

U okviru analize sigurnosnog stanja sustava prije uvođenja ranjivosti provedeno je skeniranje Docker slika backend i frontend aplikacije pomoću alata Trivy. Cilj ove analize bio je utvrditi postoje li poznate sigurnosne ranjivosti u osnovnom operacijskom sustavu Docker slika te u aplikacijskim ovisnostima prije bilo kakvih namjernih izmjena sustava.
Analiza backend aplikacije provedena je nad Docker slikom _krishna026/chat-app-backend-image:latest_, koja se temelji na Alpine Linux distribuciji (verzija 3.21.3) i sadrži Node.js aplikaciju zajedno s pripadajućim ovisnostima. Skeniranje je izvršeno naredbom _trivy image krishna026/chat-app-backend-image:latest_.

<p align="center">
<img width="945" height="657" alt="image" src="https://github.com/user-attachments/assets/226d218a-1414-4033-9b05-46800ee8e8ab" />
  <br>
  <em>Slika 21. Analiza backend aplikacije</em>
</p>

Rezultati skeniranja pokazali su da backend Docker slika sadrži ukupno 12 ranjivosti na razini operacijskog sustava slike, pri čemu je identificirano 5 ranjivosti niske (LOW) i 7 ranjivosti srednje (MEDIUM) razine ozbiljnosti. Ove ranjivosti uglavnom su povezane s osnovnim sistemskim paketima i bibliotekama, poput busybox i OpenSSL paketa. U ovoj razini analize nisu pronađene ranjivosti visoke (HIGH) ni kritične (CRITICAL) razine, što upućuje na relativno stabilno sigurnosno stanje osnovne operacijske slike.

<p align="center">
<img width="945" height="406" alt="image" src="https://github.com/user-attachments/assets/b29eeac3-3085-4c2d-b914-c75f345cd2b5" />
  <br>
  <em>Slika 22. Ranjivosti u aplikacijskim ovisnostima koje koristi backend aplikacija</em>
</p>

Osim sistemskih paketa, Trivy je identificirao i ranjivosti u aplikacijskim ovisnostima koje koristi backend aplikacija. Na toj razini pronađeno je ukupno 8 ranjivosti, uključujući 1 ranjivost niske (LOW), 6 ranjivosti visoke (HIGH) i 1 kritičnu (CRITICAL) ranjivost. Identificirani problemi odnose se na poznate sigurnosne propuste u Node.js paketima, uključujući mogućnosti uskraćivanja usluge, neadekvatne provjere ulaznih podataka i potencijalne injekcijske napade. Posebno se ističe kritična ranjivost u biblioteci mongoose, koja može predstavljati značajan sigurnosni rizik jer omogućuje zlouporabu aplikacijske logike.

Uz backend, provedeno je i skeniranje Docker slike frontend aplikacije pomoću naredbe _trivy image krishna026/chat-app-frontend-image:latest_. Analizirana frontend Docker slika također se temelji na Alpine Linux distribuciji te sadrži osnovne sistemske pakete i biblioteke potrebne za izvođenje frontend aplikacije.

<p align="center">
<img width="945" height="906" alt="image" src="https://github.com/user-attachments/assets/c42f12f5-a253-41f5-a100-272971a2de2a" />
  <br>
  <em>Slika 23. Analiza frontend aplikacije</em>
</p>

Rezultati skeniranja frontend Docker slike pokazali su prisutnost više sigurnosnih ranjivosti različitih razina ozbiljnosti. Identificirane ranjivosti većinom su povezane s osnovnim sistemskim paketima i bibliotekama operacijskog sustava, uključujući busybox, libpng, libxml2 i c-ares. Pronađene su ranjivosti niske (LOW), srednje (MEDIUM) i visoke (HIGH) razine ozbiljnosti, kao i dvije kritične (CRITICAL) ranjivost.

Kritične ranjivosti identificirane su u biblioteci libxml2, pri čemu se radi o poznatom sigurnosnom problemu koji može dovesti do uskraćivanja usluge (Denial of Service). Dodatno su pronađene i ranjivosti visoke razine ozbiljnosti u istoj biblioteci, dok ranjivosti u paketu libpng uključuju probleme poput prekoračenja međuspremnika (buffer overflow). Ranjivosti u paketu busybox uglavnom su povezane s mrežnim i arhivskim funkcionalnostima.

Važno je naglasiti da se kod frontend Docker slike većina identificiranih ranjivosti odnosi na sistemske biblioteke operacijskog sustava unutar Docker slike, a ne izravno na aplikacijsku logiku same frontend aplikacije. Također, za većinu pronađenih ranjivosti dostupne su zakrpane verzije paketa, što ukazuje da se radi o poznatim i dokumentiranim sigurnosnim problemima.

Na temelju dobivenih rezultata može se zaključiti da i backend i frontend Docker slike u početnom stanju sadrže određene sigurnosne nedostatke. Kod backend aplikacije naglasak je na ranjivostima aplikacijskih ovisnosti, dok se kod frontend aplikacije ranjivosti većinom odnose na osnovne sistemske biblioteke. Ovi rezultati predstavljaju referentno sigurnosno stanje (baseline) koje će se koristiti za usporedbu s analizom nakon uvođenja dodatnih ranjivosti u sustav.

### 3.4.2. Kube-bench

U sklopu analize sigurnosnog stanja sustava prije uvođenja ranjivosti provedena je provjera konfiguracije Kubernetes klastera pomoću alata kube-bench. Ovaj alat koristi se za provjeru koliko su postavke klastera usklađene s preporukama CIS Kubernetes Benchmark smjernica. Analiza je pokrenuta unutar samog Kubernetes klastera u obliku Kubernetes Job-a, a rezultati su dohvaćeni pomoću naredbe _kubectl logs job/kube-bench_. Dobiveni izlaz prikazuje rezultate provjera označene kao PASS, FAIL ili WARN, ovisno o tome zadovoljava li određena postavka preporučene sigurnosne zahtjeve.

Ukupni rezultati analize pokazali su da je 57 provjera uspješno zadovoljilo preporuke, dok je 14 provjera označeno kao FAIL, a 62 kao WARN. To znači da klaster u početnom stanju ima postavljen velik dio osnovnih sigurnosnih mjera, ali istovremeno sadrži i određene konfiguracijske nedostatke koji bi zahtijevali dodatnu pažnju i prilagodbu.

<p align="center">
<img width="380" height="217" alt="image" src="https://github.com/user-attachments/assets/746db78d-3a61-450d-aa89-151929886c7b" />
  <br>
  <em>Slika 24. Prikaz sažetaka analize</em>
</p>

U dijelu koji se odnosi na kontrolnu ravninu klastera zabilježeno je nekoliko FAIL stavki. One se uglavnom odnose na dozvole i vlasništvo nad pojedinim direktorijima i datotekama vezanim uz etcd i Kubernetes PKI. Također su uočene postavke API servera koje nisu u skladu s preporukama, posebno vezane uz izostanak konfiguracije audit logiranja. Parametri za zapisivanje i zadržavanje audit logova nisu postavljeni, što bi u produkcijskom okruženju moglo otežati praćenje sigurnosnih događaja.

Osim toga, pronađene su i FAIL stavke povezane s TLS konfiguracijom između API servera i kubeleta, gdje se prema preporukama savjetuje jasno definiranje certifikacijskog autoriteta. Također su prisutne preporuke vezane uz isključivanje opcija profiliranja, koje su u ovom slučaju omogućene, iako se u sigurnije konfiguriranim klasterima obično isključuju.

U dijelu analize radnih čvorova identificirane su FAIL stavke koje se odnose na dozvole pojedinih kubelet konfiguracijskih datoteka. Takve postavke mogu predstavljati sigurnosni rizik ako bi došlo do neovlaštenog pristupa čvoru, jer bi napadač u tom slučaju mogao mijenjati ponašanje kubeleta.

Velik broj WARN stavki odnosi se na preporuke koje zahtijevaju ručno podešavanje ili dodatne sigurnosne mehanizme, kao što su stroža RBAC pravila, ograničavanje privilegija servisnih računa, primjena Pod Security mehanizama i definiranje mrežnih politika. Ovakvi rezultati su očekivani u razvojnim okruženjima poput Minikube klastera, gdje je fokus više na jednostavnosti i funkcionalnosti nego na potpunom sigurnosnom "učvršćivanju" sustava.

Na temelju dobivenih rezultata može se zaključiti da Kubernetes klaster u početnom stanju pokazuje djelomičnu usklađenost s CIS Kubernetes Benchmark preporukama. Iako identificirane sigurnosne slabosti nisu neuobičajene za razvojno okruženje, one jasno ukazuju na područja koja bi u stvarnom produkcijskom sustavu zahtijevala dodatne sigurnosne mjere. Ovi rezultati služe kao referentno stanje (baseline) koje će se koristiti za usporedbu s analizom nakon uvođenja ranjivosti, kako bi se mogao procijeniti utjecaj namjernih nesigurnih promjena na sigurnosni profil Kubernetes klastera.

### 3.4.3. Kube-hunter

U sklopu analize sigurnosnog stanja sustava prije uvođenja ranjivosti provedeno je aktivno ispitivanje Kubernetes klastera pomoću alata kube-hunter. Za razliku od alata koji se temelje na analizi konfiguracijskih datoteka ili poznatih ranjivosti softverskih paketa, kube-hunter pristupa analizi iz perspektive potencijalnog napadača. Njegov cilj je ispitati koje su Kubernetes komponente mrežno dostupne te postoje li mogućnosti njihove zlouporabe. Analiza je pokrenuta unutar klastera kao Kubernetes Job, a rezultati su dohvaćeni pomoću naredbe kubectl logs job/kube-hunter.

Tijekom izvođenja skeniranja kube-hunter je identificirao nekoliko otvorenih Kubernetes servisa unutar klastera. Detektiran je Kubelet API servis na adresi 10.244.0.1 na portu 10250, kao i Kubernetes API Server na adresi 10.96.0.1 na portu 443. Iako je prisutnost ovih servisa normalna i nužna za ispravan rad Kubernetes klastera, njihova dostupnost može predstavljati sigurnosni rizik ako nisu pravilno zaštićeni odgovarajućim mehanizmima autentikacije i autorizacije.

Dodatnom analizom utvrđene su sigurnosne slabosti povezane s pristupom API serveru. Kube-hunter je uspio dohvatiti informaciju o verziji Kubernetes klastera putem API sučelja, što se smatra ranjivošću jer napadaču može olakšati planiranje napada temeljenih na poznatim slabostima određene verzije sustava. Osim toga, zabilježena je mogućnost pristupa API serveru korištenjem servisnog računa, odnosno service account tokena. U slučaju neadekvatno postavljenih RBAC pravila, ovakav pristup može omogućiti neovlaštenu interakciju s resursima klastera.

Osim ranjivosti vezanih uz mrežno dostupne servise, kube-hunter je identificirao i slabosti unutar samog poda u kojem se alat izvršavao. Utvrđeno je da pod ima omogućenu Linux sposobnost CAP_NET_RAW, što u slučaju kompromitacije omogućuje izvođenje različitih mrežnih napada prema drugim podovima na istom čvoru. Također je potvrđen pristup Kubernetes tajnama (Secrets) unutar poda, kao i mogućnost čitanja service account tokena. Ovakve ranjivosti predstavljaju ozbiljan sigurnosni problem jer omogućuju napadaču pristup vjerodajnicama i potencijalnu eskalaciju privilegija.

Rezultati kube-hunter analize pokazuju da Kubernetes klaster u početnom stanju otkriva određene informacije i mogućnosti koje bi u produkcijskom okruženju predstavljale značajan sigurnosni rizik. Iako se analiza provodi u razvojnome Minikube okruženju, pronađene ranjivosti jasno ilustriraju kako nedovoljno ograničen pristup servisima, servisnim računima i dozvolama unutar podova može omogućiti napadaču kretanje unutar klastera i pristup osjetljivim resursima.

Na temelju dobivenih rezultata može se zaključiti da kube-hunter uspješno identificira potencijalne vektore napada i sigurnosne slabosti iz perspektive napadača. Time se ova analiza učinkovito nadopunjuje s rezultatima dobivenima pomoću alata Trivy i kube-bench. Dobiveni nalazi predstavljaju referentno stanje sigurnosti klastera prije uvođenja ranjivosti te će poslužiti kao temelj za usporedbu s analizom nakon namjernih sigurnosnih kompromitacija.


## 3.5. Uvođenje ranjivosti u Kubernetes klaster

U ovom dijelu rada fokus je stavljen na namjerno uvođenje sigurnosnih ranjivosti unutar Kubernetes okruženja, s ciljem demonstracije pogrešnih konfiguracija. Takav pristup omogućuje jasniji uvid u posljedice loših sigurnosnih odluka te služi kao osnova za kasniju analizu i skeniranje ranjivosti pomoću sigurnosnih alata. Zadatak je zahtijevao namjerno pogrešno konfiguriranje određenih aspekata sustava, uključujući korištenje zastarjelih kontejnerskih slika, pokretanje kontejnera s povišenim privilegijama (ili kao root), izlaganje nepotrebnih servisa i portova te onemogućavanje ili pogrešnu konfiguraciju sigurnosnih politika kao što su RBAC i mrežne politike. Ove promjene su rezultirale u značajno povećanom broju ranjivosti u odnosu na originalnu implementaciju aplikacije Chatty, što nam omogućuje bolje razumijevanje kako pogrešne konfiguracije mogu ugroziti sigurnost Kubernetes klastera. U nastavku ćemo opisati svaku uvedenu ranjivost, uz primjere promjene.

Prvi korak uvođenja ranjivosti odnosio se na namjerno korištenje zastarjelih verzija kontejnerskih slika. U Dockerfile konfiguracijama za backend i frontend dio aplikacije, umjesto novijih i sigurnijih verzija, korištene su starije verzije _Node.js_ i _Nginx_ slika. Konkretno, _Node.js_ verzija 16 zamijenila je prethodno korištenu verziju 18-alpine, dok je za frontend produkcijsku fazu korištena zastarjela verzija _Nginx_ 1.16. U nastavku možemo vidjeti promjene u backend-u na slici 17, i frontend-a na slici 18.

<p align="center">
  <img src="https://github.com/user-attachments/assets/a08b3842-6d2e-4659-80d3-b6e93176672c" width="729" height="1000" alt="Slika 19"/>
  <br>
  <em>Slika 25. Uvođenje starijih verzija slika u backend/Dockerfile</em>
</p>

<p align="center">
  <img width="729" height="1000" alt="slika 18" src="https://github.com/user-attachments/assets/47fccf1f-06db-436a-b6db-623ffd1f4cf1" />
  <br>
  <em>Slika 26. Uvođenje starijih verzija slika u frontend/Dockerfile</em>
</p>




Takav pristup značajno povećava sigurnosni rizik jer starije verzije softvera sadrže poznate ranjivosti (CVE-ove) koje su u novijim izdanjima već „zakrpane“. Osim toga, korištenje _Debian_-baziranih slika umjesto minimalnih _alpine_ slika dodatno povećava površinu napada zbog većeg broja instaliranih paketa. Sličan pristup primijenjen je i kod baze podataka, gdje je _MongoDB_ slika namjerno zaključana na verziju 4.0, koja je znatno starija i sadrži poznate kritične sigurnosne propuste. Time je stvoren realističan scenarij aplikacije koja koristi zastarjeli softver, što je čest problem u dugotrajno održavanim sustavima. Prikaz promjene slike možemo vidjeti u nastavku.

<p align="center">
  <img src="https://github.com/user-attachments/assets/71418c7c-9717-4a01-806d-26b797436cc5" width="715" height="187" alt="Slika 19"/>
  <br>
  <em>Slika 27.Uvođenje starijih verzija slika za MongoDB</em>
</p>

Sljedeći korak bio je uvođenje ranjivosti kroz nesigurne _runtime_ konfiguracije. U Dockerfile-ovima je uklonjena praksa kreiranja korisnika s ograničenim privilegijama, čime su kontejneri ostavljeni da se izvršavaju kao root korisnik, što je prikazano u nastavku na slici 20. Takva konfiguracija predstavlja značajan sigurnosni rizik jer potencijalni napadač, u slučaju kompromitacije aplikacije, dobiva root pristup unutar kontejnera. Dodatno, u Kubernetes deployment _.yaml_ datotekama je definiran _securityContext_ s postavkom _runAsUser: 0_, čime se potvrđuje izvršavanje pod-ova s root privilegijama. Također su omogućene eskalacije privilegija, dopušten je upis u root filesystem te su dodijeljene sve Linux capabilities, bez ikakvog ograničavanja, što je prikazano na slici 21. Ovakva konfiguracija predstavlja primjer izrazito nesigurne prakse koja može dovesti do potpunog preuzimanja kontrole nad kontejnerom, a u određenim slučajevima i nad samim čvorom klastera.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c0c17b2a-6820-422d-9954-dab3d86cfb51" width="1009" height="772" alt="Slika 20"/>
  <br>
  <em>Slika 28. Uklonjena praksa kreiranja korisnika s ograničenim privilegijama</em>
</p>

<p align="center">
  <img width="709" height="732" alt="image_2025-12-19_11-32-32" src="https://github.com/user-attachments/assets/fd38b11c-3918-42bb-8b38-cb8daa4e3a1c" />
  <br>
  <em>Slika 29. Izvršavanje pod-a s root privilegijama, eskalacije privilegija, Linux capabilities</em>
</p>


Još jedna od namjerno uvedenih ranjivosti odnosi se i na izlaganje nepotrebnih portova. Backend dio aplikacije konfiguriran je tako da, uz standardni aplikacijski port, izlaže i dodatan debug port koji se koristi za _Node.js inspector_, prikazano u nastavku na slici 22. Takvi portovi nikada ne bi smjeli biti dostupni u produkcijskom okruženju jer mogu omogućiti neovlašteno „zavirivanje“ i debugiranje aplikacije te curenje osjetljivih informacija. Osim toga, u početnim konfiguracijama baze podataka korištene su slabe i lako pogodite vjerodajnice (korisničko ime i lozinka) koje su zapisane u otvorenom tekstu unutar _.yaml_ datoteka, u nastavku prikazano na slici 23. Izostavljanjem korištenja Kubernetes _secrets_ mehanizma dodatno naglašava sigurnosni propust i predstavlja čestu grešku u loše dizajniranim sustavima.

<p align="center">
  <img width="457" height="647" alt="image_2025-12-19_11-30-56" src="https://github.com/user-attachments/assets/dc472397-3c8d-4674-8445-db31fa2a0d95" />
  <br>
  <em>Slika 30. Dodani debug porto koji je izložen</em>
</p>



<p align="center">
  <img src="https://github.com/user-attachments/assets/e46494f1-68c6-4ea1-95f7-a846ac9ed227" width="298" height="92" alt="Slika 23"/>
  <br>
  <em>Slika 31. Korištenje lako pogodivih vjerodajnica</em>
</p>

Posljednji dio namjernog uvođenja ranjivosti odnosi se na sigurnosne politike klastera. Kreirane su _RBAC Role_ i _ClusterRole_ konfiguracije koje omogućuju pristup svim API grupama, resursima i akcijama, prikazano u nastavku na slici 24. Takav pristup u potpunosti krši princip najmanjih privilegija i omogućuje potpunu kontrolu nad namespace-om, odnosno cijelim klasterom. Uz _RBAC_, uvedene su i namjerno loše konfigurirane mrežne politike. Jedna od _NetworkPolicy_ konfiguracija dopušta sav ulazni i izlazni promet, čime se u potpunosti poništava svrha mrežne segmentacije, što možemo vidjeti u nastavku na slici 24. S druge strane, druga mrežna politika blokira sav promet prema određenim pod-ovima, što rezultira nefunkcionalnošću aplikacije. Oba primjera jasno demonstriraju kako pogrešno postavljene mrežne politike mogu ili potpuno ukloniti sigurnost ili onemogućiti rad aplikacije. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/5219cc96-41ef-49b5-bb20-e036945fa87b" width="1278" height="686" alt="Slika 24"/>
  <br>
  <em>Slika 32. Kreirane RBAC Role i ClusterRole konfiguracije</em>
</p>

<p align="center">
  <img width="692" height="858" alt="image_2025-12-19_11-31-26" src="https://github.com/user-attachments/assets/0d3c698b-5084-4ca3-b2ea-614e718a7500" />
  <br>
  <em>Slika 33. NetworkPolicy konfiguracije</em>
</p>


Dodatno, kreiran je namespace s oznakama koje omogućuju pokretanje privilegiranih pod-ova, čime su onemogućeni Pod Security standardi, prikazano u nastavku na slici 24. Takva konfiguracija služi kao primjer okruženja bez ikakvih sigurnosnih ograničenja na razini pod-ova. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/cf1068cb-82f5-4c4b-a0ae-7734ffeba68f" width="686" height="229" alt="Slika 26"/>
  <br>
  <em>Slika 34. Kreiran namespace za omogućavanje pokretanje privilegiranih podova</em>
</p>

Namjernim uvođenjem navedenih ranjivosti stvoren je kontrolirani, ali realistično nesiguran Kubernetes sustav. Time su ispunjeni svi zahtjevi zadatka, a dobivena konfiguracija predstavlja kvalitetnu osnovu za daljnje poglavlje rada u kojem se provodi analiza i skeniranje sigurnosnih propusta pomoću predstavljenih alata. Ovakav pristup omogućuje jasnu usporedbu između sigurnih i nesigurnih konfiguracija te naglašava važnost pravilnog dizajna i održavanja Kubernetes okruženja.

## 3.6. Analiza sigurnosnog stanja nakon uvođenja ranjivosti
### 3.6.1 Trivy

Usporedbom rezultata Trivy analize prije i nakon uvođenja ranjivosti vidljivo je značajno pogoršanje sigurnosnog stanja backend Docker slike, kako na razini operacijskog sustava tako i na razini aplikacijskih ovisnosti. Prije uvođenja ranjivosti backend aplikacija koristila je modernu Alpine Linux baznu sliku, kod koje je Trivy identificirao ograničen broj ranjivosti, uglavnom niske (LOW) i srednje (MEDIUM) razine ozbiljnosti. Na razini operacijskog sustava tada nisu pronađene ranjivosti visoke (HIGH) niti kritične (CRITICAL) razine, što upućuje na relativno dobro početno sigurnosno stanje Docker slike. 


<p align="
center">
  <img width="945" height="480" alt="image" src="https://github.com/user-attachments/assets/56d6f7d2-7967-4b6d-b604-272e865d23d8" />

  <br>
  <em>Slika 35. Analiza backend aplikacije nakon uvođenja ranjivosti</em>
</p>

Nakon uvođenja ranjivosti situacija se drastično mijenja. Backend aplikacija sada se temelji na zastarjeloj Debian 10.13 baznoj slici, što rezultira velikim brojem poznatih i dokumentiranih sigurnosnih propusta. Trivy je u ovom stanju identificirao ukupno 371 ranjivost visoke i kritične razine, od čega je 355 ranjivosti označeno kao HIGH, a 16 kao CRITICAL. Ovakav skok u broju i ozbiljnosti ranjivosti jasno pokazuje koliko izbor bazne Docker slike utječe na ukupnu sigurnost aplikacije.

Za razliku od početnog stanja, gdje su se sigurnosni problemi uglavnom odnosili na aplikacijske ovisnosti, nakon uvođenja ranjivosti najveći dio problema dolazi iz samog operacijskog sustava unutar kontejnera. Ranjivosti su pronađene u ključnim sistemskim paketima kao što su glibc, gcc, git, curl, imagemagick, libdb i e2fsprogs. Posebno su zabrinjavajuće kritične ranjivosti koje omogućuju udaljeno izvršavanje proizvoljnog koda (Remote Code Execution), jer takvi propusti mogu dovesti do potpune kompromitacije kontejnera.

Osim povećanja broja ranjivosti, promijenila se i njihova priroda. Dok su u početnoj analizi ranjivosti bile uglavnom ograničenog utjecaja, u ranjivoj verziji slike prisutan je velik broj ranjivosti povezanih s prekoračenjem međuspremnika, pogreškama u upravljanju memorijom, uskraćivanjem usluge te kriptografskim slabostima. Dodatni problem predstavlja činjenica da je dio ranjivosti označen statusima will_not_fix ili fix_deferred, što znači da za njih ne postoji dostupna zakrpa u korištenoj verziji operacijskog sustava.



<p align="
center">
  <img width="945" height="357" alt="image" src="https://github.com/user-attachments/assets/1df22645-9f36-4f9a-ac8b-96f896efefab" />
  <br>
  <em>Slika 36. Ranjiovosti u aplikacijskim ovisnostima koje koristi backend aplikacija nakon uvođenja ranjivosti</em>
</p>

Promjene su jasno vidljive i na razini aplikacijskih ovisnosti Node.js aplikacije. U početnom stanju Trivy je identificirao manji broj ranjivosti u paketima definiranim u package.json, uključujući jednu kritičnu ranjivost u biblioteci mongoose. Nakon uvođenja ranjivosti, Trivy je ponovno detektirao ukupno 7 ranjivosti u Node.js paketima, od čega je 6 visoke i 1 kritične razine. Kritična ranjivost u paketu mongoose ostaje prisutna i dodatno naglašava rizik od injekcijskih napada na aplikacijsku logiku.

Uz mongoose, u ranjivoj verziji aplikacije identificirane su i ranjivosti u paketima cloudinary, ip, jws, path-to-regexp i semver. Ove ranjivosti izravno utječu na sigurnost aplikacije tijekom izvođenja, jer se odnose na provjeru ulaznih podataka, obradu regularnih izraza, kriptografske potpise i upravljanje verzijama. Za razliku od sistemskih ranjivosti, većina ovih problema ima dostupne zakrpane verzije, što pokazuje da se dio sigurnosnih problema može relativno jednostavno ukloniti redovitim ažuriranjem ovisnosti.

Zaključno, usporedba jasno pokazuje da je nakon uvođenja ranjivosti došlo do kvalitativne i kvantitativne promjene sigurnosnog profila backend Docker slike. Dok je početno stanje predstavljalo relativno prihvatljivu razinu rizika za razvojno okruženje, stanje nakon uvođenja ranjivosti pokazuje ozbiljno narušenu sigurnost, s velikim brojem visoko rizičnih i kritičnih propusta. Ovi rezultati vrlo jasno demonstriraju kako zastarjele bazne slike i neodržavane ovisnosti mogu dramatično povećati napadnu površinu aplikacije, što Trivy uspješno detektira i kvantificira.

Usporedba rezultata Trivy analize za frontend Docker sliku prije i nakon uvođenja ranjivosti pokazuje sličan obrazac pogoršanja sigurnosnog stanja kao i kod backend aplikacije, iako se frontend aplikacija po svojoj prirodi smatra manje rizičnom jer ne obrađuje osjetljive podatke na serverskoj strani. Ipak, analiza jasno pokazuje da izbor bazne Docker slike i verzije operacijskog sustava ima presudan utjecaj na ukupni sigurnosni profil i frontend dijela sustava.

Prije uvođenja ranjivosti frontend aplikacija koristila je modernu i ažuriranu baznu Docker sliku, pri čemu je Trivy identificirao vrlo ograničen broj ranjivosti. Pronađeni sigurnosni problemi bili su uglavnom niske (LOW) i srednje (MEDIUM) razine ozbiljnosti, a ranjivosti visoke (HIGH) i kritične (CRITICAL) razine praktički nisu bile prisutne. Ranjivosti su se uglavnom odnosile na pojedine pomoćne biblioteke ili alate, bez ozbiljnog utjecaja na cjelokupnu sigurnost aplikacije. Takvo stanje može se smatrati prihvatljivim za razvojno i testno okruženje.



<p align="
center">
  <img width="945" height="399" alt="image" src="https://github.com/user-attachments/assets/afbb62a3-dee2-4685-b964-50d9eb1fb2e7" />
  <br>
  <em>Slika 37.  Analiza frontend aplikacije nakon uvođenja ranjivosti</em>
</p>
Nakon uvođenja ranjivosti situacija se značajno mijenja. Frontend Docker slika sada se temelji na zastarjeloj Debian 10 baznoj slici, što dovodi do pojave velikog broja poznatih i dokumentiranih ranjivosti na razini operacijskog sustava. Trivy je identificirao velik broj ranjivosti visoke (HIGH) i kritične (CRITICAL) razine, koje zahvaćaju ključne sistemske pakete poput glibc, libssl, libgnutls, liblz4, libtasn1, libdb, libfreetype, libtiff, openssl i systemd.

Posebno zabrinjava prisutnost više kritičnih ranjivosti koje omogućuju prekoračenje međuspremnika (buffer overflow), pogreške u upravljanju memorijom (use-after-free) te potencijalno udaljeno izvršavanje proizvoljnog koda. Takve ranjivosti, iako se nalaze u sistemskim bibliotekama, mogu biti iskorištene ako napadač pronađe način za interakciju s ranjivim komponentama unutar kontejnera. Time se frontend aplikacija, koja se često percipira kao manje rizična, pretvara u dodatnu napadnu površinu unutar Kubernetes okruženja.

U usporedbi s početnim stanjem, jasno je vidljivo da se nakon uvođenja ranjivosti sigurnosni problemi više ne odnose na same frontend aplikacijske pakete, već dominantno na operacijski sustav unutar Docker slike. Velik broj ranjivosti označen je statusima fixed, will_not_fix ili affected, što dodatno naglašava problem korištenja zastarjelih distribucija, jer za dio ranjivosti ne postoje dostupne zakrpe ili njihova primjena zahtijeva nadogradnju cijele baze sustava.

Za razliku od početne analize, gdje frontend Docker slika nije sadržavala kritične sigurnosne probleme, ranjiva verzija slike pokazuje znatno lošiji sigurnosni profil, usporediv s backend aplikacijom nakon uvođenja ranjivosti. Time se jasno potvrđuje da sigurnost frontend aplikacije ne ovisi samo o JavaScript kodu ili frameworku, već i o kvaliteti i ažurnosti osnovnog operacijskog sustava unutar kontejnera.

Zaključno, usporedba Trivy analize prije i nakon uvođenja ranjivosti za frontend aplikaciju pokazuje da je sigurnosno stanje značajno degradirano isključivo zbog promjene bazne Docker slike. Dok je početno stanje predstavljalo nisku razinu rizika, stanje nakon uvođenja ranjivosti sadrži velik broj visoko rizičnih i kritičnih propusta na sistemskoj razini. Ovi rezultati dodatno potvrđuju važnost korištenja modernih, minimalnih i redovito ažuriranih baznih Docker slika, čak i za frontend aplikacije, te pokazuju kako Trivy omogućuje jasnu i mjerljivu usporedbu sigurnosnog stanja prije i nakon namjernih sigurnosnih kompromitacija.

###  3.6.2. Kube-bench
U cilju procjene utjecaja namjerno uvedenih ranjivosti na sigurnosnu konfiguraciju Kubernetes klastera, provedena je kube-bench analiza prije i nakon uvođenja ranjivosti. Alat kube-bench provjerava usklađenost Kubernetes klastera s CIS (Center for Internet Security) Kubernetes Benchmarkom, pri čemu se fokusira isključivo na konfiguraciju klastera, kontrolne ravnine (control plane), čvorova (worker nodes) i sigurnosnih politika, a ne na sadržaj aplikacija ili kontejnerskih slika.

Usporedbom rezultata kube-bench analize prije i nakon uvođenja ranjivosti vidljivo je da nije došlo do nikakvih promjena u rezultatima skeniranja. Ukupan broj prolaznih (PASS), neuspješnih (FAIL) i upozoravajućih (WARN) provjera ostao je identičan u oba slučaja. U oba mjerenja zabilježeno je ukupno 57 provjera s oznakom PASS, 14 provjera s oznakom FAIL i 62 provjere s oznakom WARN, dok nije bilo informativnih (INFO) zapisa u završnom sažetku.

Na razini Control Plane Security Configuration, uključujući konfiguraciju API servera, controller managera i schedulera, rezultati su ostali nepromijenjeni. Isti problemi, poput nepostavljenih audit log parametara, omogućenog profilinga te nedostatka pojedinih sigurnosnih postavki (npr. --kubelet-certificate-authority), pojavljuju se u obje analize. Također, identične su i greške vezane uz dozvole i vlasništvo nad etcd direktorijima te Kubernetes PKI direktorijem.

Na razini Etcd Node Configuration, rezultati su u oba slučaja u potpunosti pozitivni, s prolaznim svim provjerama i bez zabilježenih sigurnosnih propusta. Ovo potvrđuje da konfiguracija etcd komponente nije bila zahvaćena uvođenjem aplikacijskih ranjivosti.

Analiza Worker Node Security Configuration također pokazuje identične rezultate prije i nakon uvođenja ranjivosti. Problemi poput neodgovarajućih dozvola kubelet servisnih datoteka i konfiguracijske datoteke kubeleta ostaju prisutni, dok su ostale provjere uspješno zadovoljene ili označene kao upozorenja koja zahtijevaju ručnu provjeru.

U dijelu koji se odnosi na Kubernetes Policies, uključujući RBAC, Pod Security Standards, Network Policies i Secrets Management, rezultati su u oba stanja u potpunosti isti. Velik broj upozorenja (WARN) ukazuje na to da klaster koristi zadane ili minimalno konfigurirane sigurnosne politike, što je uobičajeno za razvojno Minikube okruženje.

Neizmijenjeni rezultati kube-bench analize jasno pokazuju da uvođenje ranjivosti na razini aplikacije i Docker slike ne utječe na sigurnosnu konfiguraciju Kubernetes klastera. To je očekivano ponašanje jer kube-bench ne analizira aplikacijski sloj niti kontejnerske slike, već isključivo statičku konfiguraciju Kubernetes infrastrukture u odnosu na CIS sigurnosne smjernice.

Zaključno, kube-bench u ovom radu služi kao alat za procjenu bazne sigurnosne konfiguracije klastera, koja ostaje konstantna bez obzira na uvođenje ranjivosti u aplikacijama. Ovaj rezultat dodatno potvrđuje ispravnost odabira alata, jer jasno razdvaja sigurnosne probleme na razini infrastrukture (kube-bench) od onih na razini kontejnera i aplikacija (Trivy) te perspektive napadača unutar klastera (kube-hunter).

### 3.6.3. Kube-hunter
Usporedbom rezultata kube-hunter analize prije i nakon uvođenja ranjivosti vidljivo je da se sigurnosno stanje Kubernetes klastera nije bitno promijenilo u smislu vrste detektiranih ranjivosti, ali se njihova važnost i kontekst nakon uvođenja ranjivosti dodatno naglašavaju. U oba slučaja kube-hunter je identificirao iste ključne izložene komponente klastera i iste obrasce potencijalnog napada, što potvrđuje da se osnovna sigurnosna konfiguracija klastera nije mijenjala tijekom eksperimenta.

Prije uvođenja ranjivosti kube-hunter je detektirao otvorene Kubernetes servise, uključujući Kubelet API na portu 10250 te Kubernetes API Server na portu 443. Također su zabilježene ranjivosti poput otkrivanja verzije Kubernetes klastera (K8s Version Disclosure), mogućnosti pristupa API serveru korištenjem service account tokena te pristupa tajnama i tokenima unutar poda. Ovi nalazi su interpretirani kao potencijalni vektori napada koji bi u slučaju kompromitacije poda omogućili daljnje kretanje unutar klastera i eskalaciju privilegija.

Nakon uvođenja ranjivosti i ponovnog pokretanja kube-hunter analize dobiveni rezultati potvrđuju prisutnost istih sigurnosnih slabosti. Ponovno su identificirani otvoreni servisi Kubelet API i API Server, kao i ranjivost vezana uz otkrivanje verzije Kubernetes klastera putem API endpointa. Nadalje, kube-hunter je ponovno detektirao mogućnost pristupa API serveru korištenjem service account tokena, što u kombinaciji s nedovoljno restriktivnim RBAC pravilima može omogućiti neovlašteni pristup resursima klastera.

Na razini poda i dalje su prisutne ranjivosti koje omogućuju pristup tajnama i čitanje service account tokena iz datotečnog sustava poda. Također je potvrđeno da pod ima omogućenu Linux sposobnost CAP_NET_RAW, što u slučaju kompromitacije aplikacije omogućuje izvođenje mrežnih napada poput ARP trovanja ili IP spoofinga prema drugim podovima na istom čvoru. Ove ranjivosti predstavljaju klasičan primjer kako kompromitacija jedne aplikacije može poslužiti kao polazna točka za lateralno kretanje unutar klastera.

Ključna razlika između analize prije i nakon uvođenja ranjivosti nije u samim kube-hunter nalazima, već u njihovoj interpretaciji u kontekstu sigurnosnog stanja aplikacije. Prije uvođenja ranjivosti klaster je bio izložen potencijalnim vektorima napada, ali aplikacije koje su se izvodile unutar njega imale su relativno povoljan sigurnosni profil. Nakon uvođenja ranjivosti, kada aplikacije sadrže veliki broj visoko rizičnih i kritičnih propusta, ove kube-hunter ranjivosti postaju znatno opasnije jer napadač realno može iskoristiti aplikacijske propuste kako bi došao do kompromitiranog poda, a zatim iskoristiti postojeće slabosti klastera za daljnju eskalaciju napada.

Zaključno, kube-hunter analiza pokazuje da se površina napada Kubernetes klastera nije promijenila nakon uvođenja ranjivosti, ali se ukupni sigurnosni rizik značajno povećao zbog lošijeg sigurnosnog stanja aplikacija koje se unutar klastera izvode. Time se jasno demonstrira kako sigurnost Kubernetes okruženja ovisi o kombinaciji sigurne konfiguracije klastera i sigurnih aplikacija. Kube-hunter u tom kontekstu učinkovito nadopunjuje rezultate Trivy i kube-bench analiza, jer pokazuje kako postojeće konfiguracijske slabosti klastera mogu biti iskorištene tek kada napadač dobije početni pristup kroz ranjivu aplikaciju.


## 3.7. Jačanje sigurnosti Kubernetes klastera

Nakon namjernog uvođenja sigurnosnih ranjivosti opisanih u 3.5. poglavlju te skeniranja stanja, sljedeći korak rada bio je primjena najboljih sigurnosnih vježbi s ciljem mitigacije identificiranih rizika i jačanja sigurnosti Kubernetes klastera. Fokus ovog dijela rada bio je na uklanjanju pogrešnih konfiguracija i implementaciji preporučenih sigurnosnih mehanizama, uključujući ažuriranje kontejnerskih slika na ne-ranjive verzije, uvođenje potrebnih _RBAC_ pravila, implementaciju _NetworkPolicy_ konfiguracija za mrežnu segmentaciju te primjenu pod sigurnosnih administracija _(engl. Pod Security Admission - PSA)_ mehanizma za provođenje sigurnosnih standarda na razini pod-ova. Ovim pristupom omogućena je jasna usporedba između namjerno nesigurne i ojačane verzije sustava, čime se demonstrira kako pravilne konfiguracije značajno smanjuju površinu napada i ukupni sigurnosni rizik Kubernetes okruženja.

Prvi korak jačanja sigurnosti odnosio se na ažuriranje kontejnerskih slika na novije i sigurnije verzije. U Dockerfile konfiguracijama za backend i frontend dio aplikacije zamijenjene su zastarjele verzije _Node.js_ i _Nginx_ slika novijim _LTS_ izdanjima. Konkretno, _Node.js_ verzija 16 zamijenjena je verzijom 20, dok je za frontend produkcijsku fazu korištena novija stabilna verzija _Nginx_ 1.27. Ove promjene prikazane su u nastavku na slici xx za backend i slici XX za frontend.

<p align="center">
  <img width="643" height="987" alt="image_2025-12-19_12-04-40" src="https://github.com/user-attachments/assets/4f63d7a3-8473-4b52-8c2d-77d678c50dd4" />
  <br>
  <em>Slika 38. Ažuriranje starijih verzija slika u backend/Dockerfile</em>
</p>

<p align="center">
  <img width="703" height="1159" alt="image_2025-12-19_12-04-59" src="https://github.com/user-attachments/assets/7b64310f-9251-4fca-a218-a9fa1f59a845" />
  <br>
  <em>Slika 39. Ažuriranje starijih verzija slika u frontend/Dockerfile</em>
</p>

Ažuriranjem kontejnerskih slika uklonjen je velik broj poznatih sigurnosnih ranjivosti (CVE-ova) prisutnih u starijim verzijama softvera. Također, korištenje aktivno održavanih _LTS_ verzija osigurava redovita sigurnosna ažuriranja i dugoročnu podršku. Sličan pristup primijenjen je i na bazu podataka, gdje je _MongoDB_ slika ažurirana s verzije 4.0 na verziju 7.0, čime su uklonjeni poznati kritični sigurnosni propusti prisutni u starijem izdanju. Prikaz promjene _MongoDB_ slike prikazan je u nastavku na slici XX.

<p align="center">
  <img width="338" height="88" alt="image_2025-12-19_12-07-47" src="https://github.com/user-attachments/assets/52a4cc8e-d0a7-4462-9a3d-667ea3e740f7" />
  <br>
  <em>Slika 40. Ažuriranje stare verzije slike mongoDB</em>
</p>

Sljedeći korak odnosio se na implementaciju _RBAC_ mehanizma u skladu s principom najmanjih privilegija. Za svaki dio aplikacije (backend, frontend i MongoDB) definiran je zaseban _ServiceAccount_, čime je izbjegnuto korištenje defaultnog _ServiceAccount-a_ s potencijalno preširokim dozvolama (svaki dio je isti, tako da se neće svaki zasebno prikazivati). Backend aplikaciji dodijeljena je posebna _Role_ s minimalnim potrebnim ovlastima, konkretno dozvolom za čitanje Kubernetes _secret_ resursa potrebnih za dohvat _JWT_ tajne. Ovaj _Role_ je zatim povezana s backend _ServiceAccount-om_ pomoću _RoleBinding-a_. Frontend i MongoDB podovi nemaju dodijeljene dodatne _Role_ ili dozvole jer ne komuniciraju s Kubernetes _API-jem_, čime se dodatno smanjuje rizik od zloupotrebe u slučaju kompromitacije pojedinog pod-a. Ovakav _RBAC_ model značajno ograničava potencijalne posljedice napada i sprječava neovlašten pristup resursima unutar namespace-a. U nastavku je prikazan _RBAC_ konfiguracija na slici xx.

<p align="center">
  <img width="568" height="1402" alt="image_2025-12-19_12-11-43" src="https://github.com/user-attachments/assets/1e960316-53d6-4b5c-9acc-5a30f171a5cc" />
  <br>
  <em>Slika 41. Postavljanje RBAC konfiguracija</em>
</p>

U svrhu dodatne izolacije i kontrole mrežnog prometa implementirane su _NetworkPolicy_ konfiguracije. Prvo je definirana _default deny_ politika koja blokira sav ulazni i izlazni promet između pod-ova unutar namespace-a, čime je onemogućena implicitna komunikacija između servisa, kasnije prikazano na slici xx. Nakon toga su definirane eksplicitne dozvole za nužne mrežne tokove: promet s Ingress controllera prema frontend pod-ovima, komunikacija između frontend i backend servisa te komunikacija između backend servisa i MongoDB baze podataka. Što je prikazano u nastavku na slikama xx i xx.

<p align="center">
  <img width="494" height="1011" alt="image_2025-12-19_12-13-46" src="https://github.com/user-attachments/assets/042a98d5-c48f-41d6-aa90-27104db779f6" />
  <br>
  <em>Slika 42. Definirana default deny politika koja blokira sav ulazni i izlazni promet između pod-ova</em>
</p>

<p align="center">
  <img width="536" height="1408" alt="image_2025-12-19_12-13-57" src="https://github.com/user-attachments/assets/7f5ba46b-03bc-44ea-a5f4-835e93b0f64f" />
  <br>
  <em>Slika 43. Prikaz definiranih eksplicitnih dozvola za nužne mrežne tokove</em>
</p>

Na ovaj način postignuta je mikro segmentacija mreže unutar klastera, čime se sprječava kretanje napadača u slučaju kompromitacije jednog od servisa. _NetworkPolicy_ konfiguracije osiguravaju da svaki servis može komunicirati isključivo s onim komponentama koje su mu nužno potrebne za ispravan rad aplikacije.

Posljednji korak jačanja sigurnosti odnosio se na implementaciju _PSA_ mehanizma. Na razini _namespace-a_ postavljene su oznake koje nameću korištenje _restricted_ sigurnosnog profila. Time Kubernetes automatski provjerava i blokira pokretanje pod-ova koji ne zadovoljavaju stroge sigurnosne zahtjeve, poput zabrane izvršavanja kao root korisnik, onemogućavanja eskalacije privilegija, uklanjanja svih Linux capabilities te korištenja defaultnog _seccomp profila_.

<p align="center">
  <img width="701" height="343" alt="image_2025-12-19_12-17-23" src="https://github.com/user-attachments/assets/9364bb4a-2cb2-4daa-acd6-4b5a28ef6f3b" />
  <br>
  <em>Slika 44. Implementacija PSA mehanizma</em>
</p>

Kako bi se zadovoljili zahtjevi restricted profila, u deployment konfiguracijama za backend, frontend i MongoDB dodani su odgovarajući _securityContext_ parametri. Pod-ovi se izvršavaju kao ne-root korisnici s eksplicitno definiranim UID-ovima, onemogućene su privilegirane operacije, a pristup root filesystem-u je ograničen u mjeri u kojoj to funkcionalnost aplikacije dopušta, prikazano kasnije u nastavku na slici xx, u deploymentu su iste promjene tako da će se samo jedna prikazati. Ove mjere značajno smanjuju mogućnost eskalacije privilegija i potencijalnog kompromitiranja host sustava.

<p align="center">
  <img width="660" height="1100" alt="image_2025-12-19_12-19-26" src="https://github.com/user-attachments/assets/d4231bdd-f952-4a47-9bce-22e98a10aa26" />
  <br>
  <em>Slika 45. Postavljanje zahtjeva restricted profila</em>
</p>

Primjenom navedenih sigurnosnih mjera uspješno su ispunjeni svi zahtjevi zadatka koji se odnose na primjenu najboljih sigurnosnih vježbi u Kubernetes okruženju. Rezultirajuća konfiguracija predstavlja ojačanu i sigurnu verziju aplikacije Chatty, koja je znatno otpornija na poznate napade i pogrešne konfiguracije u odnosu na ranije predstavljenu ranjivu implementaciju. Ovakav pristup jasno demonstrira važnost pravilne konfiguracije Kubernetes resursa te pruža kvalitetnu osnovu za usporednu analizu sigurnih i nesigurnih sustava u nastavku rada.

## 3.8.  Analiza sigurnosnog stanja nakon jačanja sustava

###  3.8.1. Trivy
Prilikom uvođenja ranjivosti korištena je backend Docker slika temeljena na Debianu 10.13, pri čemu je alat Trivy identificirao ukupno 371 ranjivost, od čega 355 ranjivosti visoke (HIGH) i 16 kritičnih (CRITICAL). Velik dio identificiranih ranjivosti potječe iz zastarjelih sistemskih paketa i razvojnih alata, uključujući ozbiljne ranjivosti koje omogućuju udaljeno izvršavanje koda (RCE) i uskraćivanje usluge (DoS) u bibliotekama kao što su git, glibc i ImageMagick.

Nakon jačanja sigurnosti korištena je novija backend Docker slika temeljena na Debianu 12.12, čime je ukupan broj ranjivosti smanjen na 243, uz 236 ranjivosti visoke (HIGH) i 7 kritičnih (CRITICAL) ranjivosti. Vidljivo je značajno smanjenje ukupnog broja ranjivosti, posebno kritičnih, što potvrđuje pozitivan učinak korištenja ažurirane baze operacijskog sustava i novijih verzija paketa.

Iako i dalje postoje preostale ranjivosti visoke i kritične razine, one su u većini slučajeva povezane s kompleksnim sistemskim i aplikacijskim bibliotekama za koje u trenutku analize ne postoje dostupne zakrpe. U usporedbi s početnim stanjem, sigurnosni profil backend Docker slike je osjetno poboljšan, čime se smanjuje ukupna površina napada unutar Kubernetes klastera.
<p align="center">
  <img width="945" height="398" alt="image" src="https://github.com/user-attachments/assets/f7af6ef1-58e5-472e-a934-9fda30993d9b" />
  <br>
  <em>Slika 46. Analiza backend aplikacije nakon jačanja sustava</em>
</p>





Kod uvođenja ranjivosti frontend slike vidljivo je da je slika bazirana na Debianu 10 te sadrži veći broj HIGH/CRITICAL ranjivosti na razini OS paketa (npr. glibc/libc6/libc-bin, OpenSSL/libssl1.1, expat/libexpat1, freetype/libfreetype6, gnutls/libgnutls30 i sl.), pri čemu dio njih ostaje označen kao affected ili will_not_fix, što znači da za dio problema u toj kombinaciji paketa nema dostupne zakrpe kroz taj “track”. Nakon jačanja sigurnosti frontend slike skeniranjem (16.12.2025.) slika je prebačena na Debian 12.11 i iako i dalje postoje ranjivosti (ukupno 33; HIGH: 28, CRITICAL: 5), većina je vezana uz pakete koji imaju jasno naznačene “fixed” verzije (npr. glibc CVE-2025-4802, expat CVE-2023-52425, gnutls CVE-2025-32988/32990, icu CVE-2025-5222, libpng više CVE-ova, libxml2 CVE-2024-56171 i noviji), dok je manji dio i dalje affected/will_not_fix (npr. libaom3 i zlib1g), pa je ključna razlika u tome što je novija baza (Debian 12) aktualnija i u praksi “popravljivija” kroz dostupne updateove, dok je starija baza (Debian 10) imala više naslijeđenih ranjivosti i više stavki bez realne mogućnosti sanacije bez promjene slike.

<p align="center">
  <img width="945" height="536" alt="image" src="https://github.com/user-attachments/assets/b22bd900-f787-46b8-bf76-e23fe0cade4f" />
  <br>
  <em>Slika 47. Analiza frontend aplikacije nakon jačanja sustava</em>
</p>




### 3.8.2. Kube-bench
Nakon uvođenja ranjivosti kube-bench je pokazao da je klaster djelomično ispravno konfiguriran (57 PASS), ali da i dalje ima značajan broj odstupanja (14 FAIL i 62 WARN), pri čemu su najkritičniji FAIL-ovi bili vezani uz preširoke dozvole/krivo vlasništvo nad etcd data direktorijem (1.1.11, 1.1.12), krivo vlasništvo nad Kubernetes PKI direktorijem (1.1.19), nedostavljen/krivo postavljen kubelet CA prema API serveru (1.2.5), ostavljen uključen profiling na API serveru, controller manageru i scheduleru (1.2.15, 1.3.2, 1.4.1), nepostavljen audit logging (audit-log-path i rotacija/log limiti), te problemi s dozvolama kubelet servisa i/ili kubelet konfiguracije na worker nodeovima (4.1.1 i 4.1.9), dok je velik dio WARN-ova bio “manual hardening” (CNI i PKI permissioni, anonymous-auth, AlwaysPullImages/EventRateLimit, enkripcija secreta, jaki TLS cipheri, audit policy, RBAC i politike). Nakon jačanja sigurnosti (prema priloženim slikama) dio ranijih problema je uklonjen jer se više ne pojavljuju među FAIL-ovima (npr. raniji kubelet permission FAIL-ovi i produljenje service account tokena), ali i dalje ostaju ključni FAIL-ovi koji najviše ruše ocjenu: etcd data directory permissions/ownership (1.1.11, 1.1.12), PKI ownership (1.1.19), kubelet-certificate-authority prema apiserveru (1.2.5), još uvijek nedovoljno “zatvoren” apiserver (npr. insecure-port i zahtjevi oko PSP-a) te audit logging parametri i profiling postavke, a dodatno se vidi i FAIL na kubelet strani za protect-kernel-defaults; WARN-ovi su i dalje pretežno stavke koje traže ručnu doradu politika i sigurnosnih postavki (TLS cipheri, enkripcija, admission kontroleri, audit policy i RBAC minimizacija), što znači da je hardening popravio dio konfiguracijskih propusta, ali najvažniji kontrol-plane i audit/profiling zahtjevi još nisu u potpunosti zatvoreni.

<p align="center">
 <img width="945" height="397" alt="image" src="https://github.com/user-attachments/assets/c48ac1dc-2cea-49ba-82f2-fa1580d0f430" />
  <br>
  <em>Slika 48. Prikaz fail testova nakon jačanja sustava</em>
</p>
<p align="center">
<img width="945" height="538" alt="image" src="https://github.com/user-attachments/assets/a08236f8-2d32-4b23-ac7c-1c5b4c3069e9" />
  <br>
  <em>Slika 49. Prikaz fail testova nakon jačanja sustava</em>
</p>


### 3.8.3. Kube-hunter
U oba pokretanja kube-huntera (nakon uvođenja ranjivosti i nakon jačanja sigurnosti) rezultat je praktički isti: otkrivena su ista dva izložena servisa (Kubelet API na 10.244.0.1:10250 i API Server na 10.96.0.1:443) te isti skup ranjivosti, što znači da provedene mjere očito nisu promijenile ono što kube-hunter provjerava/vidi u ovom scenariju. U oba slučaja kube-hunter unutar vlastitog poda prijavljuje lokalne probleme “Read access to pod's service account token” (KHV050), “Access to pod's secrets” i “CAP_NET_RAW Enabled”, što su tipične stvari koje proizlaze iz činjenice da pod po defaultu dobiva service account token, montane Kubernetes secret-e te mrežne capabilityje (CAP_NET_RAW). Također, u oba slučaja na API serveru prijavljuje “K8s Version Disclosure” (KHV002) jer je moguće dobiti verziju klastera (npr. preko /version), te “Access to API using service account token” (KHV005) jer je API server dostupan i može se pokušati pristupiti koristeći token iz poda (stvarna ozbiljnost tu ovisi o RBAC pravilima, ali kube-hunter to svejedno prijavi kao potencijal). Zaključak usporedbe je da “jačanje sigurnosti” koje si proveo nije uklonilo (1) dostupnost API servera/Kubelet API-ja iz perspektive kube-hunter poda niti (2) činjenicu da pod ima token/secrete i CAP_NET_RAW, pa kube-hunter i dalje nalazi identične stavke kao i prije.

## 3.9. Skripta za automatsko pokretanje i skeniranje 
U ovom dijelu smo pokrivali točku opisa projekta s kojom je bilo potrebno pokrenuti alate korištene za skeniranje ranjivosti tako da analiziraju automatski naš klaster te daju neku vrstu izvješća. S obzirom da je točka navela da se skripte generiraju u jeziku python, u tom smo programskom jeziku i razvili skriptu za pokretanje alata. Skripta je razvijena na način da poziva neke osnovne biblioteke koje zatim koristi da pokrene sve potrebne alate te parsira njihove izlaze u jedno kompaktno HTML izvješće. Skriptu možemo vidjeti na sljedećim programskim kodovima.

<br>

```python
import subprocess
import os
import json
from datetime import datetime

BASE_DIR = os.path.dirname(os.path.abspath(__file__))
OUTPUT_DIR = os.path.join(BASE_DIR, "reports")
RAW_DIR = os.path.join(OUTPUT_DIR, "raw")
HTML_REPORT = os.path.join(OUTPUT_DIR, "k8s_vulnerability_report.html")

os.makedirs(RAW_DIR, exist_ok=True)

def run_command(command):
    print(f"--- Pokrećem: {' '.join(command)} ---")
    result = subprocess.run(command, capture_output=True)
    stdout_text = result.stdout.decode("utf-8", errors="ignore")
    stderr_text = result.stderr.decode("utf-8", errors="ignore")
    if result.returncode != 0:
        print(f"--- Greška: {stderr_text} ---")
        return None
    return stdout_text
```
<br>

Na ovom programskom kodu možemo vidjeti početak skripte koji importa sve potrebne biblioteke i postavlja puteve gdje će se generirati biblioteke izlaza od alata koji će se koristiti za skeniranje klastera. Također tu vidimo glavnu funkciju za pokretanje komandi u komandnoj liniji putem pythona. Taj dio koda koristi python modul subprocess za izvršavanje komandi koje mu se proslijede. Nakon toga imamo programske funkcije za pomoć pri parsiranju iz alata Trivy i kube-bench koje možemo vidjeti na sljedećem programskom kodu.
<br>

```python
# kube-bench parse
def parse_kube_bench_failures(json_text):
    data = json.loads(json_text)
    output = ""

    for control in data.get("Controls", []):
        for test in control.get("tests", []):
            for result in test.get("results", []):
                if result.get("status") == "FAIL":
                    output += (
                        f"ID: {result.get('test_number')}\n"
                        f"Severity: HIGH\n"
                        f"Description: {result.get('test_desc')}\n"
                        f"Remediation: {result.get('remediation')}\n"
                        f"{'-'*60}\n"
                    )

    return output
# trivy parse
def format_trivy(json_text):
    data = json.loads(json_text)
    output = ""
    for result in data.get("Results", []):
        target = result.get("Target")
        vulns = result.get("Vulnerabilities") or []
        filtered = [
            v for v in vulns
            if v.get("Status") not in ("fixed", "will_not_fix")
        ]
        if not filtered:
            continue

        output += f"\nImage: {target}\n"
        for v in filtered:
            output += (
                f" - {v.get('VulnerabilityID')} | {v.get('PkgName')} | "
                f"Severity: {v.get('Severity')} | Status: {v.get('Status')}\n"
            )

    return output
```
<br>

Ovdje vidimo programski kod koji služi za definiranje pomoćnih funkcija za pomoć pri parsiranju sirovih podataka koji izlaze u json formatu iz alata Trivy i kube-bench. Kao što vidimo prva funkcija traži sve FAIL-ove iz kube-bench alata te ih sve parsira u jedan veliki string koji sadrži sve failove koje su nađeni. Ovaj dio skripte osigurava da izlaz imamo u pregledom obliku kao što možemo vidjeti na sljedećoj slici.
<br>
<p align="center">
<img width="531" height="428" alt="image" src="https://github.com/user-attachments/assets/d7253fe8-9585-4a0e-9d6b-550fbd592353" />
<br>
<em>Slika 50. Prikaz parsiranog izlaza iz alata kube-bench</em>
</p>
Nakon njega slijedi parsiranje izlaza alata Trivy, ali s obzirom da je taj alat vraćao ogroman broj vunerabilities-a koji su bili statusa fixed ili will_not_fix koji su bili irelevantni za ono što mi smatramo ranjivostima zato ovaj parser služi da ukloni sve takve rezultate i samo ispiše one ostale koji nemaju taj status, odnosno zapravo jesu ranjivosti naše aplikacije. Vidimo naposljetku ispis ranjivosti kao na sljedećoj slici. <br>
<p align="center">
<img width="612" height="812" alt="image" src="https://github.com/user-attachments/assets/a7d6deb2-bf6d-42cf-a64b-f347f9cba01e" />
<br>
<em>Slika 51. Prikaz ranjivosti dobijenih parsiranjem izlaza iz alata Trivy</em>
</p>
Nakon toga slijedi dio skripte koji je bio odgovoran za pokretanje naredbi alata za generiranje podataka o ranjivostima naše aplikacije.
<br>
<br>

```python
if __name__ == "__main__":
    sections = []
    # kube-bench
    kb_cmd = [
        "docker", "run", "--rm",
        "-e", "KUBECONFIG=/root/.kube/config",
        "-v", os.path.join(os.path.expanduser("~"), ".kube") + ":/root/.kube",
        "aquasec/kube-bench",
        "--benchmark", "cis-1.23",
        "--json"
    ]
    kb_json = run_command(kb_cmd)
    if kb_json:
        with open(os.path.join(RAW_DIR, "kube-bench.json"), "w", encoding="utf-8") as f:
            f.write(kb_json)

        sections.append(
            ("kube-bench (FAIL findings)", parse_kube_bench_failures(kb_json))
        )
    # kube-hunter
    run_command([
        "kubectl", "apply", "-f",
        "https://raw.githubusercontent.com/aquasecurity/kube-hunter/main/job.yaml"
    ])
    run_command([
        "kubectl", "wait",
        "--for=condition=complete",
        "job/kube-hunter",
        "--timeout=120s"
    ])
    kh_text = run_command(["kubectl", "logs", "job/kube-hunter"])
    if kh_text:
        with open(os.path.join(RAW_DIR, "kube-hunter.txt"), "w", encoding="utf-8") as f:
            f.write(kh_text)
        sections.append(("kube-hunter", kh_text))

    # trivy backend i frontend
    for name, image in [
        ("trivy-backend", "krishna026/chat-app-backend-image:latest"),
        ("trivy-frontend", "krishna026/chat-app-frontend-image:latest")
    ]:
        trivy_cmd = [
            "docker", "run", "--rm",
            "-v", "/var/run/docker.sock:/var/run/docker.sock",
            "aquasec/trivy", "image",
            "--format", "json",
            image]
        trivy_json = run_command(trivy_cmd)
        if trivy_json:
            with open(
                os.path.join(RAW_DIR, f"{name}.json"),
                "w",
                encoding="utf-8"
            ) as f:
                f.write(trivy_json)
            sections.append((name, format_trivy(trivy_json)))
```
<br>

Kao što vidimo ovaj programski kod služi za slaganje parametara naredbi koji pokreću izvođenje alata za skeniranje. Kako vidimo najprije se pokreće alat kube bench koji poziva već postojeću sliku Docker koja mora biti predinstalirana na računalu korisnika da bi skripta ispravno radila. Ovaj način pokreće već opisano način pokretanja kube bench alata koji pokreće jedan Kubernetes job unutar kojeg se odrađuje analiza klastera. Na sličan način se pokreće i alat kube-hunter koji isto analiziranje radi na način da pokreće Kubernetes job i jedan kontejner u jednom pod-u koji traži klaster i radi analizu-odnosno napad na klaster. Ali prije toga skripta čeka da se taj job smatra gotovim da može pristupiti podacima analize. Zatim slijede komande za pokretanje Trivy alata. Također se pokreće docker kontejner koji provodi analizu. Na kraju se uz pomoć već objašnjene funkcije za parsiranje daje izlaz iz trivy alata u json obliku u sirovu datoteku. Ostaje nam jedino još prikazati izlaz skripte za kube-hunter alat koji možemo vidjeti na sljedećoj slici. <br>
<p align="center">
<img width="576" height="522" alt="image" src="https://github.com/user-attachments/assets/5216759b-6d2f-45fc-b2c1-a3a613e5cc2c" /> <br>
<em>Slika 52. Prikaz izlaza alata kube-hunter</em>
</p>
Kao što vidimo kube-hunter alat nam bez nekog posebnog parsiranja od strane naše skripte već daje izlaz koji možemo lako vidjeti koji dio naše aplikacije ima ranjivosti prema ovome alatu.<br>
Na kraju skripte još samo imamo generiranje sadržaja HTML izvješća za jednostavan pregled u bilo kojem pretraživaču. Možemo vidjeti na sljedećem programskom kodu.
<br>

```python
html = "<html><head><title>K8s Scan Report</title></head><body>"
    html += f"<h1>Kubernetes Vulnerability Report</h1>"
    html += f"<p>Generated: {datetime.now()}</p>"

    for title, content in sections:
        html += f"<h2>{title}</h2><pre>{content}</pre>"

    html += "</body></html>"

    with open(HTML_REPORT, "w", encoding="utf-8") as f:
        f.write(html)

    print(f"[--- Izvješća generirana u '{OUTPUT_DIR}' ---")
```
<br>
Kao što vidimo ovaj dio koda jednostavno stvara HTML datoteku ručno unutar skripte koja ima jednostavni naslov, datum kreiranja i izlaze sva tri alata korištena za skeniranje. Nakon pokretanja skripte naredbom python scanning_automatization.py unutar CMD-a i nakon završetka izvršavanja možemo vidjeti izlaz kao na sljedećoj slici.<br>

<p align="center">
<img width="945" height="274" alt="image" src="https://github.com/user-attachments/assets/cdc79abc-1160-4419-ad99-802b563d589e" />

<br>

<em>Slika 53. Prikaz izlaza nakon pokretanja skripte za automatsko skeniranje </em>
</p>


