# Burza 1.10 pro Minecraft Java 26.4.1

[Stáhnout balíček Burza 1.10](./Burza-RP-1.10.zip?raw=1)

Na serveru s pluginem Broker 1.10 přijmi při připojení balíček prostředků. Stačí běžný klient Minecraftu.

| Příkaz | Co otevře |
| --- | --- |
| `/investice` | Přehled s grafem, trh, portfolio a správu brokera |
| `/banka` | Banku |
| `/market` | Obchod s předměty |

V **Přehledu** klikni na MINE, DIA, RDS nebo NTH vedle grafu. Přes **Hledat** najdeš další tituly podle symbolu, názvu nebo odvětví. Můžeš psát bez diakritiky. Graf a čas poslední kotace aktualizuješ kliknutím na graf či kruhovou šipku.

1. Klikni na **Obchodovat** a zadej částku, třeba `100k`, `1,5M` nebo `1B`.
2. Vyber **Koupit** či **Prodat**. Tlačítkem **Množství** můžeš místo částky zadat počet kusů.
3. Zkontroluj množství a cenu. U prodeje je částka horní hranicí výnosu. Burza zaokrouhluje dolů na celé kusy nebo setiny kryptoměny. Počet může dál snížit velikost pozice nebo dostupný objem.
4. Až potvrzením se pokyn odešle. U CFD v portfoliu otevřeš nabídku uzavření konkrétní smlouvy. CALL a PUT se vypořádávají při splatnosti.

V **Broker → Spravovat** najdeš strategii, výsledek, deník, pozice, výplaty, prodejní cíle a ovládání účtu. Fungují i zkratky `/broker`, `/burza` a `/portfolio`. Při odmítnutí balíčku se použije základní nabídka.

## Pro správce

ZIP obsahuje grafiku, model a písmo v prostoru `burza` včetně licenčních informací. Na serveru aktualizuj složku `assets/burza` v balíčku ChristmasWorld. Zachovej původní metadata hostitelského balíčku. Plugin Broker aktivuje grafické menu po potvrzení načtení balíčku serverem. Samostatnou instalací grafiky se obchodování nezapne.

SHA-256 souboru `Burza-RP-1.10.zip`

`b209c3aebf55e987bb2ed371686cec404cabf323afb04eb798a8beaf3459191d`
