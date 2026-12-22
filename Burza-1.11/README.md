# Banka a Burza 1.11 pro Minecraft Java 26.4.1

[Stáhnout balíček Banka a Burza 1.11](./Burza-RP-1.11.zip?raw=1)

Na serveru s pluginem Broker 1.11 přijmi při připojení balíček prostředků. Stačí běžný klient Minecraftu.

| Příkaz | Co otevře |
| --- | --- |
| `/investice` | Přehled s grafem, trh, portfolio a správu brokera |
| `/banka` | Dostupné peníze, spoření, platby, výpis, úvěry a společné účty |
| `/market` | Obchod s předměty |

## Jeden zůstatek

V `/banka` vidíš uprostřed **K dispozici**. Tuto částku můžeš utratit v obchodě, investovat nebo poslat dalšímu hráči. Při aktualizaci se ti jednou přičtou peníze z původního běžného účtu. Peníze uložené na spoření, na společných účtech a u brokera zůstávají zvlášť. Z dostupného zůstatku se nově platí i automatické splátky a daně.

- **Spořit** a **Vybrat úspory** přijímají částku nebo celé procento, třeba `1,5k`, `25 %` nebo `100 %`. Před potvrzením uvidíš nové zůstatky.
- Přes **Poslat** vyber připojeného hráče, zadej částku a zkontroluj jméno. Převod musíš potvrdit.
- **Výpis** zobrazuje bankovní pohyby. V **Úvěrech** najdeš půjčky, hypotéky a splátky. Přes **Společné** pozveš spoluhráče a můžeš hlasovat o výplatách.
- Když nepotvrdíš platbu do jedné minuty nebo se změní dostupná částka, zopakuj výběr.

## Investice

V **Přehledu** klikni na MINE, DIA, RDS nebo NTH vedle grafu. Přes **Hledat** najdeš další tituly podle symbolu, názvu nebo odvětví. Můžeš psát bez diakritiky. Graf a čas poslední kotace aktualizuješ kliknutím na graf či kruhovou šipku.

1. Klikni na **Obchodovat** a zadej částku, třeba `100k`, `1,5M` nebo `1B`.
2. Vyber **Koupit** či **Prodat**. Tlačítkem **Množství** můžeš místo částky zadat počet kusů.
3. Zkontroluj množství a cenu. U prodeje je částka horní hranicí výnosu. Burza zaokrouhluje dolů na celé kusy nebo setiny kryptoměny. Počet může dál snížit velikost pozice nebo dostupný objem.
4. Až potvrzením se pokyn odešle. U CFD v portfoliu otevřeš nabídku uzavření konkrétní smlouvy. CALL a PUT se vypořádávají při splatnosti.

V **Broker → Spravovat** najdeš strategii, výsledek, deník, pozice, výplaty, prodejní cíle a ovládání účtu. Fungují i zkratky `/broker`, `/burza` a `/portfolio`. Při odmítnutí balíčku se použije základní nabídka.

## Pro správce

ZIP obsahuje grafiku, model a písmo v prostoru `burza` včetně licenčních informací. Na serveru aktualizuj složku `assets/burza` v balíčku ChristmasWorld. Zachovej původní metadata hostitelského balíčku. Plugin Broker aktivuje grafické menu po potvrzení načtení balíčku serverem. Samostatnou instalací grafiky se obchodování nezapne.

SHA-256 souboru `Burza-RP-1.11.zip`

`ebe8b3b80951fad688b655ccc476a359cdaf11c3bc649e01adddd8c59fef650e`
