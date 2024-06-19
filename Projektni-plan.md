# Projektni plan

## 1. Uvod i opis projekta

Cilj ovog projekta je izradi videoigru koja se temelji na piramidalnom zaslonu (tzv. Pepper's
Ghost) koji će stvarati dojam holograma u piramidi od pleksiglasa. Konkretno naša vizija je
izraditi klasičnu videoigru „Ludo“ koja će iskoristiti mogućnost piramidalnog zaslona tako da
svaki igrač vidi svoju perspektivu kao na ploči. S obzirom da će igra biti postavljena unutar FOI 2
zgrade, to će konkretno biti studenti. Dizajn će biti izrađen u steampunk stilu tj. Imati će taj
industrijski stil. Kontrole za bacanje kocke i pokretanja figura biti će omogućene preko mobilnog
uređaja

## 2. Ciljevi projekta i uvjeti prihvaćanja

### Detaljni ciljevi projekta
- **Razvoj video igre s tematikom steampunk-a**: Osigurati da igra koristi grafički stil i elemente koji evociraju industrijsko doba, ali su istovremeno moderni i privlačni.
- **Postizanje visokog standarda kvalitete u izgledu i zvuku igre**: Grafika i zvuk trebaju dodatno naglasiti steampunk atmosferu.
- **Osigurati glatko iskustvo igranja**: Igra mora biti optimizirana za rad na hardveru koji ne zahtijeva visoke performanse
- **Dostavljanje detaljne dokumentacije**: Dokumentacija mora olakšati razumijevanje, razvoj i održavanje igre.

### Kriteriji za prihvaćanje projekta
- **Funkcionalnost igre**: Igra mora biti potpuno funkcionalna te mora sadržavati steampunk tematiku.
- **Performanse igre**: Igra treba biti dovoljno funkcionalna da 4 igrača naizmjenice mogu igrati preko svojih mobilnih telefona.
- **Dokumentacija**: Dokumentacija treba biti detaljna, jasna i korisna za sve koji se bave razvojem, održavanjem ili korištenjem igre.

## 3. Radni paketi i terminski plan
### Radni paketi
Radni paketi koje planiramo su:
- **Izrada dokumentacije**: Dokumentacija će se izrađivati kontinuirano kroz cijelo trajanje projekta.
- **Izrada dizajna**: Dizajn igre uključuje stvaranje grafičkog i zvučnog stila igre.
- **Razvoj softvera**: Razvoj osnovnih objekata i sustava igre, programiranje kontrola i povezivanje osnovnih dijelova igre.
- **Dizajn grafike i animacije**: Stvaranje konačne grafike, animacija i zvučnih efekata za igru.
- **Testiranje igre**: Provjera funkcionalnosti igre, stabilnosti i korisničkog iskustva kroz kontinuirano testiranje.
- **Integracija**: Povezivanje svih dijelova igre u jednu cjelinu.
- **Isporuka**: Konačna isporuka igre

