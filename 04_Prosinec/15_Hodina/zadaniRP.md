# Ročníková práce

- Cílem bude vytvořit desktopovou aplikaci s malou databází pomocí Avalonia UI v jazyce C#.
- Vypracování proběhne ve dvojicích nebo samostatně.
- Odevzdání finální verze aplikace proběhne ke konci roku, datum bude upřesněno.
- V průběhu roku budou 3 známky za průběžné vypracování práce:
  1. Základní UI
  2. Propojení s DB
  3. Použití MVVM
- Projekt bude nahrán na GitHubu a průběžně aktualizován.
- Na půlených hodinách bude prostor na projektu pracovat a diskutovat se spolužáky a učitelem.

## Témata

Vyberte si jedno z pěti následujících témat, případně navrhněte vlastní téma ke schválení učitelem. Všechna témata mají společné požadavky uvedené níže a jednu tematickou funkcionalitu navíc. Uvedené atributy a názvy tabulek jsou příklady.

## 1. Základní UI

- Aplikace obsahuje alespoň 2 okna. [5b]
- Obsahuje formulář pro vytvoření jednoho objektu. [6b celkem]
  - Formulář obsahuje alespoň 4 ovládací prvky (Label se nepočítá). [4b]
  - Odpověď z formuláře se uloží do kolekce a zobrazí v přehledu. [2b]
- Existuje přehled všech objektů. [14b celkem]
  - V přehledu je použit vlastní ovládací prvek. [4b]
  - V přehledu lze filtrovat podle jednoho či více atributů objektu. [4b]
  - V přehledu lze přejít na detail jednoho objektu. [2b]
    - Například pomocí tlačítka nebo kliknutím na obrázek.
  - V přehledu lze vybrat a vymazat jeden objekt. [2b]
    - Bonus: lze vymazat více objektů najednou. [2b]
    - Bonus: smazání lze vrátit zpět. [6b]
  - Každý objekt v přehledu obsahuje obrázek nebo náhled. [2b]
    - +0b, pokud je obrázek stejný pro všechny objekty.
    - +2b, pokud je jiný pro alespoň 10 objektů.
    - +5b, pokud je jiný pro všechny objekty.
    - Bonusy za rozmanitost obrázků se nesčítají.

**Celkem: 25b + až 13b bonusových.**

V této etapě není nutné používat databázi ani MVVM. Data mohou být uložena pouze v paměti aplikace.

## 2. Propojení s DB

- Aplikace využívá databázi pro trvalé ukládání dat. [2b]
- Databáze obsahuje alespoň 2 tabulky. [4b celkem]
  - Každá tabulka obsahuje primární klíč. [2b]
  - Mezi tabulkami existuje alespoň jedna vazba pomocí cizího klíče. [2b]
- Aplikace umožňuje základní operace nad hlavní tabulkou (CRUD). [12b celkem]
  - Vytvoření nového záznamu z formuláře (Create). [3b]
  - Načtení existujících záznamů (Read). [3b]
  - Úpravu existujícího záznamu (Update). [3b]
  - Odstranění existujícího záznamu (Delete). [3b]
- Data jsou zachována i po ukončení a opětovném spuštění aplikace. [2b]
- Aplikace využívá data z obou databázových tabulek. [2b]
- Bonus:
  - Všechny CRUD operace lze provádět nad oběma tabulkami. [4b]
  - Aplikace využívá další smysluplně navrženou a propojenou tabulku. [2b]

**Celkem: 22b + 6b bonusových.**

Postačuje jednoduchá lokální databáze, například SQLite. Druhá tabulka může obsahovat předem připravené údaje.

## 3. Použití MVVM

- Aplikace využívá architekturu MVVM (Model–View–ViewModel). [6b celkem]
  - Model reprezentuje data, se kterými aplikace pracuje. [2b]
  - View definuje vzhled uživatelského rozhraní. [2b]
  - ViewModel obsahuje stav a logiku uživatelského rozhraní. [2b]
- Jednotlivé části jsou přehledně odděleny, například do složek Models, Views a ViewModels. [2b]
- Aplikace využívá Data Binding. [6b celkem]
  - Zobrazení hodnot z ViewModelu v UI. [2b]
  - Předávání hodnot z UI do ViewModelu. [2b]
  - Automatická aktualizace UI při změně dat. [2b]
