# Základy objektově orientovaného programování v C#

## Společné požadavky

Každý příklad vypracujte jako samostatnou konzolovou aplikaci v jazyce C#.

- Vytvořte rodičovskou třídu a jednu třídu, která z ní bude dědit.
- Pro uložení hodnot použijte soukromé atributy (`private`) a přistupujte k nim prostřednictvím veřejných vlastností (`properties`) s přístupovými metodami `get` a `set`.
- V obou třídách vytvořte parametrický konstruktor, který nastaví všechny příslušné vlastnosti. V konstruktoru potomka využijte konstruktor rodiče pomocí `base`.
- Metodu určenou k přepsání označte v rodičovské třídě klíčovým slovem `virtual` a v odvozené třídě ji přepište pomocí `override`.
- V metodě `Main` vytvořte alespoň jednu instanci každé třídy a ověřte funkčnost konstruktorů, getterů, setterů a obou metod.
- Kromě konstruktorů a přístupových metod implementujte pouze uvedené metody.

## Příklad 1 – Vozidla

Vytvořte program pro evidenci vozidel a elektromobilů.

### Rodičovská třída `Vehicle`

Vlastnosti:

| Název | Datový typ | Popis |
| --- | --- | --- |
| `Brand` | `string` | Značka vozidla. |
| `Mileage` | `int` | Počet ujetých kilometrů. Hodnota nesmí být záporná. |

Metody:

- `Drive(int kilometers)` – zvýší počet ujetých kilometrů o zadanou hodnotu. Pokud je hodnota nulová nebo záporná, stav vozidla se nezmění.
- `PrintInfo()` – vypíše do konzole značku vozidla a počet ujetých kilometrů. Metodu umožněte přepsat.

### Odvozená třída `ElectricCar`

Třída bude dědit ze třídy `Vehicle`.

Přidaná vlastnost:

| Název | Datový typ | Popis |
| --- | --- | --- |
| `BatteryCapacity` | `double` | Kapacita baterie v kWh. Hodnota musí být kladná. |

Přepište metodu `PrintInfo()` tak, aby kromě značky a počtu ujetých kilometrů vypisovala také kapacitu baterie. Metodu `Drive()` nepřepisujte.

### Ověření funkčnosti

Vytvořte běžné vozidlo a elektromobil. S každým vozidlem ujeďte 50 km pomocí metody `Drive()` a následně vypište jejich informace.

## Příklad 2 – Zaměstnanci

Vytvořte program pro výpočet měsíční odměny zaměstnanců a manažerů.

### Rodičovská třída `Employee`

Vlastnosti:

| Název | Datový typ | Popis |
| --- | --- | --- |
| `Name` | `string` | Jméno zaměstnance. |
| `Salary` | `decimal` | Základní měsíční mzda v Kč. Hodnota nesmí být záporná. |

Metody:

- `IncreaseSalary(decimal amount)` – zvýší základní mzdu o zadanou částku. Pokud je částka nulová nebo záporná, mzda se nezmění.
- `CalculatePay()` – vrátí základní měsíční mzdu jako hodnotu typu `decimal`. Metodu umožněte přepsat.

### Odvozená třída `Manager`

Třída bude dědit ze třídy `Employee`.

Přidaná vlastnost:

| Název | Datový typ | Popis |
| --- | --- | --- |
| `Bonus` | `decimal` | Měsíční prémie v Kč. Hodnota nesmí být záporná. |

Přepište metodu `CalculatePay()` tak, aby vracela součet základní mzdy a měsíční prémie. Metodu `IncreaseSalary()` nepřepisujte.

### Ověření funkčnosti

Vytvořte zaměstnance a manažera se základní mzdou 30 000 Kč. Manažerovi nastavte prémii 5 000 Kč. Oběma zvyšte základní mzdu o 2 000 Kč a vypište jejich výslednou měsíční odměnu. Očekávané hodnoty jsou 32 000 Kč a 37 000 Kč.

## Příklad 3 – Produkty v obchodě

Vytvořte program pro výpočet ceny běžných a zlevněných produktů.

### Rodičovská třída `Product`

Vlastnosti:

| Název | Datový typ | Popis |
| --- | --- | --- |
| `Name` | `string` | Název produktu. |
| `Price` | `decimal` | Základní cena produktu v Kč. Hodnota nesmí být záporná. |

Metody:

- `PrintInfo()` – vypíše název produktu a jeho základní cenu do konzole.
- `GetFinalPrice()` – vrátí základní cenu produktu jako hodnotu typu `decimal`. Metodu umožněte přepsat.

### Odvozená třída `DiscountedProduct`

Třída bude dědit ze třídy `Product`.

Přidaná vlastnost:

| Název | Datový typ | Popis |
| --- | --- | --- |
| `Discount` | `decimal` | Výše slevy v procentech. Hodnota musí být v rozsahu 0 až 100 včetně. |

Přepište metodu `GetFinalPrice()` tak, aby vracela cenu produktu po započtení procentuální slevy. Základní cenu produktu přitom neměňte. Metodu `PrintInfo()` nepřepisujte.

### Ověření funkčnosti

Vytvořte běžný a zlevněný produkt se základní cenou 1 000 Kč. Zlevněnému produktu nastavte slevu 20 %. Vypište informace o obou produktech a jejich výsledné ceny. Změňte slevu pomocí setteru na 30 % a znovu vypište výslednou cenu zlevněného produktu.
