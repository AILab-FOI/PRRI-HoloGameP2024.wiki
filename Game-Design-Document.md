# Holo LUDO

## Projektni tim
* Antonio Šalov
* Noah Delić
* Luka Špoljarić
* Filip Levis
* Dorian Biškup
* Lovro Babić
* Aleks Florijan
* Karlo Grabant
* Leonardno Crnčec
* Filip Podhraški
* Mateo Vujica

Varaždin, lipanj 2024.

## Sadržaj

# 1. Sažetak
 
Ovaj projekt u razvoju realizira modernu interpretaciju jedne klasične društvene igre Čovječe ne ljuti se, ali u steampunk stilu. Igra kombinira klasične elemente igre koji se koriste i kod prave igre i steampunk dizajn figurica i ploče na kojoj se igra. Osim toga, sami projekt je zamišljen da se igra na temelju iluzije zvane Pepper's ghost gdje se pomoću ekrana i prozirne piramide projekcira igra kao hologram u piramidi. Pošto je potrebno najmanje 2, a najviše 4 igrača, svaka strana piramide prikazuje jednu stranu ploče te tako svaki igrač s obzirom gdje stoji vidi drugačiju sliku, odnosno projekciju igre. Igra je namijenjena publici koja voli steampunk žanr te klasične društvene igre.

# 2. Igranje
Ovaj dio opisuje osnovne mehanike igre koje nose svoje ključne mehanizme da bi učinili igru zanimljivom. Samo igranje se svodi na kontroler koji može biti jedan običan smartphone uređaj. Pomoću njega igrač ima opciju odabira figurice koju želi pomaknuti i samo bacanje kocke. Nakon neke akcije igrača, odvija se akcija sukladna igračevim odabirom. 

Svaki igrač ima četiri figure u svojoj bazi. Igra počinje bacanjem kocke - figura se može izvaditi iz baze samo ako igrač baci 6. Igrači bacaju kocku i pomiču svoje figure za broj polja jednak broju na kocki. Ako figura stane na polje zauzeto protivničkom figurom, protivnička figura se vraća u bazu. Kada figura napravi cijeli krug po ploči, ulazi u kuću odgovarajuće boje. Pobjednik je prvi igrač koji sve svoje figure dovede u kuću.

## 2.1 Logika igre

* **Kretanje**\
Figurica se kreće po označenim poljima na ploči onoliko puta koliko iznosi bačeni broj

* **Biranje figurice** \
Igrač bira figuricu koju želi pomaknuti

* **Provjera pomaka** \
Provjerava se da li figurica može biti pomaknuta na određeno polje, odnosno da li nije polje zauzeto
Igraču se prilikom bacanja broja 6 dopušta pomak figurice iz starta i ponovno bacanje 
 
* **Jedenje druge figurice** \
Kada igračeva figurica dođe na polje gdje je figurica druge boje ona vraća na početnu poziciju figuricu koja se nalazila na tom polju

## 2.2 Sučelje
* **Glavno sučelje igre** \
Sučelje sadrži 4 kamere koje gledaju na ploču sa svake strane da se stvori hologram efekt unutar piramide gdje svaki igrač, ovisno gdje stoji vidi drugačiju perspektivu. Igrač vidi ploču i figurice u steampunk stilu te kocku u sredini.

* **Lobby** \
U ovom dijelu igre igrači se priključuju igri gdje upisuju svoje ime i spajaju se pomoću smartphone uređaja. U pozadini je steampunk grafika, a osim grafike prikazan je popis igrača koji će igrati igru.

* **Kontroler** \
Kontroler sadrži 4 gumba pomoću kojih se bira figurica i gumb za bacanje kocke. Ovisno koje je igrač boje, kontrole su iste boje kao igračeve figurice.

# 3. Vizuali
Vizualni stil igre je steampunk. Cilj vizuala je pobuditi igraču doživljaj da se nalazi u steampunk svijetu i da igra steampunk verziju Čovječe ne ljuti se. Svaka figurica ima svoj šešir u steampunk obliku, kao i ploča koja još više dočarava doživljaj. Također animirano je kretanje kocke i figurica.

# 4. Zvuk i glazba
Za ovu igru skladana je glazba u steampunk stilu da pobudi igraču ugođaj tokom igranja igre te da osim vizuala dublje uroni u steampunk svijet. Osim glazbe, igra sadrži sljedeće zvučne efekte: 
* Bacanje kocke
* Jedenje figurice
* Kretanje figurice 

# 5. Tehnički opis
U ovom dijelu opisana je tehnološka strana igre gdje spominjemo i analiziramo stroj igre koji je korišten za razvoj, strojnu opremu i ostale zahtjeve igre.

## 5.1 Stroj igre
Generalno stroj igre koji koristi ovaj projekt je veliki zaslon (u našem slučaju televizor) i prozirna piramida. Pomoću spomenute opreme kreira se Pepper's ghost iluzija u piramidi na način da se pomoću zaslona iznad piramide projekcira u nju i dobiva doživljaj da je igra zapravo hologram. 

Igra se vrti na računalu koje je spojeno na televizor te se kontrolira pomoću kontrolera na smartphoneu povezanog na hotspot računala.

Za realizaciju igre korišten je open-source UPBGE game engine koji je omogućio razvoj igre Čovječe ne ljuti se. Značajke ovog game enginea i interakcije pružile su mogućnost razvoja ove igre kao i dizajniranje ploče, figurica i ostalog.