- Aplikace využívá Commands pro obsluhu alespoň 2 tlačítek. [4b]
- Přehled objektů je napojen na kolekci ve ViewModelu a automaticky reaguje na přidání nebo odstranění objektu. [4b]
- Aplikační logika není umístěna přímo v code-behind souborech oken. Logika týkající se pouze vzhledu tam může zůstat. [2b]
- Bonus:
  - Komunikace s databází je oddělena do samostatné třídy. [3b]
  - Aplikace dynamicky povoluje a zakazuje provádění příkazů (CanExecute). [3b]

**Celkem: 24b + 6b bonusových.**

Není nutné využívat Dependency Injection ani vlastní implementaci příkazů. Je možné využít například CommunityToolkit.Mvvm.

## 4. Nabídka témat

### 4.1 Pokédex

Aplikace slouží jako katalog Pokémonů. U každého Pokémona lze evidovat jméno, číslo, typ, výšku, hmotnost, obrázek a informaci, zda byl chycen.

- Tabulky: `Pokemon` (údaje o Pokémonech), `PokemonType` (typy Pokémonů). Pro zjednodušení stačí jeden hlavní typ na Pokémona.
- Unikátní funkcionalita: uživatel může označit Pokémona jako chyceného a sledovat průběh kompletace Pokédexu (počet chycených z celkového počtu). Lze zobrazit pouze dosud nechycené Pokémony.

### 4.2 Katalog hudby

Aplikace umožňuje evidovat skladby, jejich interprety, alba, žánry, délku a obrázky obalů.

- Tabulky: `Song` (skladby), `Artist` (interpreti).
- Unikátní funkcionalita: uživatel sestaví vlastní playlist z evidovaných skladeb, může skladby odebírat a vidí celkovou délku playlistu. Stačí jeden playlist; přehrávání hudby není nutné.

### 4.3 Prodejna aut

Aplikace slouží k evidenci nabízených automobilů, jejich značek, modelů, roku výroby, ceny, nájezdu a fotografie.

- Tabulky: `Car` (automobily), `Brand` (značky).
- Unikátní funkcionalita: uživatel může vybrat dvě auta a zobrazit jejich porovnání vedle sebe podle ceny, roku výroby a nájezdu. Není nutné realizovat samotný prodej ani platby.

### 4.4 Přehled pokojových rostlin

Aplikace slouží k evidenci pokojových rostlin, jejich názvů, umístění, požadavků na světlo, intervalu zalévání a fotografií.

- Tabulky: `Plant` (rostliny), `Room` (místnosti).
- Unikátní funkcionalita: aplikace vypočítá termín dalšího zalévání podle data posledního zalití a intervalu. Zobrazí rostliny, které je potřeba zalít, a umožní označit rostlinu jako právě zalitou. Automatická upozornění nejsou nutná.

### 4.5 Seznam maturitní četby

Aplikace umožňuje procházet školní seznam literárních děl, filtrovat podle autora, literárního druhu a období a sestavit vlastní seznam 20 knih.

- Tabulky: `Book` (název, autor, literární druh, období, náhled), `ReadingListItem` (vybraná díla, cizí klíč na knihu). Autor může být obyčejný textový atribut.
- Unikátní funkcionalita: uživatel přidává a odebírá knihy ze svého seznamu a aplikace zobrazuje splnění jednotlivých pravidel školy. Stejnou knihu nelze vybrat dvakrát.

Pravidla podle školního dokumentu INFIS pro školní rok 2026/2027 (strany 1–2):

| Kritérium | Požadavek |
|---|---:|
| Celkový počet děl | 20 |
| Próza | alespoň 2 |
| Poezie | alespoň 2 |
| Drama | alespoň 2 |
| Díla jednoho autora | nejvýše 2 |
| Světová a česká literatura do konce 18. století | alespoň 2 |
| Světová a česká literatura 19. století | alespoň 3 |
| Světová literatura 20. a 21. století | alespoň 4 |
| Česká literatura 20. a 21. století | alespoň 5 |

Školní katalog obsahuje 95 děl (strany 2–4 přiloženého dokumentu). Pro finální aplikaci použijte tento seznam. Pro první etapu stačí menší množství ukázkových dat. Není nutný export do školního formuláře.

## 5. Tematická funkcionalita

- Každá aplikace realizuje unikátní funkcionalitu svého tématu.
- V první etapě stačí připravit její uživatelské rozhraní. Funkční implementace se očekává ve finální verzi.
- Bodové hodnocení této části bude upřesněno učitelem; není zahrnuto v součtech výše.