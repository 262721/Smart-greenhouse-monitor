
# Chytrý skleník

### Členové týmu
* Vítek Borovka
* Václav Javůrek
* Jakub Kotačka

---
## Postup instalace

1. **Hardwarové zapojení:**
   * Propojte všechny komponenty (senzor BME280, OLED displej SH1106, joystick, tlačítka, relé moduly a NeoPixel pásek) s **Raspberry Pi Pico W** podle [Blokového schématu](#blokové-schéma).
   * Zapojte spínací obvod pro 12 V ventilátor s N-MOSFET tranzistorem 2N7000, rezistory a ochrannou diodou 1N4148 podle [Schématu realizace spínání ventilátoru](#realizace-spínání-ventilátoru). (Pozn.: pro správnou funkci zařízení je nutné propojit GND napájecího zdroje s GND mikrokontroleru)
   * Před připojením napájení zkontrolujte polaritu 12 V zdroje pro ventilátor a správné zapojení 3,3 V / 5 V napájecích větví.

2. **Příprava Raspberry Pi Pico W a nahrání modulů:**
   * Do adresáře mikrokontroleru nahrajte ze složky `moduly/` tyto podpůrné knihovny:
     * [`bme280.py`](moduly/bme280.py) (komunikace se senzorem teploty a vlhkosti)
     * [`sh1106.py`](moduly/sh1106.py) (ovladač OLED displeje)
     * [`gpio_devices.py`](moduly/gpio_devices.py) (obsluha tlačítek)
     * [`wifi_utils.py`](moduly/wifi_utils.py) (správa Wi-Fi připojení – nutné pouze pro síťovou verzi)
     * [`config.py`](moduly/config.py) (konfigurační soubor – nutné pouze pro síťovou verzi)

3. **Nastavení Wi-Fi a cloudu (pro verzi s Wi-Fi):**
   * Otevřete soubor [`config.py`](moduly/config.py) nahraný v Pico W a vyplňte přihlašovací údaje k vaší místní Wi-Fi síti:
     ```python
     SSID = "NAZEV_VASI_WIFI"
     PSWD = "HESLO_K_WIFI"
     THINGSPEAK_KEY = "VAS_WRITE_API_KEY"  # volitelné, pro odesílání dat do cloudu
     ```

4. **Nahrání a spuštění finálního programu:**
   * Ze složky `programy/` nahrajte do Raspberry Pi Pico W zvolenou variantu řídicího programu:
     * [`main_wifi_LAN_Only.py`](programy/main_wifi_LAN_Only.py) – verze s lokálním webovým rozhraním a odesíláním dat na ThingSpeak
     * [`main_no_wifi.py`](programy/main_no_wifi.py) – verze pro čistě lokální provoz bez připojení k síti
   * Pro automatické spuštění zařízení ihned po připojení napájení uložte vybraný hlavní soubor přímo do paměti Pico W pod názvem **`main.py`** a desku restartujte.

## Základní vize projektu
Měření vlhkosti a teploty pomocí BME280

Zobrazování dat na OLED a pomocí WiFi připojení na server

Nastavování práhů pro teplotu a vlhkost pomocí joysticku

RGB LED k indikaci aktuálních funkcí

Ovládání větráku

Simulace topného tělesa a zvlhčovače pomocí relé 


## Seznam hardwarových komponentů

| Komponenta | Účel v projektu | Odkaz |
| :--- | :--- | :--- |
| **Raspberry Pi Pico W** | Řídicí mikrokontroler s WiFi | [Stránka součástky](https://pip-assets.raspberrypi.com/categories/686-raspberry-pi-pico-w/documents/RP-008312-DS-2-pico-w-datasheet.pdf) |
| **BME280** | Senzor teploty a vlhkosti (I2C) | [Stránka součástky](https://www.alldatasheet.com/datasheet-pdf/pdf/1132060/BOSCH/BME280.html) |
| **OLED displej** | Zobrazování naměřených a cílových hodnot | [Stránka součástky](https://dratek.cz/arduino-platforma/1978-0-96-i2c-oled-displej-0-96-128x64-zluty-modry.html?gad_source=1&gad_campaignid=17190055571&gbraid=0AAAAACVG_WcN12zaul8H1it_VvzY82czx&gclid=CjwKCAiAzp_YBhAJEiwASf8kHaf8aFN_GnqUJwFkXEIVuhzIZ_ozv6-NrM1MG3Is2BUpLwQ1A7_laxoCnTMQAvD_BwE) |
| **Joystick** | Nastavování prahových hodnot a barev | [Stránka součástky](https://manuals.plus/ae/1005005073051206) |
| **Ventilátor (12 V)** | Ochlazování / odvětrávání skleníku | [Stránka součástky](https://www.sunonusa.com/wp-content/uploads/2026/05/HA60151V4-1000U-A99-D06092600G-01-0-REF.pdf) |
| **NeoPixel Strip** | RGB LED indikace stavu | [Stránka součástky](https://www.laskakit.cz/en/led-pasek-neopixel-ws2812b-60led-m-ip30-5m-bily/?utm_source=google&utm_medium=cpc&utm_campaign=1_PMax_%5BCZ%5D_Top_tROAS_550&utm_id=18587021915&gad_source=1&gad_campaignid=21607691975&gbraid=0AAAAADPjitK7LgKpbm1zIEF-jsz7oPR4J&gclid=CjwKCAiAzp_YBhAJEiwASf8kHVnY1mypuouzHotWObc_o4AugHZN1VRcyJmDu7zR0r7AVb-Zt7iruhoC6xsQAvD_BwE#relatedFiles) |
| **Relé modul** | Spínání topného tělesa | [Stránka součástky](https://www.alldatasheet.com/datasheet-pdf/pdf/45765/SIEMENS/SRD00111Z.html) |
| **Tranzistor 2N7000** | N-MOSFET pro spínání ventilátoru | [Datasheet](https://datasheet4u.com/download/1134507/2N7000.html) |
| **Dioda 1N4148** | Ochranná antiparalelní dioda k ventilátoru | [Stránka součástky](https://www.alldatasheet.com/html-pdf/15021/PHILIPS/1N4148/245/1/1N4148.html) |
| **zdroj 12 V** | Napájení ventilátoru |
### Specifikace zdroje 12 V
odečteno ze zdroje
| Parametr | Hodnota |
| :--- | :--- |
| **Výrobce** | Minwa Electronics |
| **Model** | MW9115GS |
| **Typ zdroje** | Stabilizovaný síťový adaptér (do zásuvky) |
| **Vstupní napětí a příkon** | 230 V AC / 50 Hz (max. 43 W) |
| **Výstupní napětí (volitelné)** | 3 V / 4,5 V / 6 V / 7,5 V / 9 V / 12 V DC |
| **Max. výstupní proud** | 1,5 A (1500 mA) |
| **Max. výstupní výkon** | 18 W |

## Zapojení
### Blokové schéma
<img width="850" height="615" alt="image" src="https://github.com/262721/Smart-greenhouse-monitor/blob/main/obrazky/diagramDE2.drawio.png" />

### Realizace spínání ventilátoru
<img width="850" height="615" alt="image" src="https://github.com/262721/Smart-greenhouse-monitor/blob/main/obrazky/spinac_schema.jpg" />

Pro spínání ventilátoru byl využit N-MOSFET tranzistor 2N7000. Z datasheetu lze vyčíst maximální Ugs th = 3V, takže v případě přivedení log.1 (3.3V) na Gate dojde tak k dostatečnému otevření a sepnutí tranzistoru.

Pull-down rezistor R1 (5kΩ) zajišťuje uzemnění při prvotním startu zařízení a zabraňuje tak nechtěnému sepnutí tranzistoru.

Rezistor R2 (218Ω) omezuje proud kapacity hradla a chrání tak pin mikrokontroleru před proudovými špičkami.

Jako náhradní schéma ventilátoru pro simulaci byla použita sériová kombinace indukčnosti a rezistoru, které představují jeho reálné vlastnosti.

Antiparalelně k ventilátoru byla zapojeno dioda 1N4148. Tato dioda slouží k ochraně tranzistoru, neboť při vypínání dochází na cívce k uvolnění akumulované energie a vzniku napěťových špiček, které by mohly tranzistor poškodit. Dioda slouží k vybití toho proudu viz. simulace.

Bez diody

<img width="850" height="615" alt="image" src="https://github.com/262721/Smart-greenhouse-monitor/blob/main/obrazky/spinac_sim_bezdiody.jpg" />

S diodou

<img width="850" height="615" alt="image" src="https://github.com/262721/Smart-greenhouse-monitor/blob/main/obrazky/spinac_sim_dioda%20(1).jpg" />


## Software

### Logika programu

Program běží v jedné hlavní smyčce, která se opakuje přibližně každých 5 ms. V každém průchodu zkontroluje resetovací tlačítko a tlačítko joysticku, a pokud je na řadě, přečte joystick a senzor, vyhodnotí regulaci topení, ventilátoru i zvlhčovače (druhého relé) a podle potřeby překreslí displej. Stisk resetovacího tlačítka zobrazí hlášku na displeji, ukončí smyčku a v bloku "finally" vypne topení, ventilátor, zvlhčovač i LED pásek, zruší časovač a spustí program znovu od začátku.

Čtení joysticku řídí časovač, který se spouští každých 100 ms. Obsluha přerušení od časovače ale musí být co nejkratší, proto pouze nastaví příznaksample_due. Skutečnou práci pak udělá hlavní smyčka, jakmile příznak uvidí. Senzor BME280 se čte jednou za sekundu podle měření času pomocí ticks_ms, protože teplota ani vlhkost se nemění rychleji a častější čtení by jen zdržovalo smyčku.

Displej se nepřekresluje v každém průchodu, ale jen když se něco změnilo. K tomu slouží příznak needs_redraw, který se nastaví při stisku tlačítka, změně cílové hodnoty, novém měření nebo zapnutí či vypnutí topení, ventilátoru a zvlhčovače. Přenos celé obrazovky po I2C je totiž pomalý, a když se displej překresloval pořád, smyčka byla většinu času zaneprázdněná a program přehlížel stisky tlačítka. Pomohlo také zvýšení rychlosti I2C ze 100 kHz na 400 kHz, kdy je překreslení asi čtyřikrát rychlejší.

Joystick se ovládá takto: tlačítko přepíná čtyři režimy (teplota s krokem 1, teplota s krokem 0,1, vlhkost s krokem 1 a vlhkost s krokem 0,1). Osa X mění cílovou hodnotu vybraného režimu. Při vychýlení se hodnota změní hned, a pokud držíme páčku, pak znovu každých 300 ms, takže se hodnoty dají nastavovat přesně a nerostou příliš rychle. Hodnota se vždy omezí na povolený rozsah a zaokrouhlí na jedno desetinné místo, aby se nenasčítaly chyby desetinných čísel. Hodnoty z ADC se navíc průměrují z osmi čtení, aby šum nezpůsobil falešné pohyby.   Osa Y mění barvu NeoPixel pásku. Pohyb nahoru nebo dolů přepne na další nebo předchozí barvu (bílá, modrá, červená, zelená) a po poslední barvě následuje zase první. Jedno vychýlení způsobí jednu změnu, před další změnou se musí páčka vrátit do středu, jinak by se barvy při držení rychle „protáčely“.

<img width="850" alt="Diagram hlavní smyčky" src="https://github.com/262721/Smart-greenhouse-monitor/blob/main/obrazky/diagram_hlavni_smycky.jpg" />



### Verze programu

Verze bez WiFi [`main_no_wifi.py`](programy/main_no_wifi.py) funguje samostatně bez sítě. Teplotu a vlhkost měří BME280 a zobrazuje je na OLED displeji. Cílové hodnoty se nastavují joystickem (tlačítko přepíná mezi teplotou a vlhkostí s krokem 1 nebo 0,1, osa Y mění barvu NeoPixel pásku). Relé topení se zapne, když teplota klesne o 2 °C pod cílovou hodnotu, a vypne se o 2 °C nad ní, ventilátor pracuje zrcadlově. Zvlhčovač (relé na GP19) se zapne, když vlhkost klesne o 5 % pod cílovou hodnotu, a vypne se o 5 % nad ní. Program se spustí okamžitě a nepotřebuje WiFi ani soubory [`wifi_utils.py`](moduly/wifi_utils.py) a [`config.py`](moduly/config.py).

Verze LAN only [`main_wifi_LAN_Only.py`](programy/main_wifi_LAN_Only.py)  má všechny funkce předchozí verze a navíc se po startu připojí k WiFi a spustí webový server. IP adresa se na 3 sekundy zobrazí na OLED displeji a v prohlížeči na zařízení ve stejné síti se pak ukáže aktuální teplota, vlhkost, stav topení, ventilátoru a zvlhčovače a formulář pro nastavení cílových hodnot. Joystick i webová stránka mění stejné hodnoty. Stránka je dostupná pouze v místní síti (LAN) a nemá heslo. Pokud se WiFi nepřipojí, program běží dál jen s joystickem a o připojení se pokouší znovu. Navíc potřebuje soubory [`wifi_utils.py`](moduly/wifi_utils.py) a [`config.py`](moduly/config.py) (jméno a heslo WiFi a klíč THINGSPEAK_KEY). Každých 30 sekund program posílá data (teplotu, vlhkost a stav topení a ventilátoru) do cloudu na ThingSpeak, kde se zobrazují v grafech: https://thingspeak.mathworks.com/channels/3585859. Komunikace do cloudu je jednosměrná, Pico data jen odesílá a nic z cloudu nečte.

## Testování systému

Ověření správné funkce projektu probíhalo ve dvou fázích: nejprve byly otestovány jednotlivé hardwarové a softwarové bloky samostatně (dílčí testování), a následně byl proveden komplexní integrační test celého zapojeného skleníku.

### 1. Dílčí testování komponent

| Testovaná komponenta | Postup testování | Očekávaný a naměřený výsledek | Stav |
| :--- | :--- | :--- | :--- |
| **Senzor BME280 (I2C0)** | Čtení teploty a relativní vlhkosti v sekundových intervalech, následně zahřátí senzoru rukou a dýchnutí pro změnu vlhkosti. | Komunikace na adrese `0x76` (400 kHz) bez výpadků; hodnoty plynule reagují na změnu teploty i vlhkosti. | OK |
| **OLED displej SH1106** | Vykreslení aktuálních a cílových hodnot, indikátorů stavu (`HEAT`, `COOL`, `HUM`) a kurzoru výběru (`>`). | Displej na adrese `0x3C` se překresluje pouze při změně stavu (`needs_redraw`), nedochází k blikání ani k blokování hlavní smyčky. | OK |
| **Joystick a tlačítka** | Kontrola průměrování 8 vzorků ADC na osách X/Y, přepínání režimů tlačítkem (`GP22`) a resetu (`GP17`). | Změna hodnot probíhá plynule bez zákmitů (debouncing 20 ms); osa Y spolehlivě přepíná barvy až po návratu páčky do středu. | OK |
| **Spínání ventilátoru (2N7000 + 1N4148)** | Ověření v simulaci i na nepájivém poli při spínání 12 V ventilátoru signálem 3,3 V z pinu `GP18`. | Pull-down rezistor (5 kΩ) drží tranzistor při startu spolehlivě vypnutý; ochranná dioda 1N4148 bezpečně omezuje napěťovou špičku při vypnutí indukční zátěže. | OK |
| **Relé moduly (topení a zvlhčovač)** | Manuální sepnutí výstupů `GP16` (topení) a `GP19` (zvlhčovač) a kontrola spínání kontaktů. | Relé spolehlivě spínají bez resetování mikrokontroléru; při startu i po stisku resetu zůstávají ve vypnutém stavu. | OK |
| **NeoPixel LED pásek** | Rozsvícení všech 60 LED na pinu `GP2` a přepínání 4 přednastavených barev (bílá, modrá, červená, zelená). | Všechny diody svítí rovnoměrně s bezpečným jasem (`LEVEL = 40`), při ukončení programu (`finally`) pásek zhasne. | OK |
| **Wi-Fi, web server a ThingSpeak** | Připojení k lokální síti, změna cílových hodnot přes formulář v prohlížeči (`http://<IP>/set`) a kontrola zápisu do cloudu. | Změna z webu se okamžitě projeví na OLED displeji; data se každých 30 s ukládají do kanálu ThingSpeak (ID 3585859). | OK |

### 2. Finální testování celého systému

Po propojení všech komponent podle blokového schématu proběhlo finální testování celého zařízení v reálném provozu:

1. **Test startu a bezpečného stavu:**
   Po připojení napájení se všechny akční členy (topení, ventilátor, zvlhčovač) inicializovaly ve vypnutém stavu, NeoPixel pásek se rozsvítil bíle a na OLED displeji se zobrazila IP adresa zařízení.
2. **Test hysterezní regulace teploty a vlhkosti:**
   * **Topení:** Nastavením cílové teploty o více než 2 °C nad aktuální teplotu došlo k sepnutí relé topení a zobrazení indikátoru `HEAT`. Po dosažení prahu `target + 2 °C` relé vypnulo. V pásmu hystereze ($\pm 2\text{ }^\circ\text{C}$) nedocházelo k nežádoucímu cvakání relé.
   * **Chlazení (ventilátor):** Snížením cílové teploty o více než 2 °C pod aktuální teplotu se sepnul MOSFET 2N7000, roztočil se 12 V ventilátor a zobrazil se stav `COOL`. Po ochlazení pod `target - 2 °C` se ventilátor zastavil.
   * **Zvlhčování:** Při poklesu vlhkosti o více než 5 % pod cílovou hodnotu se sepnulo relé zvlhčovače (`HUM`) a vypnulo se po překročení `target + 5 %`.
3. **Test souběžného ovládání (joystick + webové rozhraní):**
   Byla ověřena synchronizace mezi hardwarovým ovládáním a webovou stránkou v místní síti (LAN). Změna cílových hodnot na webu se ihned propsala na OLED displej; stejně tak změna joystickem se po obnovení webové stránky správně zobrazila ve formuláři.
4. **Test odolnosti při výpadku Wi-Fi a resetu:**
   Při odpojení Wi-Fi routeru systém nezamrzl — lokální regulace i ovládání joystickem běžely dál bez přerušení a po obnovení sítě se Pico automaticky znovu připojilo. Stiskem tlačítka `RESET` (`GP17`) došlo k bezpečnému vypnutí všech výstupů a čistému restartu programu.






### 3. Plakát
<img width="850" height="1000" alt="image" src="obrazky/Plakat_MicroPython_A3-1.png" />





### 4. Video ukázka funkčního zařízení

Kliknutím na náhled spustíte video ukázku zapojeného chytrého skleníku v provozu:

[![Video ukázka chytrého skleníku](https://img.youtube.com/vi/xIzsr8pOVtk/hqdefault.jpg)](https://youtube.com/shorts/xIzsr8pOVtk?si=2B8rcJZ1iVivyCj0)


















