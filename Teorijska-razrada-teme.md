# Osnove Kubernetes-a

## Osnove i povijest platforme

Kubernetes je platforma za orkestraciju kontejnera koji se nalaze na raznim mjestima što fizički, što u mreži. Još je nazivan i K8s što je način zapisa gdje broj slova između prvog i zadnjeg slova je zapisan između upravo tih slova. Pušten je u svojoj trenutnoj formi 2014 od strane Google-a kao vlastiti softver. Kasnije održavanje i izdavanje preuzima CNCF, odnosno Cloud Native Computing Foundation. Važno je napomenuti da je Google u suradnji sa Linux fundacijom osnovao CNCF da bi predstavljao neovisno tijelo za održavanje proizvoda. Prije platforme koju danas znamo kao Kubernetes projekt je započeo svoj život u Google-u kao projekt nekolicine zaposlenika. Tada se projekt nazivao Borg i imao je sličnu strukturu kao i današnju ali jedna drastična razlika je da je originalni Borg bio pisan u C++ jeziku, dok je Kubernetes pisan u programskom jeziku Go. Iako Kubernetes i Borg tehnički nisu isti projekt, nego dva odvojena ipak je arhitektura i način rada samog Kubernetes-a baziran na Borg-u. („Kubernetes“, 2025). Važno je napomenuti da se inicijalni Borg razvio da radi orkestraciju ogromnog broja kontejnera u Google-ovoj infrastrukturi. S obzirom da je Kubernetes platforma bazirana na Borgu primjenjuje se ista logika. Naime Kubernetes se koristi kada imamo ogromnu količinu različitih mikroservisa i aplikacija koje se trebaju simultano pokretati na zasebnim kontejnerima. Naravno postoje i jednostavnije implementacije Kubernetes-a uz pomoć Docker kontejnera (npr. Minikube) koje će se prikazati kasnije u sklopu praktičnog dijela, međutim takve se implementacije najčešće koriste za neke jednostavne projekte koji se pokreću na vlastitom računalu. S obzirom da se Kubernetes najčešće koristi za orkestraciju veće količine kontejnera, gdje se mogu dostizati i brojke od 10-100 tisuća kontejnera implementacije poput one koje će biti prikazane u ovom radu ne primjenjuju se u nekim ozbiljnim okruženjima gdje se radi o većoj količini kontejnera. (Dua, 2024) 
Sada možemo prijeći na definiranje osnovnih koncepata unutar Kubernetes platforme.

## Osnovni koncepti i komponente

U ovom poglavlju ćemo pojasniti osnovne koncepte Kubernetes platforme, a više o tome kako oni funkcioniraju međusobno u poglavlju arhitekure same platforme. 
U svojoj osnovi Kubernetes predstavlja sustav koji spaja virtualna ili fizička računala i brine se o njihovoj organizaciji. Kao takav spaja računala u klastere i služi kao platforma za orkestraciju i raspored rada sa tim klasterima. Jedan klaster računala predstavlja skup računala spojenih u jednu funkcionalnu jedinicu. Dakle razna računala su spojena u jedan sustav te obavljaju neki posao unutar njega. Klasteri su obično spojeni jedni sa drugima uz pomoć brze lokalne internetske mreže da bi postigli bolje performanse. Kao što možemo pretpostaviti većina klastera koja se koristi se sastoji od istog hardvera i operacijskog sustava. Prema tome možemo zaključiti da svaka jedinka klastera može obavljati jednak posao te da se ono što želimo pokrenuti može pokrenuti na bilo kojem računalu unutar klastera. Jedno računalo spojeno u klaster se također naziva i čvor (eng. Node). Svaki se klaster sastoji od više čvorova, dok jedan od tih čvorova predstavlja glavni čvor, odnosno kontrolnu ravan (eng. Control Plane) koji upravlja tim klasterom. Osim toga u određenom klasteru se može nalaziti više radnih čvorova. Dakle klaster se može sastojati samo od kontrolnog čvora kojima se po potrebi dodaje više radnih čvorova ovisno o količini posla koju želimo obrađivati klasterom. Svaki čvor predstavlja jedno fizičko/virtualno računalo na koje se zatim raspoređuju poslovi. Također svaki sadržava kubelet i kube-proxy. Kubelet se koristi za usklađivanje čvora sa kontrolnom ravni klastera, a kube-proxy za komunikaciju sa mrežom (Kubernetes Components, 2025).  Na tim radnim čvorovima se obavlja pokretanje tzv. pod-ova. Pod predstavlja najnižu jedinicu izvršavanja u Kubernetes-u. Služi za pokretanje kontejnera te ih može biti jedan ili više po jednom pod-u. Na sljedećoj slici možemo vidjeti vizualizaciju komponenata Kubernetes-a. (Cluster Architecture, 2024).

