# Burza, banka a market 1.12.1 pro Minecraft Java 26.4.1

[Stáhnout balíček pro hráče](./Burza-RP-1.12.1.zip?raw=1)

Na serveru s Brokerem 1.12.1 přijmi při připojení balíček prostředků. Stačí běžný klient Minecraftu.

| Příkaz | Co v něm najdeš |
| --- | --- |
| `/investice` | Grafy, trh, portfolio, osobního brokera a prodejní cíle |
| `/banka` | Dostupný zůstatek, úspory, převody, úvěry, společné účty a výpis |
| `/market` | Nabídky firem, vyhledávání zboží, sklad a týdenní nabídku |

## Nákup a prodej

1. Vyber titul, klikni na **Obchodovat** a zadej částku, třeba `50M`. Nebo použij **Množství** pro konkrétní počet kusů.
2. Vyber nákup, prodej, CFD nebo opci. U velkých ručních pokynů rozhodují dostupné zásoby, peníze a krytí burzy.
3. Pokud burza zvládne jen část, uvidíš částku i nevyužitý zbytek. Najeď na nabídku pro podrobnosti. **Zkontrolovat část** otevře samostatné potvrzení. Obnovení vyžaduje nový souhlas.
4. **S limitem** dovolí pohyb kurzu do 0,5 % a u opcí prémie do 2 %. Před kliknutím zkontroluj rozsah počtu a ceny. **Dle náhledu** zachová přísnější podmínky. Nabídka platí 15 sekund. Zpět ani obnovení nic nenakoupí.

Při uzavírání CFD se limit vztahuje na výplatu. CALL a PUT doběhnou do splatnosti. V portfoliu vidíš aktuální hodnotu pozic, částku za nákup najdeš v historii.

## Osobní broker

Na kartě **Broker** nastav vklad, riziko, úroveň a režim. Ve správě můžeš zadat cíl celého účtu nebo jednotlivé pozice. Pauza zachová otevřené obchody. **Ukončit a vybrat** spustí vypořádání i z pauzy. Ve správě zjistíš, na co broker čeká. Po výplatě použij **Nový vklad**.

## Trh a firmy

V marketu porovnáš ceny a zásoby jednotlivých dodavatelů. Zboží mohou nabízet také hráčské firmy. Týdenní nabídka má pevnou cenu a neomezené zásoby. Banka, investice a market používají společný dostupný zůstatek.

## Pro správce

ZIP obsahuje grafiku, model, písmo a licenční informace v prostoru `burza`. Pro společný balíček aktualizuj složku `assets/burza` v balíčku ChristmasWorld a ponech jeho metadata. Menu vyžaduje kompatibilní serverové pluginy. Pokud se balíček nenačte, zůstává k dispozici klasické menu.

SHA-256 souboru `Burza-RP-1.12.1.zip`

`477ffe080223662efedc1fd2a2e40b03e4560fdfe8a721d8da8d9e7ff873b9b5`