### Terminski plan
Planirani terminski plan za projekt je prikazan u sljedećem gantogramu: 
![output](https://github.com/AILab-FOI/PRRI-HoloGameP2024/assets/94994876/4ee879f5-d68b-4b1f-b944-a8083e631974)


## 4. Odgovornosti

### Članovi tima i njihove odgovornosti
- **Antonio Šalov**: Razvoj kontrolera
- **Noah Delić**: Izrada ploče i početni dizajn.
- **Luka Špoljarić**: Kretanje figura, mehanika, pravila igre i pisanje dokumentacija
- **Filip Levis**: izrada ploče, uređivanje kamera
- **Dorian Biškup**: Dizajn ploče
- **Lovro Babić**: Dizajn i izrada kocke
- **Aleks Florijan i Karlo Grabant**: OST(original soundtrack)
- **Filip Podhraški**: Lobby
- **Mateo Vujica**: Kretanje figura, mehanika i pravila igre i pisanje dokumentacija
- **Leonardno Crnčec**: Dokumentacija, itch.io stranicu


## 5. Rizici

### Rizici i kontingencijski planovi
- **Komunikacija**: Nedostatak komunikacije je bio problem, ali je poboljšan redovitim tjednim sastancima i ažuriranjima.
- **Problemi s kodiranjem**: Niti jedan član tima nije bio upoznat s Blenderom ili BGE-om, a online resursi su oskudni.
- **Nedostatak iskustva**: To je utjecalo na nesposobnost pridržavanja originalnog plana.
- **Termin plan**: Nije bio idealan zbog nedostatka iskustva, jer je planiran linearno dok je stvarni proces bio iterativan.

## Trenutno stanje projekta

### Napredak u razvoju

#### Razvoj softvera
Osnovna logika igre i funkcionalnost za 4 igrača su uspješno implementirani. Početna testiranja pokazuju da igra slijedi pravila "Čovječe ne ljuti se", ali postoji nekoliko bugova koje treba popraviti kako bi igra bila dosljedna.

#### Dizajn i grafika
Steampunk dizajn je dobro implementiran, iako neki elementi još mogu biti poboljšani kako bi se bolje uklopili u vremenski narativ. Grafika je intuitivna i estetski ugodna.

#### Integracija
Osnovna integracija komponenti igre je završena. Međutim, potrebna su dodatna testiranja i finalna integracija kako bi se osigurala besprijekorna funkcionalnost.

### Testiranje
Potrebno je dodatno testiranje kako bi se osigurala stabilnost i zadovoljstvo korisnika, posebno s holografskim prikazom.

### Dokumentacija
Dokumentacija nije bila dobro napravljena, postoji puno mjesta za napredak.

## Trenutno stanje igre

### Dizajn
Steampunk dizajn je dobro osmišljen, ali određeni elementi mogu se dodatno poboljšati kako bi se bolje uklopili u vremenski narativ. Kontrole su osmišljene za otvaranje na mobilnim uređajima, što je pozitivno, ali im nedostaje dizajn i trebale bi biti prilagođene.

### Problemi s igrom
- Igra ima nekoliko bugova koji trebaju biti ispravljeni i poboljšani.
- Signali koji se šalju s kontrolera ponekad su spori, vjerojatno zbog starih API-ja koji su korišteni. Potrebno je onemogućiti kontrole kada nije njihov red i dodati povratne poruke u slučaju greške ili neispravnog poteza.
- Tijekom igranja, igra ima nekoliko bugova koji se pojavljuju povremeno. Figurice određene boje koje su pojedene uvijek se vraćaju na prvo polje u startnoj poziciji (jedna preko druge). Nekada ulazak u kuću ne registrira ispravno, posebno kada treća figurica ulazi u kućicu, što sprječava pokretanje WIN stanja.
- Rotacija kocke je poremećena tijekom rada na serveru i kontrolerima, što također treba popraviti.
- Zvuk ne radi uvijek kako treba. Funkcionira kada se pokrene preko BGE-a, ali exe datoteka ne prepoznaje zvuk.

## Preporuke za završne korake

1. **Dovršavanje testiranja**: Fokusirati se na temeljito testiranje s većim brojem korisnika kako bi se prikupile sveobuhvatne povratne informacije. Osigurati da sve funkcionalnosti igre rade besprijekorno i brzo rješavati sve greške ili probleme.
2. **Završna integracija i implementacija**: Dovršiti konačnu integraciju svih komponenti. Osigurati da je igra spremna za implementaciju u zgradi FOI 2.
3. **Podrška nakon implementacije**: Planirati podršku nakon implementacije kako bi se riješili svi problemi koji se mogu pojaviti nakon pokretanja igre.

## Komunikacija
Tijekom projekta koristili smo WhatsApp i Discord za komunikaciju i koordinaciju. Timski sastanci su se odvijali za vrijeme laboratorijskih vježbi te po potrebi za vikend. Komunikacijski kanali omogućili su nam brzu razmjenu informacija i rješavanje problema.

## Zaključak
Projekt je na dobrom putu da ostvari svoje ciljeve. S nekoliko završnih koraka fokusiranih na testiranje, integraciju i povratne informacije korisnika, tim je dobro pozicioniran za isporuku funkcionalne igre "Čovječe ne ljuti se" u steampunk stilu s holografskim prikazom. Suradnja i jasna dokumentacija su bile ključne, a nastavak ovih praksi osigurat će uspješan završetak projekta.