![alt](url)




## Arhitektura Kubernetes-a

## Način rada i raspored kontejnera

## Prednosti i nedostaci korištenja Kubernetes-a

# Sigurnosni aspekt Kubernetes-a

Sigurnost je jedan od temeljnih aspekata Kubernetes arhitekture, čiji je cilj zaštititi klaster, podatke i aplikacije kroz višeslojni pristup. Kubernetes se temelji na cloud-native paradigmi, što znači da kombinira sigurnosne mehanizme na razinama infrastrukture, mreže i aplikacije. Osnovni koncepti uključuju autentifikaciju, autorizaciju, kontrolu mrežnog prometa, enkripciju podataka te nadzor aktivnosti unutar klastera (Kubernetes Documentation, 2024).

Kontrola pristupa Kubernetes API-ju predstavlja središnji element sigurnosti. API poslužitelj upravlja svim zahtjevima prema klasteru, pa je nužno koristiti TLS enkripciju za zaštitu komunikacije te omogućiti autentifikaciju putem certifikata, tokena ili vanjskih identitetskih servisa. Nakon autentifikacije slijedi autorizacija, kojom se provjerava ima li korisnik dopuštenje za određenu radnju. Ovi procesi zajedno sprječavaju neovlašteni pristup i manipulaciju resursima unutar klastera (Kubernetes Documentation, 2024).

Kubernetes implementira Role-Based Access Control (RBAC) kao glavni mehanizam za definiranje prava korisnika i servisa. RBAC omogućuje dodjelu uloga prema načelu najmanjih privilegija (least privilege principle), čime se minimizira rizik od eskalacije privilegija. Preporučene prakse uključuju izbjegavanje korištenja cluster-admin ovlasti, ograničavanje pristupa samo na potrebne namespace-ove i redovitu reviziju dodijeljenih prava (Kubernetes Documentation, 2024).

Dodatnu razinu sigurnosti osigurava sustav Pod Security Standards (PSS) i Pod Security Admission (PSA), koji definiraju tri razine izolacije podova: Privileged, Baseline i Restricted. Ove politike određuju što pojedini pod smije raditi — primjerice, zabranjuju pokretanje kontejnera s root privilegijama, pristup kernel funkcijama te korištenje nesigurnih volumena. Time se sprječava kompromitacija host sustava i neautorizirana komunikacija između kontejnera (Kubernetes Documentation, 2024).

Za zaštitu povjerljivih podataka koristi se Secret API, koji omogućuje sigurno pohranjivanje osjetljivih informacija poput lozinki, API ključeva i certifikata. Preporučuje se enkripcija tajni u etcd bazi te stroga kontrola pristupa pomoću RBAC-a. Osim toga, tajne se ne bi smjele pohranjivati u običnim YAML datotekama ili dijeliti putem repozitorija, već koristiti mehanizme enkripcije i kontrolirane distribucije (Kubernetes Documentation, 2024).

Sve navedene sigurnosne komponente zajedno čine integrirani okvir za zaštitu cloud-native okruženja. Kubernetes kroz ove mehanizme osigurava pouzdanost, otpornost i povjerljivost podataka, čime se značajno smanjuje rizik od sigurnosnih incidenata u dinamičnim i distribuiranim sustavima.
