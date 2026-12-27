# Kybernetická kriminalita – zkušební okruhy 2026

1. [Kyberkriminalita, počítačový systém a kyberprostor](#1-úvod-do-kyberkriminality-pojem-počítačového-systému-a-znaky-kyberprostoru)
2. [Působnost práva a mezinárodní jurisdikce](#2-působnost-práva-a-mezinárodní-jurisdikce-v-kyberprostoru)
3. [Trestní odpovědnost a trestní právo hmotné](#3-základy-trestní-odpovědnosti-a-trestního-práva-hmotného)
4. [Důvěrnost, integrita a dostupnost dat](#4-trestné-činy-proti-důvěrnosti-integritě-a-dostupnosti-dat)
5. [Podvody, platební prostředky a kryptoaktiva](#5-majetková-a-hospodářská-kyberkriminalita--podvody-a-platební-prostředky)
6. [Ochrana dětí, kyberšikana a nenávistné projevy](#6-mravnostní-trestná-činnost-kyberšikana-a-hate-crime-v-síti)
7. [Soukromí, tajemství zpráv a osobní údaje](#7-trestné-činy-proti-soukromí-tajemství-zpráv-a-osobním-údajům)
8. [Vyšetřování, elektronické důkazy a e-Evidence](#8-vyšetřování-kyberkriminality-elektronické-důkazy-a-e-evidence)
9. [Kybernetická bezpečnost v ČR a EU – ZKB a NIS 2](#9-právní-úprava-kybernetické-bezpečnosti-v-čr-a-eu--zkb-a-nis-2)
10. [Odolnost finančního sektoru a digitálních produktů – DORA a CRA](#10-sektorová-regulace-kybernetické-bezpečnosti--dora-a-cra)
11. [Ochrana osobních údajů – GDPR](#11-obecné-nařízení-o-ochraně-osobních-údajů--gdpr)
12. [Autorské právo a nehmotné statky v IT](#12-autorské-právo-a-nehmotné-statky-v-it)
13. [Odpovědnost poskytovatelů, DSA a antispam](#13-odpovědnost-poskytovatelů-služeb-dsa-a-antispam)
14. [Regulace umělé inteligence – AI Act](#14-regulace-umělé-inteligence--eu-ai-act)

**Časté zkratky.** ČR znamená Česká republika, EU Evropská unie a IT informační technologie (*Information Technology*). Číslo předpisu zakončené zkratkou Sb. odkazuje na Sbírku zákonů.

**Jak rozebrat případ u zkoušky?** Nejprve popiš, kdo co udělal, jaké měl oprávnění a co se následně stalo. Potom najdi chráněný zájem a porovnej fakta s jednotlivými podmínkami právní normy. Pokud některý údaj chybí, vysvětli, jak by jeho doplnění změnilo závěr. U útoku na nemocnici se například samostatně řeší vina útočníka, zabezpečení nemocnice i ochrana údajů pacientů.

---

<div style="break-before: page; page-break-before: always;"></div>

## 1. Úvod do kyberkriminality, pojem počítačového systému a znaky kyberprostoru

### Jakou roli hraje počítač?

Kyberkriminalita zahrnuje trestné činy, při nichž má významnou roli výpočetní technika včetně programů a dat. Jednání lze rozdělit podle toho, jakou funkci systém při činu plní.

| Role | Co je podstatné | Příklad |
|---|---|---|
| Předmět útoku | Pachatel napadá systém, jeho funkce nebo data. | Znepřístupní nemocniční dokumentaci. |
| Prostředí | V digitálním prostoru probíhá protiprávní jednání. | Ve veřejné diskusi někdo podněcuje k násilí. |
| Nástroj | Technika umožní provést nebo rozšířit čin. | Falešný e-shop vybírá zálohy za neexistující zboží. |

**V užším pojetí** sem patří jednání závislá na existenci počítačů, například zásah do programu. **V širším pojetí** také tradiční delikty usnadněné technikou, například podvod. Role se překrývají, když pachatel ovládne účet a jeho prostřednictvím podvede kontakty majitele. Samotná krádež notebooku kvůli prodeji hardwaru je běžnou krádeží movité věci.

### Počítačový systém, data a software

Podle § 136a trestního zákoníku (TZ) může systém tvořit jediné zařízení i skupina propojených či přidružených zařízení. Alespoň jedno podle programu automaticky zpracovává data. Vymezení zahrnuje také data, která zařízení ukládá, zpracovává, vyhledává či přenáší pro svůj provoz, používání, ochranu a údržbu. Patří sem i chytrý telefon nebo průmyslová řídicí jednotka.

- **Hardware** je fyzická část. Disk je nosič, soubor je obsah. Smazáním souboru může vzniknout škoda i na dokonale funkčním disku.
- **Data** jsou strojově zpracovatelným vyjádřením skutečností, informací či pojmů. Číslo 38,5 získá význam až s kontextem, například jako teplota konkrétního pacienta.
- **Program** je soubor instrukcí určujících zpracování dat. Sám může mít podobu dat. Jeho kopírování se může dotknout autorského práva, jeho neoprávněná změna bezpečnosti systému.

### Architektura a vlastnosti kyberprostoru

Zákon o kybernetické bezpečnosti (ZKB) chápe kyberprostor jako digitální prostředí, v němž informace vznikají, zpracovávají se a vyměňují prostřednictvím informačních systémů, služeb a sítí elektronických komunikací. Zahrnuje i uzavřené podnikové sítě.

Fyzickou vrstvu tvoří zařízení a přenosové trasy. Logická vrstva zajišťuje adresaci, směrování a komunikaci pomocí protokolů. Nad ní fungují služby, účty a vztahy uživatelů. Jeden člověk může mít více účtů a jednu IP adresu (adresu podle protokolu *Internet Protocol*) může sdílet mnoho lidí. Při dokazování se musí tyto vrstvy propojit.

| Znak | Důsledek |
|---|---|
| Decentralizovanost | Samostatné sítě spolupracují bez jediného provozovatele celého internetu. Důkazy bývají u více subjektů. |
| Globálnost | Místo jednání, infrastruktura a poškozený mohou ležet ve třech státech. |
| Otevřenost | Společné protokoly umožňují vznik nových služeb. Oprávnění k přístupu určují pravidla konkrétní služby. |
| Interaktivita | Příjemce se může hned stát šiřitelem. Kopie mohou přetrvat po odstranění originálu. |

**Surface web** tvoří běžně indexované stránky. **Deep web** zahrnuje neindexovaný obsah, třeba internetové bankovnictví. **Dark web** je záměrně skrytá část dostupná zvláštními prostředky. Samotná neveřejnost obsahu nevypovídá o jeho zákonnosti.

---

<div style="break-before: page; page-break-before: always;"></div>

## 2. Působnost práva a mezinárodní jurisdikce v kyberprostoru

### Tři otázky přeshraničního případu

1. **Který stát smí věc upravit svým právem?** Hledá se vazba na území, osoby nebo chráněné zájmy.
2. **Který orgán smí rozhodnout?** V civilní věci se například určuje mezinárodní příslušnost soudu.
3. **Kde může stát použít donucení?** K provedení prohlídky na cizím území obvykle potřebuje spolupráci tamních orgánů.

Suverenita omezuje především výkon moci za hranicemi. Více států může mít současně důvod čin stíhat. Náhodný průchod paketů přes stát má jiný význam než jednání pachatele nebo vznik zákonem předvídaného následku na jeho území.

### Zásady trestní působnosti

Trestní zákoník (TZ) určuje, kdy se na čin použije české trestní právo.

| Princip | Rozhodující vazba | Jak ji vysvětlit |
|---|---|---|
| Teritorialita (§ 4 TZ) | Místo jednání nebo následku | Stačí i část jednání v ČR nebo zdejší porušení či ohrožení chráněného zájmu, včetně zamýšleného následku. |
| Registrace (§ 5) | Česká registrace plavidla či letadla | Uplatní se i mimo ČR. Registrace domény .cz má jiný význam. |
| Aktivní personalita (§ 6) | Pachatel | Český občan nebo osoba bez státní příslušnosti s trvalým pobytem v ČR jedná v cizině. |
| Pasivní personalita (§ 7 odst. 2) | Poškozený | U činu v cizině proti českému občanu či uvedenému apatridovi se řeší i trestnost v místě činu nebo místo mimo trestní pravomoc. |
| Ochrana | Zásadní zájem státu | U vyjmenovaných činů, například vyzvědačství, chrání stát své zájmy i proti jednání cizince v zahraničí. |
| Univerzalita | Povaha zvlášť závažného činu | Například genocidu lze za zákonných podmínek stíhat bez obvyklé územní či osobní vazby. |

U veřejného práva se uplatňuje **lex fori**, tedy právo rozhodujícího státu. Český trestní soud postupuje podle českých procesních pravidel a zkoumá působnost českého TZ. Cizí právo může mít význam například při ověřování oboustranné trestnosti.

V soukromém právu může český soud použít cizí hmotné právo. **Hraniční určovatel** je skutečnost, podle níž kolizní norma zvolí právní řád. U smluv podle Říma I se zkoumá volba práva, druh smlouvy a obvyklé bydliště příslušné strany. Obchodník zaměřující se na české spotřebitele je volbou práva nemůže připravit o závaznou ochranu, kterou by jinak měli. U deliktů podle Říma II je obecným východiskem místo přímé škody. Zásahy do soukromí a osobnostních práv jsou z jeho působnosti vyňaty. Příslušnost soudů v občanských a obchodních věcech v EU řeší zejména Brusel I bis.

### Proč je potřeba harmonizace?

Budapešťská úmluva spojuje společné vymezení trestných činů, procesní prostředky pro elektronické důkazy a mezinárodní spolupráci. Směrnice 2013/40/EU sbližuje postih útoků na informační systémy v členských státech. Směrnici stát převádí do svého práva, nařízení EU se použije přímo. Sbližování usnadňuje spolupráci zejména tam, kde oba státy musí jednání považovat za trestné.

**Příklad.** Pachatel ze zahraničí vyřadí objednávkový systém české nemocnice provozovaný v zahraničním cloudu. České působnosti nasvědčuje dopad na systém a službu v ČR. Získání záznamů od zahraničního poskytovatele je další, procesní otázka.

---

<div style="break-before: page; page-break-before: always;"></div>

## 3. Základy trestní odpovědnosti a trestního práva hmotného

Trestní zákoník (TZ) je základním předpisem trestního práva hmotného. Trestní právo hmotné určuje, co je trestné a jaké sankce lze uložit. Trestní řád (TŘ) upravuje postup při zjišťování viny a rozhodování. Čin se posuzuje podle zákona účinného v době spáchání, pozdější úprava se použije, je-li pro pachatele příznivější.

### Skutková podstata

Formálně musí jít o protiprávní čin, který zákon označuje za trestný a který naplňuje zákonné znaky. Materiální hledisko se projevuje **subsidiaritou trestní represe** (§ 12 odst. 2 TZ). Trestní odpovědnost se uplatní ve společensky škodlivých případech, kde nestačí odpovědnost podle jiného předpisu. Sama možnost civilní žaloby trestní odpovědnost nevylučuje.

| Znak | Otázka | Úmyslné smazání cizí databáze |
|---|---|---|
| Objekt | Jaký zájem právo chrání? | Integritu a dostupnost dat. |
| Objektivní stránka | Co pachatel udělal, co způsobil a jak spolu obojí souvisí? | Příkaz ke smazání vedl ke ztrátě záznamů. Zkoumá se i možnost nezávislé poruchy. |
| Subjekt | Kdo mohl čin spáchat? | U fyzické osoby se zkoumá věk a příčetnost, případně zvláštní postavení správce. |
| Subjektivní stránka | Jaký měl pachatel vztah k následku? | Chtěl data zničit, smířil se s tím, nebo chyboval? |

Jednáním může být i opomenutí tam, kde měl pachatel zvláštní povinnost konat. Výše škody, motiv nebo zvláštní účel se dokazují jako znak tehdy, když je příslušná skutková podstata vyžaduje. **Kvalifikovaná skutková podstata** přidává okolnost odůvodňující přísnější postih, například značnou škodu.

Trestní odpovědnost fyzické osoby začíná dovršením 15 let. U mladistvých do 18 let se navíc hodnotí rozumová a mravní vyspělost. Nepříčetnost znamená, že pro duševní poruchu v době činu člověk nemohl rozpoznat jeho protiprávnost nebo ovládat své jednání. Za podmínek zvláštního zákona lze čin přičíst i právnické osobě.

### Zavinění podle § 15 a § 16 TZ

| Forma | Vztah k možnému následku | Příklad při práci s produkční databází |
|---|---|---|
| Přímý úmysl | Chce ho způsobit. | Maže záznamy, aby firmě znemožnil provoz. |
| Nepřímý úmysl | Ví o možnosti a je s ní srozuměn. | Chce zakrýt vlastní činnost a smíří se i se zničením dalších dat. |
| Vědomá nedbalost | Ví o možnosti, ale bez přiměřeného důvodu spoléhá, že nenastane. | Spoléhá na údajnou automatickou ochranu, kterou neověřil. |
| Nevědomá nedbalost | Riziko si neuvědomil, ačkoli měl a mohl. | Přehlédl označení produkce, které měl podle školení i zkušeností zkontrolovat. |

**Hrubá nedbalost** vyjadřuje intenzitu nedbalosti. Přístup pachatele k náležité opatrnosti svědčí o zřejmé bezohlednosti vůči chráněným zájmům. Vysoká škoda sama tento závěr nedokazuje. Rozhodují i varování, kvalifikace, dostupné kontroly a okolnosti rozhodování. Nedbalost postačí pouze tam, kde to zákon výslovně stanoví.

### Stadia, sankce a protiprávnost

- **Příprava** vytváří podmínky pro zvlášť závažný zločin a je trestná jen při výslovném stanovení. **Pokus** je úmyslné jednání bezprostředně směřující k dokonání, které nenastalo. **Dokonání** vyžaduje naplnění všech znaků.
- **Přečiny** zahrnují všechny nedbalostní činy a úmyslné činy s horní hranicí odnětí svobody do pěti let včetně. Ostatní jsou zločiny, při horní hranici nejméně deset let jde u úmyslných činů o zvlášť závažné zločiny.
- **Tresty** zahrnují například odnětí svobody, peněžitý trest, zákaz činnosti či propadnutí věci. Soud zvažuje závažnost, osobu pachatele, náhradu škody i přitěžující okolnosti. **Ochranná opatření** sledují zejména ochranu společnosti, příkladem je zabrání věci nebo ochranné léčení.

| Okolnost | Podmínky a hranice |
|---|---|
| Krajní nouze (§ 28) | Přímo hrozící nebezpečí nelze za okolností odvrátit jinak. Způsobený následek musí být méně závažný a jednající nesmí mít povinnost nebezpečí snášet. |
| Nutná obrana (§ 29) | Odvrací přímo hrozící nebo trvající útok. Obrana nesmí být zcela zjevně nepřiměřená způsobu útoku. Pozdější odveta sem nespadá. |
| Svolení poškozeného (§ 30) | Oprávněná osoba může disponovat dotčeným zájmem a dává svobodný, určitý, vážný a srozumitelný souhlas, zpravidla předem či současně. |
| Přípustné riziko (§ 31) | Odborná činnost sleduje společensky prospěšný výsledek, jinak nedosažitelný, při dodržení zákonných mezí rizika. |
| Oprávněné použití zbraně (§ 32) | Musí odpovídat mezím stanoveným jiným právním předpisem. |

**Příklad.** Firma povolila bezpečnostní test výukové aplikace. Při posuzování zásahu do ostrého systému se zkoumá rozsah pověření, oprávnění toho, kdo jej vydal, a vztah testera k následku. Název pracovní pozice sám rozsah souhlasu neurčuje.

---

<div style="break-before: page; page-break-before: always;"></div>

## 4. Trestné činy proti důvěrnosti, integritě a dostupnosti dat

**Důvěrnost** znamená, že informace poznají jen oprávnění lidé. **Integrita** znamená zachování správnosti a úplnosti dat a ochranu před neoprávněnou změnou. **Dostupnost** znamená, že oprávněný uživatel může službu nebo data využít v potřebném okamžiku. U nemocničního záznamu těmto porušením odpovídá únik diagnózy, změna dávky léku a nemožnost záznam otevřít.

### Rozlišení § 230 až 232 trestního zákoníku (TZ)

| Ustanovení | Co musí být prokázáno | Kdy může být čin dokonán |
|---|---|---|
| § 230 odst. 1 – přístup | Překonání bezpečnostního opatření, díky kterému pachatel neoprávněně získá přístup k systému nebo části. | Už přístupem, i když pachatel nic nesmaže. |
| § 230 odst. 2 – zásah | Například neoprávněné užití, změna, zničení, potlačení či padělání dat nebo jiný zásah do softwaru či hardwaru. | Provedením zásahu. Překonání zabezpečení zde není podmínkou. |
| § 231 – nástroje a přístupové údaje | Zákonem popsané nakládání s prostředkem a konkrétní úmysl, aby byl použit k vymezenému činu podle § 182 odst. 1 písm. b), c) nebo § 230 odst. 1 či 2. | Již výrobou, nabízením, prodejem, opatřením nebo přechováváním při splnění dalších znaků. |
| § 232 – nedbalostní zásah | Hrubá nedbalost, porušení konkrétní povinnosti, zákonem popsaný zásah a příčinně spojená značná škoda na cizím majetku. | Až vznikem požadované škody, nejméně 1 milion Kč. |

U § 231 se rozlišuje prostředek vytvořený nebo přizpůsobený k neoprávněnému přístupu či zásahu a prostředek umožňující přístup, například heslo. U nástrojů s dvojím užitím záleží na účelu a okolnostech držení. Legitimní správa vlastní sítě se od přípravy trestné činnosti liší zejména oprávněním a úmyslem.

U § 232 může povinnost vyplývat ze zaměstnání, povolání, postavení, funkce, zákona či smlouvy. Jestliže správce přes opakovaná upozornění poruší závazný postup a zničí data, je nutné doložit také výši škody a spojení mezi porušením a ztrátou. Důležité je zjistit, co by se stalo při dodržení postupu.

### Malware a síťové útoky

| Pojem | Rozlišovací znak | Typický dopad |
|---|---|---|
| Virus | Připojuje se k hostitelskému souboru či programu a při jeho aktivaci se šíří. | Změny souborů. |
| Červ | Dokáže se samostatně šířit mezi systémy. | Rychlé rozšíření nákazy, přetížení. |
| Trojský kůň | Vydává se za užitečný či důvěryhodný program. | Skrytá nežádoucí funkce. |
| Ransomware | Vynucuje platbu znepřístupněním dat nebo hrozbou jejich zveřejnění. | Výpadek, únik, možné vydírání. |
| Spyware | Skrytě sbírá informace o uživateli. | Ztráta soukromí. |
| Keylogger | Zaznamenává stisky kláves. | Únik zpráv a přihlašovacích údajů. |
| Rootkit | Skrývá přítomnost či činnost škodlivých komponent. | Ztížené odhalení a obnova důvěry v systém. |

Kategorie se překrývají. Trojský kůň popisuje způsob, jak program působí na uživatele, zatímco spyware popisuje jeho funkci.

- **DoS** (*Denial of Service*, odepření služby) vyčerpá zdroje potřebné pro službu. **DDoS** (*Distributed Denial of Service*, distribuované odepření služby) zapojuje mnoho zdrojů současně, často síť ovládaných zařízení zvanou botnet. Výpadek může nastat i při zachování všech dat.
- **Sniffing** je zachycování síťového provozu. Oprávněná diagnostika a úmyslné porušení tajemství cizího přenosu se liší rozsahem oprávnění a povahou zachycených dat.
- **Man-in-the-Middle (MITM)** označuje prostředníka, přes kterého komunikují dvě strany v domnění, že komunikují přímo. Může obsah číst či měnit. Proto je vedle šifrování důležité ověřit identitu protistrany.

**Příklad.** Zaměstnanec se přihlásí vlastním účtem a úmyslně vymaže cizí zakázky mimo rozsah pracovního pověření. Pro § 230 odst. 1 chybí údaj o překonání ochrany. Odstavec 2 lze zvažovat přímo kvůli neoprávněnému smazání.

---

<div style="break-before: page; page-break-before: always;"></div>

## 5. Majetková a hospodářská kyberkriminalita – podvody a platební prostředky

### Podvod podle § 209 trestního zákoníku (TZ)

Pachatel úmyslně obohatí sebe nebo jiného tím, že někoho uvede v omyl, využije již existujícího omylu nebo zamlčí podstatné skutečnosti. Tím způsobí na cizím majetku škodu nikoli nepatrnou. Pro rozbor sleduj celý řetězec.

**Klamání → omyl → majetková dispozice → škoda a obohacení.** Účetní uvěří falešné zprávě o změně účtu dodavatele a odešle peníze. V omylu je účetní, škodu utrpí firma a peníze může získat třetí osoba. Zastaví-li banka včas převod, je třeba zkoumat pokus.

Podle **§ 120 TZ** může omyl vzniknout i zásahem do programu, technického vybavení, jinou operací v systému či využitím zásahu provedeného někým jiným. Příkladem je manipulace s údaji, podle kterých automat vyplácí peníze. Stále se musí doložit ostatní znaky podvodu včetně obohacení.

| Hranice škody podle § 138 TZ | Nejméně |
|---|---:|
| Nikoli nepatrná | 10 000 Kč |
| Nikoli malá | 50 000 Kč |
| Větší | 100 000 Kč |
| Značná | 1 000 000 Kč |
| Velkého rozsahu | 10 000 000 Kč |

### Typické online podvody

- **Phishing, smishing a vishing** využívají falešnou identitu v elektronické zprávě, SMS (*Short Message Service*, služba krátkých textových zpráv) či hovoru. Oběť může prozradit údaje nebo sama potvrdit platbu. Získání údajů a způsobení škody jsou odlišné okamžiky.
- **Falešný e-shop nebo inzerát** láká k platbě předem. Pro trestní posouzení je zásadní, zda prodávající už při přijetí peněz zamýšlel nedodat zboží. Pozdější platební potíže samy původní úmysl nedokazují.
- **Zálohový podvod** slibuje dědictví či odměnu po zaplacení poplatku. U romantického podvodu vyvolává důvěru předstíraný vztah, u investičního podvodu fiktivní výnosy.
- **Blagging** využívá smyšlenou záminku a předstíranou autoritu k získání informací. Podvodná změna fakturačních údajů zase využívá důvěru ve známý obchodní vztah.

### Platební prostředky a kryptoaktiva

§ 234 TZ chrání bezpečnost platebního styku již před vznikem finanční ztráty. Rozlišuj tři situace.

1. Pachatel bez souhlasu oprávněného uživatele opatří sobě či jinému, přijme, zpřístupní nebo drží **cizí platební prostředek**.
2. Obdobně nakládá s **padělaným nebo pozměněným prostředkem**. Padělek napodobuje pravý prostředek, pozměnění zasahuje do existujícího.
3. Prostředek padělá či pozmění s úmyslem použít jej jako pravý nebo platný, případně ho tak skutečně použije.

**Skimming** znamená kopírování údajů z magnetického proužku karty. Při rozboru odděl získání údajů, vytvoření kopie a výběr hotovosti. U digitálních údajů záleží na tom, zda v dané podobě skutečně plní funkci platebního prostředku.

Zákon zahrnuje i prostředky umožňující převod virtuálních aktiv používaných místo peněz. U kryptoměny odliš hodnotu samotnou, veřejnou adresu a prostředek umožňující převod autorizovat. Znalost veřejné adresy sama oprávnění k převodu nedává. Nařízení o trzích kryptoaktiv (MiCA, *Markets in Crypto-Assets Regulation*) upravuje zejména vydávání kryptoaktiv a poskytování souvisejících služeb. Trestní odpovědnost za vylákání investice se posuzuje podle konkrétního jednání.

---

<div style="break-before: page; page-break-before: always;"></div>

## 6. Mravnostní trestná činnost, kyberšikana a hate crime v síti

### Ochrana dětí

Dítětem je v trestním zákoníku (TZ) obecně osoba mladší 18 let. Některé skutkové podstaty stanoví užší věkovou hranici. U každé otázky proto určuj věk v době jednání a konkrétní činnost pachatele.

| Ustanovení | Co postihuje | Rozhodující rozdíl |
|---|---|---|
| § 192 | Přechovávání pornografického díla zobrazujícího dítě či osobu jevící se jako dítě, úmyslné získání přístupu přes technologie, výrobu a různé formy šíření. | Zahrnuje i vědomé získání přístupu bez trvalého uložení. Náhodné zobrazení samo neprokazuje úmysl. |
| § 193 | Přimění, zlákání, svedení či jiné zneužití dítěte k výrobě pornografického díla nebo kořistění z takové účasti. | Těžištěm je zapojení dítěte do výroby. Pachatel může působit i na dálku. |
| § 193b | Návrh setkání dítěti mladšímu 15 let s úmyslem spáchat zákonem předvídaný sexuálně motivovaný trestný čin. | Při daném úmyslu stačí návrh. Ke schůzce vůbec nemusí dojít. |

**Kybergrooming** je postupná manipulace, při níž pachatel získává důvěru dítěte a může ho izolovat od podpory okolí. Jde o popis chování. Pro § 193b se musí zvlášť prokázat návrh setkání, věk a účel.

**Sexting** je elektronické sdílení intimních textů nebo obrazových materiálů. Hodnotí se obsah, věk, dobrovolnost, způsob vzniku i další šíření. Intimní snímek nemusí naplnit znaky pornografického díla. Souhlas s odesláním jedné osobě nezahrnuje automaticky souhlas se zveřejněním. U materiálu splňujícího znaky dětské pornografie nelze jeho šíření ospravedlnit pouhým souhlasem dítěte.

### Kyberšikana, násilí a nenávist

Kyberšikana je cílené ubližování prostřednictvím technologií, zpravidla opakované a spojené s nerovnováhou sil. I jediný příspěvek může opakovaným sdílením vést k dlouhodobému ponižování. Právně se rozebírají konkrétní projevy.

- **Vydírání (§ 175)** vyžaduje nucení násilím, pohrůžkou násilí nebo jiné těžké újmy, aby člověk něco konal, opominul či strpěl. Příkladem je požadavek na zaplacení pod hrozbou zveřejnění intimního záznamu.
- **Nebezpečné vyhrožování (§ 353)** spočívá v hrozbě usmrcením, těžkou újmou na zdraví nebo jinou těžkou újmou způsobem způsobilým vyvolat důvodnou obavu. Posuzuje se kontext a vztah osob.
- **Nebezpečné pronásledování (§ 354)** vyžaduje dlouhodobost a způsobilost vzbudit důvodnou obavu o život či zdraví vlastní nebo blízkých. Projevem může být vytrvalé elektronické kontaktování nebo omezování běžného života.
- **Pomluva (§ 184)** vyžaduje nepravdivý údaj schopný značnou měrou poškodit vážnost člověka. Rozlišuj ověřitelné tvrzení o skutečnosti a hodnotící úsudek.
- **Nenávistná kriminalita** zahrnuje trestné činy s předsudečnou pohnutkou i samostatné projevy, například veřejné hanobení skupiny (§ 355) či podněcování k nenávisti nebo omezování práv (§ 356). Rozhoduje obsah, cílová skupina, pohnutka a případně veřejnost projevu. Veřejný příspěvek a soukromá zpráva mají odlišné publikum.

**Příklad.** Opakované zprávy bývalého partnera mohou naplnit pronásledování při splnění požadavku dlouhodobosti a důvodné obavy. Pokud navíc pod hrozbou zveřejnění fotografií vynucuje návrat do vztahu, přistupuje otázka vydírání. Skutečné zveřejnění se hodnotí samostatně.

---

<div style="break-before: page; page-break-before: always;"></div>

## 7. Trestné činy proti soukromí, tajemství zpráv a osobním údajům

Trestní zákoník (TZ) chrání soukromí i při přenosu zpráv, uchovávání dokumentů a nakládání s osobními údaji.

### Co bylo zasaženo a v jaké fázi?

| Situace | Ustanovení | Co dále zjišťovat |
|---|---|---|
| Někdo zachytí soukromý hovor během přenosu. | § 182 TZ | Šlo o úmyslné porušení tajemství chráněné komunikace? |
| Někdo přepošle cizí soukromý archiv. | § 183 TZ | Byl dokument uchováván v soukromí a jak s ním pachatel naložil? |
| Pracovník úřadu vynese osobní údaje ze spisu. | § 180 TZ | Odkud údaje pocházely a jakou vážnou újmu jednání způsobilo? |
| Někdo překoná zabezpečení schránky. | § 230 TZ | Jak získal přístup a co následně udělal s daty? |

**§ 182 – dopravované zprávy.** Ochrana zahrnuje text, hlas, obraz i jiné datové zprávy přiřaditelné příjemci a neveřejné přenosy do systému, z něj či uvnitř systému. Další varianta postihuje prozrazení či využití tajemství ze zprávy neurčené pachateli se zvláštním úmyslem způsobit škodu nebo získat neoprávněný prospěch. Přísnější postih může souviset s členstvím v organizované skupině, zvlášť závažným následkem nebo postavením úřední osoby. Zvláštní úprava platí pro zaměstnance provozovatelů komunikačních služeb či systémů a další osoby vykonávající komunikační činnosti, které zneužijí přístup ke komunikaci.

**§ 183 – uložené dokumenty.** Chrání tajemství soukromě uchovávaných písemností, fotografií, filmů, záznamů a dat. Zákon vyžaduje zveřejnění, zpřístupnění třetí osobě či jiné použití. Při pouhém zjištění, že někdo otevřel složku, proto chybí informace o dalším nakládání. Zpřístupnění jediné další osobě může stačit.

**§ 180 – osobní údaje.** Obě základní varianty vyžadují vážnou újmu na právech nebo oprávněných zájmech dotčeného člověka a připouštějí i nedbalost.

1. U údajů shromážděných v souvislosti s výkonem veřejné moci může jít i o neoprávněné přisvojení nebo jiné zpracování.
2. U údajů získaných v zaměstnání, povolání či funkci se zkoumá porušení státem uložené nebo uznané mlčenlivosti neoprávněným zveřejněním, sdělením či zpřístupněním třetímu. Příkladem je vyzrazení diagnózy zdravotníkem.

Vážnou újmu může představovat konkrétní závažný zásah do rodinného či pracovního života. Porušení pravidel obecného nařízení o ochraně osobních údajů (GDPR, *General Data Protection Regulation*) může nastat i bez takového následku.

### Ústavní a civilní ochrana

Čl. 7 Listiny základních práv a svobod zaručuje nedotknutelnost osoby a soukromí. Čl. 10 chrání důstojnost, čest, pověst, jméno, soukromý a rodinný život i člověka před neoprávněným nakládáním s údaji. Čl. 13 chrání tajemství písemností, záznamů a komunikace.

Občanský zákoník (OZ) v § 81 a násl. umožňuje požadovat ukončení zásahu a odstranění následků, například stažení fotografie. Podle okolností přichází v úvahu omluva a peněžité zadostiučinění. Zachycení podoby a její šíření jsou samostatné úkony. I zákonná výjimka pro zpravodajství nebo ochranu práv má hranici v přiměřenosti použití.

**Příklad.** Adresát e-mailu získal zprávu oprávněně. Zveřejní-li její intimní obsah na veřejném profilu, posuzuje se následné užití, rozsah souhlasu a ochrana soukromí. Samotné řádné doručení adresátovi nepředstavuje odposlech.

---

<div style="break-before: page; page-break-before: always;"></div>

## 8. Vyšetřování kyberkriminality, elektronické důkazy a e-Evidence

### Od digitální stopy k důkazu

Digitální stopou může být obsah zprávy, záznam přihlášení, čas změny souboru, údaj o platbě nebo stav operační paměti. Její informační obsah je nehmotný a snadno kopírovatelný. Původní záznam přitom může rychle zmizet přepsáním logu, vypnutím zařízení nebo uplynutím doby uchování u poskytovatele.

1. **Určit zdroj a pomíjivost.** Paměť může zmizet vypnutím, logy rotací. Proto se včas řeší uchování konkrétních dat a právní titul k jejich získání.
2. **Zachovat kontext.** Eviduje se původ, čas včetně pásma, osoba provádějící úkon, způsob získání a následná předání. U zprávy má význam i hlavička a okolní konverzace.
3. **Zajistit integritu.** Pro analýzu se používá pracovní kopie. Porovnání kontrolních otisků pomáhá prokázat shodu s okamžikem zajištění. Pravdivost původního obsahu nebo totožnost autora musí doložit další důkazy.
4. **Ověřit závěr z více zdrojů.** Čas přihlášení se porovná s přidělením IP adresy, údaji zařízení, použitím účtu a finančními toky. Sdílená síť, převzatý účet i nepřesné hodiny mohou výklad změnit.

### Průběh trestního řízení

Trestní řád (TŘ) upravuje postup při vyšetřování i rozhodování soudu. Orgány činnými v trestním řízení (OČTŘ) jsou policejní orgán, státní zástupce a soud. Platí presumpce neviny, právo na obhajobu, požadavek přiměřenosti zásahu a povinnost zjišťovat i okolnosti ve prospěch obviněného.

| Fáze | Účel a výsledek |
|---|---|
| Prověřování | Policie ověřuje podezření, přijímá vysvětlení, zajišťuje stopy a vyžaduje odborné posouzení. Věc může být odložena nebo předána jinému orgánu. |
| Zahájení stíhání (§ 160 TŘ) | Zjištěné skutečnosti nasvědčují trestnému činu a dostatečně odůvodňují závěr, že jej spáchala určitá osoba. Usnesení vymezí skutek i právní kvalifikaci. Obviněný může využít procesní práva včetně obhájce a stížnosti. |
| Vyšetřování | Policie pod dozorem státního zástupce doplňuje důkazy. Přichází v úvahu zastavení, odklon, dohoda o vině a trestu nebo obžaloba podaná státním zástupcem. |
| Řízení před soudem | Soud přezkoumá obžalobu, případně ji předběžně projedná. V hlavním líčení provádí a hodnotí důkazy a rozhoduje o vině, trestu a případně náhradě škody. |
| Přezkum a výkon | Stížnost směřuje proti přípustným usnesením, odvolání proti rozsudku první instance, odpor proti trestnímu příkazu. Mimořádnými prostředky jsou dovolání, obnova řízení a stížnost pro porušení zákona. Vykonatelné rozhodnutí se následně realizuje. |

### Jak se získávají data

Vydání věci (§ 78 TŘ) a odnětí věci (§ 79) mohou zajistit zařízení. Příkaz k uchování dat (§ 7b) chrání vymezená data před změnou či ztrátou. Pro získání jejich obsahu je nutné samostatné oprávnění.

- **Odposlech a záznam telekomunikačního provozu (§ 88)** zachycuje obsah probíhající komunikace. Zákon omezuje okruh trestných činů, vyžaduje očekávaný důkazní přínos a obtížnou dosažitelnost účelu jinak. V přípravném řízení jej standardně nařizuje soudce na návrh státního zástupce. Příkaz musí být odůvodněný a časově omezený.
- **Údaje o provozu (§ 88a)** pomáhají zjistit například kdo, kdy a s kým komunikoval. Podléhají vlastnímu režimu přístupu.
- **Sledování osob a věcí (§ 158d)** je utajované získávání poznatků. Pro pořizování záznamů se zásadně vyžaduje písemné povolení státního zástupce. Zásahy například do nedotknutelnosti obydlí nebo obsahu soukromě uchovávaných záznamů vyžadují předchozí povolení soudce.

### Přeshraniční elektronické důkazy

Nařízení o elektronických důkazech (*e-Evidence*, EU 2023/1543) se obecně použije od **18. srpna 2026**. Umožňuje za stanovených podmínek oslovit přímo určenou provozovnu nebo právního zástupce poskytovatele v jiném zúčastněném členském státě. Týká se již uložených dat. Příkaz je rozhodnutí orgánu, adresátovi se předává formou osvědčení.

- **EPOC** (*European Production Order Certificate*) je osvědčení o evropském vydávacím příkazu.
- **EPOC-PR** (*European Preservation Order Certificate*) je osvědčení o evropském uchovávacím příkazu.

| Nástroj | Co musí adresát udělat | Lhůta |
|---|---|---|
| Evropský uchovávací příkaz (EPOC-PR) | Bezodkladně zajistit určená data proti smazání, aby bylo možné vyžádat jejich vydání. | Zpravidla 60 dnů, možné prodloužení o 30 dnů. Při potvrzení navazující žádosti uchování pokračuje do vyřízení. |
| Evropský vydávací příkaz (EPOC) | Zajistit a předat vymezené údaje. | Standardně do 10 dnů, v naléhavé situaci do 8 hodin od přijetí osvědčení. |

Rozlišují se údaje o účastníkovi, údaje potřebné výhradně k identifikaci uživatele, další provozní údaje a obsah. Pro poslední dvě skupiny platí přísnější podmínky, zejména soudní kontrola a omezení podle závažnosti či druhu činu. V určených případech se vyrozumívá i vykonávající stát, který může uplatnit důvody odmítnutí. Naléhavost může vyplývat z bezprostředního ohrožení života. Za nesplnění povinností mají být dostupné sankce až do 2 % celosvětového ročního obratu poskytovatele.

### Kdo řeší kterou část případu

- **Policie ČR**, včetně krajských útvarů a Národní centrály proti terorismu, extremismu a kybernetické kriminalitě (NCTEKK), objasňuje činy a zajišťuje důkazy.
- **Národní úřad pro kybernetickou a informační bezpečnost (NÚKIB)** vykonává dohled v kybernetické bezpečnosti. Jeho vládní tým **GovCERT.CZ** technicky koordinuje řešení incidentů. Národní tým **CSIRT.CZ** provozuje sdružení CZ.NIC, správce české domény .cz. Tým přijímá mimo jiné hlášení od poskytovatelů v nižším režimu.
- **CERT** (*Computer Emergency Response Team*) a **CSIRT** (*Computer Security Incident Response Team*) jsou označení týmů pro řešení bezpečnostních incidentů. V názvu GovCERT znamená *Gov* vládní (*Government*).
- **Europol a jeho Evropské centrum pro boj proti kyberkriminalitě (EC3, European Cybercrime Centre)** podporují policejní analýzu a koordinaci přeshraničních operací. **Eurojust** propojuje justiční orgány, pomáhá řešit souběžná řízení a společné vyšetřovací týmy.
- **Síť 24/7 Budapešťské úmluvy** umožňuje rychle kontaktovat zahraniční protějšek, například kvůli hrozícímu smazání dat.

**Příklad.** Zahraniční služba zítra smaže přihlašovací logy. Nejprve je potřeba zabezpečit jejich uchování. Po vydání se časy porovnají s dalšími stopami. Až jejich spojení může objasnit, kdo účet skutečně použil.

---

<div style="break-before: page; page-break-before: always;"></div>

## 9. Právní úprava kybernetické bezpečnosti v ČR a EU – ZKB a NIS 2

Směrnice NIS 2 (EU 2022/2555) upravuje bezpečnost sítí a informačních systémů (*Network and Information Security*). Číslice 2 označuje druhou generaci směrnice. Ta reaguje na závislost důležitých služeb na společné infrastruktuře a dodavatelích. Výpadek jediného poskytovatele může současně zasáhnout nemocnice, dopravu i veřejnou správu. Rozšiřuje počet odvětví, zpřesňuje řízení rizik a posiluje odpovědnost vedení. V ČR ji provádí zákon č. 264/2025 Sb., o kybernetické bezpečnosti (ZKB), účinný od 1. listopadu 2025.

### Jak se určí regulace

1. Organizace určí, **jaké služby poskytuje**. Příkladem jsou dodávky energie, zdravotní péče, vodárenství, cloud nebo řízené IT služby.
2. Podle vyhlášky č. 408/2025 Sb. ověří kritéria pro danou službu. Typicky se řeší střední a velké podniky, včetně vazeb na další podniky. U některých služeb rozhoduje zvláštní kritérium bez ohledu na velikost.
3. Splnění podmínek ohlásí Národnímu úřadu pro kybernetickou a informační bezpečnost (NÚKIB) zpravidla do 60 dnů. Úřad rozhodne o registraci. Poskytovatel následně hlásí kontaktní údaje a stanoví rozsah řízení kybernetické bezpečnosti.
4. Do rozsahu zahrne aktiva potřebná pro službu a jejich závislosti. Například provoz nemocnice závisí i na správě identit, síti a externím úložišti. Při souběhu režimů u jednoho poskytovatele se uplatní vyšší režim.

### Dva režimy povinností

| Oblast | Vyšší povinnosti | Nižší povinnosti |
|---|---|---|
| Řízení | Systém řízení bezpečnosti informací (ISMS), určené role, analýzy rizik, audity. | Zjednodušený systém minimální bezpečnosti, odpovědnosti, pravidla a jejich kontrola. |
| Opatření | Podrobná organizační a technická pravidla podle vyhlášky č. 409/2025 Sb. | Přiměřený soubor opatření podle vyhlášky č. 410/2025 Sb. |
| Povinné hlášení | NÚKIB. U incidentu ve stanoveném rozsahu s původem v kyberprostoru nelze ve lhůtě vyloučit úmyslné zavinění. | Národní CERT (Computer Emergency Response Team). K uvedeným podmínkám přistupuje významný dopad na regulovanou službu. |

**ISMS** znamená *Information Security Management System*. Organizace v něm propojuje řízení rizik, odpovědnosti a kontrolu účinnosti opatření.

**ISMS v praxi.** Vedení určí odpovědnosti, schválí pravidla a zajistí prostředky. Vlastníci aktiv hodnotí hrozby, zranitelnosti, pravděpodobnost a dopad. Organizace zavede opatření, ověří jejich účinnost a napraví nedostatky. Norma ISO/IEC 27001 nabízí rámec pro tento cyklus. Vydaly ji Mezinárodní organizace pro normalizaci (ISO, *International Organization for Standardization*) a Mezinárodní elektrotechnická komise (IEC, *International Electrotechnical Commission*). Splnění zákonných povinností se posuzuje podle konkrétních požadavků ZKB.

- **Organizační opatření** zahrnují řízení změn, školení, postup při odchodu pracovníka, smluvní kontrolu dodavatelů, plán kontinuity a nácvik obnovy.
- **Technická opatření** zahrnují omezení oprávnění, vícefaktorové ověřování, oddělení částí sítě, šifrování, záznam událostí a zálohování. Obnovitelnost se ověří skutečným obnovením služby při cvičení.

U běžného dodavatele se posuzuje rozsah přístupů, závislost služby, oznamování incidentů a možnost náhrady. **Prověřování strategických dodavatelských rizik** se týká užší skupiny poskytovatelů strategicky významných služeb. NÚKIB spolupracuje s dalšími orgány státu. Při závažném ohrožení a po příslušném usnesení vlády může opatřením obecné povahy využití určitého plnění podmínit nebo zakázat.

### Událost, incident a hlášení

**Událost** může bezpečnost narušit, například zablokovaný pokus o neoprávněné přihlášení. **Incident** už bezpečnost narušil, například došlo k neoprávněnému čtení dat. Služba přitom může dál fungovat. Významný dopad se posuzuje i podle hrozícího závažného narušení provozu, finanční ztráty nebo značné újmy jiným osobám.

| Krok přes Portál NÚKIB | Od kdy běží lhůta | Obsah |
|---|---|---|
| Prvotní hlášení do 24 hodin | Od zjištění incidentu | Základní popis, známé okolnosti a podezření na protiprávní původ. |
| Navazující oznámení do 72 hodin u významného dopadu na službu či kyberprostor státu | Také od zjištění incidentu | První posouzení závažnosti, dopad a dostupné indikátory kompromitace. |
| Závěrečná zpráva do 30 dnů | Od předložení navazujícího oznámení | Příčina, průběh, dopady a náprava. Trvá-li incident, podává se zpráva o stavu a po vyřešení do 30 dnů závěrečná zpráva. |

**Protiopatření.** Výstraha informuje zejména veřejnost. Varování upozorňuje na konkrétní hrozbu nebo zranitelnost, kterou vyšší režim zohledňuje v analýze rizik. Reaktivní protiopatření může závazně uložit konkrétní kroky v obou režimech.

**Stav kybernetického nebezpečí (§ 37)** může NÚKIB vyhlásit při značném ohrožení či narušení bezpečnosti informací s možnými závažnými následky pro regulované služby, bezpečnost státu, život, zdraví, majetek nebo prostředí. Vyhlašuje jej s odůvodněním na nezbytnou dobu, nejvýše na 30 dnů při vyhlášení. Může například nařídit pohotovost, omezit používání ohrožených technických aktiv nebo uložit opatření i osobám mimo běžný okruh regulace.

---

<div style="break-before: page; page-break-before: always;"></div>

## 10. Sektorová regulace kybernetické bezpečnosti – DORA a CRA

### DORA – digitální provozní odolnost finančního sektoru

**DORA** (*Digital Operational Resilience Act*) je nařízení o digitální provozní odolnosti finančního sektoru. Nařízení (EU) 2022/2554 se používá od 17. ledna 2025. Týká se například bank, platebních institucí, pojišťoven a investičních podniků. Cílem je udržet nebo včas obnovit finanční služby při selhání informačních a komunikačních technologií (ICT, *Information and Communication Technology*). Pro pokryté finanční subjekty je v překrývajících se otázkách řízení rizik a hlášení incidentů zvláštní úpravou vůči směrnici NIS 2 o bezpečnosti sítí a informačních systémů (*Network and Information Security*).

| Pilíř | Co musí instituce umět vysvětlit na příkladu plateb |
|---|---|
| Řízení ICT rizik | Na kterých systémech platby závisejí, kdo rizika schvaluje a jak rychle se musí provoz obnovit? |
| Hlášení incidentů | Jak se výpadek zaznamená, klasifikuje podle dopadu na klienty a transakce a při splnění kritérií ohlásí dohledu? |
| Testování odolnosti | Dokáže banka obnovit konzistentní záznamy plateb? Vybrané subjekty provádějí i pokročilé testování podle reálných hrozeb. |
| Rizika třetích stran | Kdo zajišťuje cloud a jeho subdodávky, jaké má banka kontrolní oprávnění a jak může odejít? |
| Sdílení informací | Jak mohou instituce dobrovolně sdílet poznatky o hrozbách při zachování důvěrnosti a ochrany údajů? |

**Příklad závislosti na cloudu.** Banka vede registr smluvních ujednání o ICT službách. Před uzavřením smlouvy posoudí kritičnost funkce, schopnosti dodavatele a koncentraci rizika. Dva smluvní partneři mohou ve skutečnosti záviset na témže datovém centru. Smlouva má pokrýt úroveň služby, umístění a vrácení dat, incidenty, audit, součinnost a ukončení. Otestovaný plán odchodu určí, kam se data přesunou, jak se ověří úplnost a jak banka zachová platby během migrace. Evropský dohled nad určenými kritickými poskytovateli ICT doplňuje vlastní odpovědnost finančního subjektu.

### CRA – akt o kybernetické odolnosti

**CRA** (*Cyber Resilience Act*) je akt o kybernetické odolnosti. Nařízení (EU) 2024/2847 řeší bezpečnost **produktů s digitálními prvky** dodávaných na trh EU, u nichž se předpokládá přímé nebo nepřímé připojení k zařízení či síti. Zahrnuje hardware, software i nezbytné vzdálené zpracování zajišťované v odpovědnosti výrobce. Příkladem je chytrá kamera závislá na službě výrobce. Samostatná cloudová služba automaticky do této definice nespadá.

Výjimky zahrnují například zdravotnické prostředky upravené zvláštními předpisy a svobodný otevřený software vyvíjený či dodávaný mimo obchodní činnost. U otevřeného kódu rozhoduje i způsob jeho uvádění na trh. Výrobce komerčního výrobku musí řešit bezpečnost začleněných knihoven.

- **Výrobce** hodnotí rizika, navrhuje bezpečné výchozí nastavení, minimalizuje přístupová oprávnění, eviduje komponenty, řeší zranitelnosti a poskytuje bezpečnostní aktualizace. Stanoví dobu podpory podle očekávaného používání, zpravidla alespoň pět let, u kratší očekávané životnosti po tuto dobu.
- **Dovozce** při uvedení výrobku ze třetí země na trh EU ověřuje posouzení shody, dokumentaci, označení a identifikaci výrobce.
- **Distributor** před dodáním kontroluje zejména označení a průvodní informace. Při důvodném podezření na nesoulad musí řešit nápravu. Kdo produkt prodává pod vlastním jménem nebo jej podstatně upraví, může převzít povinnosti výrobce.

| Kategorie podle hlavní funkce | Příklad | Posouzení shody |
|---|---|---|
| Běžný produkt | Běžný kancelářský program mimo zvláštní kategorie | Výrobce zpravidla může provést interní kontrolu. |
| Důležitý, třída I | Správce hesel | Interní postup při plném použití příslušných uznaných technických pravidel, jinak externí posouzení příslušných požadavků. |
| Důležitý, třída II | Firewall | Nezávislé posouzení oznámeným subjektem nebo použitelná certifikační cesta. |
| Kritický | Čipové karty včetně bezpečnostních prvků | Může být vyžadována evropská certifikace. Jinak se uplatní přísné postupy obdobné třídě II. |

Oznámený subjekt je oprávněná nezávislá organizace posuzující shodu. Výrobce po doložení shody vypracuje EU prohlášení o shodě a připojí označení **CE** (z francouzského *Conformité Européenne*, evropská shoda). Označením přebírá odpovědnost za splnění požadavků. Zranitelnosti musí řešit i po prodeji.

Hlavní pravidla se použijí od **11. prosince 2027**, hlášení podle čl. 14 od **11. září 2026**. U aktivně zneužívané zranitelnosti nebo závažného incidentu s dopadem na bezpečnost produktu výrobce přes jednotnou platformu informuje příslušný tým pro řešení bezpečnostních incidentů (CSIRT, *Computer Security Incident Response Team*) a Agenturu Evropské unie pro kybernetickou bezpečnost (ENISA). Včasné varování podává do 24 hodin a další oznámení do 72 hodin od zjištění. Závěrečná zpráva u zranitelnosti následuje do 14 dnů od dostupnosti nápravy či zmírnění, u incidentu do měsíce od oznámení.

**Srovnání.** Při výpadku banky kvůli vadnému firewallu se DORA ptá, jak banka zajistila provoz a zvládla závislost na dodavateli. CRA sleduje, jak výrobce firewall navrhl, posoudil a opravil.

---

<div style="break-before: page; page-break-before: always;"></div>

## 11. Obecné nařízení o ochraně osobních údajů – GDPR

**GDPR** znamená *General Data Protection Regulation*, česky obecné nařízení o ochraně osobních údajů.

### Co a koho GDPR chrání

Nařízení (EU) 2016/679 chrání fyzické osoby při zpracování osobních údajů. Osobní údaj je informace vztahující se k identifikovanému nebo identifikovatelnému člověku. Může jít o jméno, polohu, identifikátor účtu i kombinaci nepřímých údajů. Záleží na reálných možnostech identifikace. **Pseudonymizovaná** data lze při použití dalších informací přiřadit člověku. Skutečně **anonymizovaná** data už rozumně dostupnými prostředky přiřadit nelze.

Zpracování zahrnuje sběr, ukládání, prohlížení, třídění, předávání i výmaz. GDPR dopadá na automatizované zpracování i na ručně vedené údaje zařazené nebo určené do evidence. Výjimkou je čistě osobní či domácí činnost. Územně pokrývá zpracování v souvislosti s činností provozovny v EU a také například mimoevropské služby cíleně nabízející zboží či služby lidem v EU nebo sledující jejich chování v EU.

| Role | Příklad z e-shopu |
|---|---|
| Subjekt údajů | Kupující, k němuž se vztahuje adresa a historie nákupů. |
| Správce | E-shop rozhodující o účelu a podstatných prostředcích zpracování. |
| Zpracovatel | Provozovatel úložiště zpracovávající údaje podle pokynů e-shopu na základě ujednání podle čl. 28. |
| Pověřenec pro ochranu osobních údajů (DPO, *Data Protection Officer*) | Nezávisle radí, sleduje soulad, konzultuje posouzení vlivu a komunikuje s Úřadem pro ochranu osobních údajů (ÚOOÚ). Rozhodnutí a odpovědnost zůstávají vedení správce či zpracovatele. |

Pověřenec je povinný zejména u orgánů veřejné moci s výjimkou soudů při soudní činnosti a u subjektů, jejichž hlavní činnost zahrnuje rozsáhlé pravidelné a systematické monitorování nebo rozsáhlé zpracování zvláštních kategorií či údajů o trestných činech.

### Zásady a právní tituly

Správce musí jednat zákonně, korektně a transparentně. Předem určí účel, sbírá jen nezbytné údaje, udržuje je přesné a ukládá je pouze po potřebnou dobu. Zajišťuje důvěrnost a integritu a musí **umět soulad prokázat**. U doručení balíku lze zdůvodnit adresu, u běžného nákupu se obtížně zdůvodní rodné číslo.

| Právní základ podle čl. 6 | Kdy připadá v úvahu |
|---|---|
| Souhlas | Svobodná, konkrétní, informovaná a jednoznačná volba. Musí jít snadno odvolat. |
| Smlouva | Nezbytné vyřízení objednávky nebo kroky na žádost zákazníka před uzavřením smlouvy. |
| Právní povinnost | Zákon ukládá například uchovat účetní doklady. |
| Životně důležité zájmy | Zpracování nezbytné k ochraně života člověka. |
| Veřejný zájem nebo výkon veřejné moci | Úřad zpracovává žádost o dávku na zákonném základě. |
| Oprávněný zájem | Například ochrana služby před zneužitím. Posuzuje se oprávněnost cíle, nezbytnost a převaha práv člověka. Orgán veřejné moci jej nemůže použít při plnění svých veřejných úkolů. |

Každý účel se posuzuje zvlášť. U **zvláštních kategorií** podle čl. 9, například zdravotních údajů, politických názorů nebo biometrie pro jedinečnou identifikaci, se vedle obecného titulu vyžaduje výjimka ze zákazu zpracování. Údaje o odsouzeních a trestných činech mají vlastní režim čl. 10.

### Práva lidí a jejich meze

- **Informace a přístup** umožňují zjistit, zda se údaje zpracovávají, pro jaké účely, komu jsou předávány a jak dlouho se uchovávají. Člověk může získat kopii údajů.
- **Oprava** řeší nepřesné a neúplné údaje. **Omezení** dočasně omezí použití například během ověřování správnosti.
- **Výmaz** se uplatní například po odpadnutí účelu. Výjimkou může být zákonná archivace, svoboda projevu nebo ochrana právních nároků.
- **Přenositelnost** se týká poskytnutých údajů zpracovávaných automatizovaně na základě souhlasu či smlouvy. Uživatel je získá ve strukturovaném strojově čitelném formátu.
- **Námitka** proti zpracování ve veřejném či oprávněném zájmu vychází z konkrétní situace člověka. Správce musí pro pokračování doložit převažující závažné důvody nebo potřebu ochrany právních nároků. U přímého marketingu musí po námitce skončit i související profilování.
- **Profilování** je automatizované hodnocení osobních aspektů. Čl. 22 zvlášť chrání před výlučně automatizovanými rozhodnutími s právním či obdobně významným účinkem. Výjimky jsou omezené a vyžadují ochranné záruky, například možnost lidského zásahu a napadení rozhodnutí.

### Bezpečnost a incidenty

Ochrana má být součástí návrhu i výchozího nastavení. Přístup podle rolí, šifrování, testy obnovy, školení a pravidelné kontroly se volí podle rizika pro lidi. U pravděpodobně vysokého rizika se předem provádí posouzení vlivu na ochranu osobních údajů (DPIA, *Data Protection Impact Assessment*).

Porušení zabezpečení může znamenat ztrátu dostupnosti, změnu, zničení i neoprávněné zpřístupnění. Zpracovatel informuje správce bez zbytečného odkladu. Správce všechna porušení dokumentuje. Pokud riziko pro práva a svobody lidí není nepravděpodobné, ohlašuje věc dozorovému úřadu, v ČR zpravidla **ÚOOÚ**, bez zbytečného odkladu a pokud možno do **72 hodin od zjištění**. Při pravděpodobném vysokém riziku informuje bez zbytečného odkladu i dotčené osoby, pokud neplatí výjimka.

**Příklad.** Krádež zašifrovaného notebooku s bezpečně uloženým klíčem a dostupnou zálohou může představovat malé riziko. U stejného zařízení s volně čitelnými lékařskými zprávami je pravděpodobnost závažné újmy vyšší. V obou případech správce uchová záznam o posouzení.

---

<div style="break-before: page; page-break-before: always;"></div>

## 12. Autorské právo a nehmotné statky v IT

### Kdy vzniká ochrana

Autorem je fyzická osoba. Autorské právo vzniká automaticky vyjádřením díla v objektivně vnímatelné podobě, včetně elektronické. Obecně jde o jedinečný výsledek tvůrčí činnosti. U programů a autorsky chráněných databází se uplatní požadavek původnosti ve smyslu vlastního duševního výtvoru autora. Registrace ani značka copyright nejsou podmínkou.

| Předmět | Co lze chránit | Hranice |
|---|---|---|
| Program (§ 65 autorského zákona, AZ) | Konkrétní vyjádření včetně zdrojového a strojového kódu a přípravných koncepčních materiálů jako literární dílo. | Samotná myšlenka, princip, algoritmus či funkce programu tímto chráněny nejsou. |
| Databáze jako dílo | Tvůrčí výběr nebo uspořádání obsahu. | Mechanické seřazení všech položek podle abecedy obvykle tvůrčí volbu nevykazuje. |
| Zvláštní právo pořizovatele databáze | Podstatný vklad do získání, ověření či předvedení obsahu. Omezuje vytěžování a zužitkování celku nebo podstatné části, případně opakované systematické přebírání malých částí. | Trvá zpravidla 15 let. Nová podstatná investice může založit novou dobu ochrany. |
| Obsah databáze | Jednotlivé fotografie, texty či jiná díla mohou mít vlastní ochranu. | Oprávnění použít strukturu databáze automaticky nepokrývá její obsah. |

### Osobnostní a majetková práva

**Osobnostní práva** zahrnují rozhodnutí o zveřejnění, přihlášení se k autorství a nedotknutelnost díla. Jsou nepřevoditelná a zanikají smrtí. I poté je zakázáno přisvojovat si autorství a dílo se nesmí užívat způsobem snižujícím jeho hodnotu.

**Majetková práva** zahrnují rozmnožování, rozšiřování a sdělování veřejnosti. V českém právu jsou za života autora také nepřevoditelná, lze však udělit licenci a zákon může svěřit výkon práv jiné osobě. Dědí se a zpravidla trvají po dobu života a 70 let po smrti autora, počítáno od začátku následujícího roku. Vlastnictví disku či přístup k repozitáři samo neurčuje oprávnění k dalšímu šíření.

### Kdo vykonává práva v IT?

| Režim | Výchozí pravidlo |
|---|---|
| Zaměstnanecké dílo (§ 58 AZ) | Vzniklo při plnění pracovních povinností. Zaměstnavatel zpravidla vykonává vlastním jménem a na vlastní účet majetková práva. Autorství zůstává pracovníkovi. |
| Běžné dílo na objednávku (§ 61) | Objednatel má zpravidla licenci k účelu vyplývajícímu ze smlouvy. Širší užití je vhodné výslovně ujednat. |
| Program nebo databáze vytvořené autorem na objednávku | Uplatní se zvláštní režim zaměstnaneckého díla a objednatel se považuje za zaměstnavatele. U dodávky přes softwarovou firmu je třeba prověřit celý řetězec oprávnění. |
| Školní dílo (§ 60) | Student vytvořil dílo ke splnění školních povinností. Škola může za obvyklých podmínek požadovat licenci. Student může zpravidla dílo užít či licencovat, pokud tím nezasáhne do oprávněných zájmů školy. |

**Příklad.** Student odevzdá aplikaci jako semestrální práci. Škola ji může za zákonných podmínek využít k výuce. Komerční prodej vyžaduje vyřešit licenci. Pokud stejný student vytváří software jako zaměstnanec školy v rámci pracovních povinností, výchozí režim je jiný.

### Výjimky, licence a vymáhání

**Třístupňový test (§ 29 AZ)** vyžaduje současně zákonem stanovený zvláštní případ, soulad s běžným způsobem užití díla a absenci nepřiměřeného zásahu do oprávněných zájmů autora. Nejdříve je nutné najít konkrétní výjimku.

- **Citace (§ 31)** dovoluje například přiměřený výňatek ze zveřejněného díla pro kritiku či odborný rozbor. Rozsah musí odpovídat účelu a podle možností se uvede autor, název a pramen. Samotné uvedení autora neopravňuje převzít celé učebnice.
- **Výuka** připouští přiměřené ilustrační užití při splnění zákonných podmínek včetně nekomerčního účelu. Veřejné zpřístupnění celé publikace má odlišný dosah.
- **Software** má zvláštní pravidla. Obecná volná rozmnoženina pro osobní potřebu se na program nevztahuje. Oprávněný uživatel může za zákonných podmínek například vytvořit nezbytnou záložní kopii nebo zkoumat fungování programu při oprávněném užití.
- **Open source** je užití podle licence. Při distribuci mohou vzniknout povinnosti zachovat označení autorů, přiložit licenci nebo poskytnout zdrojový kód.

Autor se může domáhat určení autorství, zákazu zásahu, odstranění následků, náhrady škody a zadostiučinění. **Dvojnásobek obvyklé licenční odměny** určuje výši bezdůvodného obohacení při neoprávněném nakládání. Při obvyklé odměně 8 000 Kč jde o 16 000 Kč. Trestný čin podle **§ 270 trestního zákoníku (TZ)** vyžaduje úmyslný neoprávněný zásah nikoli nepatrný do chráněných práv. Závažnost závisí i na rozsahu, délce a způsobu šíření.

---

<div style="break-before: page; page-break-before: always;"></div>

## 13. Odpovědnost poskytovatelů služeb, DSA a antispam

Služba informační společnosti se typicky poskytuje na dálku, elektronicky, na individuální žádost a zpravidla za úplatu. Odměna může pocházet i z reklamy. Nařízení o digitálních službách (DSA, *Digital Services Act*, EU 2022/2065) upravuje zprostředkovatele nabízející služby příjemcům v EU. V ČR má zákon č. 480/2004 Sb. význam zejména pro elektronická obchodní sdělení.

### Bezpečný přístav podle funkce služby

Bezpečný přístav je podmíněné vyloučení odpovědnosti za informace třetí osoby. U jedné firmy se každá funkce posuzuje samostatně. Vypadnutí z výjimky ještě samo neprokazuje odpovědnost za konkrétní delikt.

| Služba | Co dělá | Hlavní podmínky výjimky |
|---|---|---|
| Prostý přenos | Zprostředkuje připojení nebo přenáší data. | Nezahajuje přenos, nevybírá příjemce a nevybírá ani nemění informace. |
| Mezipaměť (caching) | Automaticky dočasně ukládá kopie pro efektivnější či bezpečnější další přenos. | Zachovává obsah, respektuje přístupová a aktualizační pravidla i oprávněné měření. Po zjištění odstranění či blokace u zdroje nebo příkazu rychle zasáhne. |
| Hosting | Ukládá informace na žádost uživatele. | Nemá skutečnou vědomost o protiprávnosti a u náhrady škody ani znalost okolností, z nichž je zjevná. Po získání znalosti urychleně odstraní obsah nebo znemožní přístup. |
| Online platforma | Jako hosting navíc šíří uživatelský obsah veřejnosti, s výjimkou některých vedlejších funkcí. | Vychází z hostingu, navíc má povinnosti vůči uživatelům. U tržiště záleží i na tom, zda nabídka působí jako vlastní prodej platformy. |

**Zákaz obecného dohledu** brání uložení plošné povinnosti sledovat veškerý obsah či aktivně vyhledávat protiprávní jednání. Konkrétní zákonný příkaz k zásahu zůstává závazný. **Pravidlo dobrého samaritána** chrání dobrovolné, pečlivé a poctivé vyhledávání a odstraňování nezákonného obsahu před automatickou ztrátou výjimky.

### Moderování a systémová rizika

1. Hosting má umožnit srozumitelné elektronické oznámení nezákonného obsahu. Užitečné oznámení identifikuje konkrétní položku, její umístění a důvody protiprávnosti.
2. Dostatečně přesné oznámení může založit vědomost o protiprávnosti, pokud ji pečlivý poskytovatel může rozpoznat bez podrobné právní analýzy. Rozhodnutí musí být včasné a objektivní.
3. Dotčený uživatel zpravidla dostane odůvodnění omezení včetně použitého pravidla a možností obrany. U platforem podléhajících příslušným povinnostem lze využít interní stížnost, certifikované mimosoudní řešení nebo soud.
4. **VLOP** (*Very Large Online Platform*) je velmi velká online platforma. **VLOSE** (*Very Large Online Search Engine*) je velmi velký internetový vyhledávač. Výchozí hranicí je průměrně alespoň 45 milionů aktivních příjemců měsíčně v EU a následuje určení Komisí. Zvláštní povinnosti zahrnují posuzování systémových rizik, jejich zmírňování, nezávislé audity a přístup k datům za stanovených podmínek.

Systémové riziko vzniká například tehdy, když doporučování opakovaně zvýhodňuje nebezpečný obsah pro děti. Vedle posouzení jednotlivých příspěvků se zkoumá nastavení doporučování, reklamy, ochrany nezletilých a dopad na základní práva či volby.

### Reklama, manipulativní rozhraní a spam

DSA zakazuje platformám klamavá rozhraní (*dark patterns*), která podstatně narušují svobodné a informované rozhodování. Příkladem je záměrně komplikované zrušení služby ve srovnání se snadnou registrací. Zkoumá se i použitelnost pravidel obecného nařízení o ochraně osobních údajů (GDPR, *General Data Protection Regulation*) a nekalých obchodních praktik. U reklamy musí být patrné, že jde o reklamu, v čí prospěch se zobrazuje, kdo ji platí a podle čeho byla vybrána. Zakázáno je cílení založené na profilování pomocí zvláštních kategorií údajů a profilovaná reklama nezletilým, o jejichž věku má platforma přiměřenou jistotu.

**§ 7 zákona č. 480/2004 Sb.** se vztahuje i na nepřímou podporu značky nebo návštěvnosti webu.

- **Opt-in** je předchozí souhlas adresáta. Veřejně dostupná e-mailová adresa sama souhlas nedokládá.
- **Zákaznická výjimka (opt-out)** umožňuje využít kontakt získaný při prodeji k nabídce vlastních obdobných výrobků či služeb. Zákazník musí mít možnost jednoduše a zdarma odmítnout využití už při získání kontaktu i v každé další zprávě.
- Zpráva musí být jasně rozpoznatelná jako obchodní sdělení, nesmí skrývat totožnost odesílatele a musí nabízet funkční možnost odmítnutí. Právní titul ke zpracování adresy podle GDPR a oprávnění zaslat reklamu se posuzují odděleně.

**Příklad.** Knihkupectví může při splnění zákaznické výjimky nabídnout kupujícímu další knihy. Nabídku pojištění obchodního partnera tato výjimka nepokryje. Dohled nad spamem a ochranou osobních údajů vykonává Úřad pro ochranu osobních údajů (ÚOOÚ). Českým koordinátorem digitálních služeb je Český telekomunikační úřad (ČTÚ). Evropská komise má zvláštní dohledové pravomoci vůči VLOP a VLOSE.

---

<div style="break-before: page; page-break-before: always;"></div>

## 14. Regulace umělé inteligence – EU AI Act

**AI** znamená *Artificial Intelligence*, česky umělá inteligence. **AI Act** je akt o umělé inteligenci. Nařízení (EU) 2024/1689 sjednocuje pravidla pro trh EU, podporuje inovace a chrání zdraví, bezpečnost a základní práva. Dopadá zejména na poskytovatele uvádějící systémy či obecné modely na trh EU, na subjekty zavádějící systémy v EU a za stanovených podmínek i na subjekty mimo EU, pokud se výstup systému používá v EU.

### Definice a role

**Systém AI** je strojový systém s určitou mírou autonomie, který může po nasazení vykazovat adaptivitu. Ze vstupů odvozuje, jak pro výslovné nebo implicitní cíle vytvářet předpovědi, obsah, doporučení či rozhodnutí ovlivňující fyzické nebo virtuální prostředí. Schopnost učit se i po nasazení je možná, nikoli povinná. Pouhé mechanické provedení člověkem přesně předepsaného výpočtu zpravidla nestačí.

**Poskytovatel** systém vyvíjí nebo nechá vyvinout a uvádí jej na trh či do provozu pod vlastním jménem. **Zavádějící subjekt** jej používá v rámci své pravomoci, například zaměstnavatel. Změnou určeného účelu nebo podstatnou úpravou může uživatel převzít postavení poskytovatele. Organizace mají zajistit odpovídající AI gramotnost pracovníků s ohledem na jejich úkoly.

### Pyramida rizik

| Úroveň | Příklad | Právní důsledek |
|---|---|---|
| Nepřijatelné riziko | Zakázaná forma sociálního skórování | Praktika se nesmí používat. |
| Vysoké riziko | Výběr uchazečů o zaměstnání | Požadavky na celý životní cyklus a posouzení shody. |
| Zvláštní transparentnost | Chatbot komunikující se zákazníky | Uživatel má za stanovených podmínek poznat, že jedná s AI. |
| Minimální riziko | Běžný filtr spamu | Zpravidla bez zvláštního režimu vysokého rizika. |

Pyramida je učební pomůcka. Transparentnost se může překrývat s vysokým rizikem a obecné modely mají vlastní pravidla.

### Zakázané praktiky podle čl. 5

- Manipulativní, klamavé či podprahové techniky podstatně narušující rozhodování s následkem nebo pravděpodobností významné újmy.
- Zneužití zranitelnosti dané věkem, zdravotním postižením či specifickou sociální nebo ekonomickou situací se srovnatelným škodlivým účinkem.
- Sociální skórování vedoucí ke znevýhodnění v nesouvisejícím kontextu nebo k neodůvodněnému či nepřiměřenému zacházení.
- Předpověď rizika spáchání trestného činu konkrétní osobou založená výlučně na profilování nebo hodnocení osobnostních rysů. Odlišně se posuzuje podpora lidského hodnocení založeného na ověřitelných skutečnostech přímo souvisejících s trestnou činností.
- Necílené získávání obličejových snímků z internetu či kamer pro vytváření nebo rozšiřování databází rozpoznávání obličejů.
- Odvozování emocí na pracovištích a ve vzdělávacích institucích s úzkými výjimkami ze zdravotních nebo bezpečnostních důvodů.
- Biometrická kategorizace jednotlivců odvozující vybrané citlivé charakteristiky, například politické názory či sexuální orientaci, s úzce vymezenými výjimkami.
- Biometrická identifikace na dálku v reálném čase na veřejně přístupných místech pro vymáhání práva s omezenými zákonnými výjimkami, například cíleným pátráním po vybraných obětech. Ověření identity držitele telefonu je odlišný úkol.

### Kdy jde o vysoké riziko

První cesta vede přes produktovou regulaci. AI je výrobkem nebo bezpečnostní součástí výrobku podle přílohy I a příslušná pravidla vyžadují posouzení shody třetí stranou. Druhou cestou jsou určené účely z přílohy III.

| Oblast | Typické použití |
|---|---|
| Biometrie a kritická infrastruktura | Přípustná dálková identifikace, bezpečnostní řízení dodávek vody či elektřiny. |
| Vzdělávání a práce | Přijímání studentů, hodnocení výsledků, třídění životopisů, rozhodování o povýšení. |
| Základní služby | Hodnocení nároku na veřejnou podporu nebo úvěruschopnosti člověka. |
| Vymáhání práva, migrace a justice | Vybrané hodnocení důkazů, posuzování žádostí o azyl, pomoc soudci s aplikací práva na konkrétní případ. |

U přílohy III může být rozhodující, zda systém významně ovlivňuje výsledek a představuje významné riziko. Úzce vymezený přípravný či administrativní úkol může při splnění podmínek spadat do výjimky. Poskytovatel musí závěr zdokumentovat. Systém z přílohy III provádějící profilování fyzických osob se považuje za vysoce rizikový vždy.

**Poskytovatel** průběžně řídí rizika, kontroluje relevanci a reprezentativnost dat, testuje přesnost, odolnost a kybernetickou bezpečnost. Vede technickou dokumentaci, umožní protokolování, dodá návod, navrhne lidský dohled, zajistí posouzení shody a sleduje systém po nasazení. **Zavádějící subjekt** postupuje podle návodu, zajistí kompetentní dohled, kontroluje vstupy ve své moci a reaguje na selhání. Vybrané subjekty, zejména veřejné instituce v příslušných případech, předem posuzují dopad na základní práva.

Smysluplný lidský dohled vyžaduje, aby člověk rozuměl omezením systému, mohl výstup ověřit, odmítnout a provoz případně zastavit. Formální potvrzování všech doporučení chyby snadno přenese do konečného rozhodnutí.

### Generativní AI, GPAI a instituce

**Generativní AI** vytváří obsah. **GPAI** (*General-Purpose Artificial Intelligence*) označuje model pro obecné účely schopný plnit široké spektrum odlišných úkolů a začlenění do různých systémů. Tentýž model může být základem zákaznického chatbota i nástroje pro výběr zaměstnanců. Riziko výsledné aplikace závisí na konkrétním použití.

Poskytovatelé GPAI mají zejména dokumentovat model, poskytovat potřebné informace navazujícím vývojářům, zavést postup pro dodržování unijního autorského práva a zveřejnit dostatečně podrobné shrnutí tréninkového obsahu. U modelů se systémovým rizikem přibývá hodnocení modelu, zmírňování systémových rizik, hlášení závažných incidentů a zabezpečení.

Pravidla transparentnosti rozlišují informování člověka při přímé interakci, pokud povaha AI není zjevná, technické strojově čitelné označení syntetického obsahu poskytovatelem a povinnost zavádějícího subjektu přiznat umělý původ například u deepfake. U uměleckého díla se způsob zveřejnění přizpůsobuje jeho povaze.

**Instituce.** Na úrovni EU působí Evropský úřad pro AI v rámci Komise zejména v oblasti GPAI a Evropská rada pro AI koordinuje členské státy. České rozdělení rolí probírané ve výuce předpokládá tyto úlohy.

- Ministerstvo průmyslu a obchodu (MPO) koordinuje zavádění pravidel.
- Český telekomunikační úřad (ČTÚ) vykonává dozor nad trhem.
- Úřad pro technickou normalizaci, metrologii a státní zkušebnictví (ÚNMZ) oznamuje subjekty posuzování shody.
- Česká agentura pro standardizaci (ČAS) zajišťuje regulatorní sandbox, tedy kontrolované prostředí pro zkoušení inovací.

U konkrétního výrobku se zohlední i odvětvový dozor.

### Tři situace ze semináře

1. **Bazén nasadí chatbota pro dotazy na otevírací dobu.** Podstatné je informování o interakci s AI a omezení sběru údajů. Poskytování provozních informací samo nezakládá vysoké riziko.
2. **Firma automaticky řadí uchazeče o práci.** Pořadí může rozhodnout, koho personalista vůbec uvidí. Proto se řeší vysoké riziko, diskriminace v datech, možnost lidské kontroly a dokumentace rozhodnutí.
3. **Úřad práce posuzuje nárok na dávku.** Rozhodnutí zásadně ovlivňuje život člověka. Vedle AI Actu se zkoumá právní základ zpracování, pravidla automatizovaného rozhodování podle obecného nařízení o ochraně osobních údajů (GDPR, *General Data Protection Regulation*) a možnost účinně napadnout výsledek. Pouhé přepsání formuláře do elektronické podoby by vyžadovalo odlišné posouzení.
