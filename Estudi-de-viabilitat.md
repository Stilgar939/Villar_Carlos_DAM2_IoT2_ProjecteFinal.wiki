
| Continguts        |
| ------------- |
|  [1.1 Establiment de l'abast del sistema](https://github.com/Stilgar939/IoT2_ProjecteFinal/wiki/Estudi-de-viabilitat#11-establiment-de-labast-del-sistema)      | 
| [1.2 Estudi de la situació actual](https://github.com/Stilgar939/IoT2_ProjecteFinal/wiki/Estudi-de-viabilitat#12-estudi-de-la-situaci%C3%B3-actual)      | 
| [1.3 Definició del requisits del sistema](https://github.com/Stilgar939/IoT2_ProjecteFinal/wiki/Estudi-de-viabilitat#13-definici%C3%B3-dels-requisits-del-sistema) | 
| [1.4 Estudi de les alternatives a la solució](https://github.com/Stilgar939/IoT2_ProjecteFinal/wiki/Estudi-de-viabilitat#14-estudi-de-les-alternatives-a-la-soluci%C3%B3) | 
| [1.5 Valoració de les alternatives](https://github.com/Stilgar939/IoT2_ProjecteFinal/wiki/Estudi-de-viabilitat#15-valoraci%C3%B3-de-les-alternatives) | 
| [1.6 Selecció de la solució](https://github.com/Stilgar939/IoT2_ProjecteFinal/wiki/Estudi-de-viabilitat#16-selecci%C3%B3-de-la-soluci%C3%B3) | 

***
## 1.1 Establiment de l'abast del sistema

En el meu projecte he utilitzat les següents tecnologies: MQTTS, LoRa, TheThingsNetwork, Arduino, NodeRed, Snap, Grafana i InfluxDB. Totes les tecnologies software emprades són lliures, per tant, en un àmbit educatiu com esta enfocat aquest projecte es altament recomanable, per no dir indispensable, que les tecnologies siguin lliures. Ara donaré una explicació de les tecnologies emprades en aquest projecte:

* **MQTT/MQTTS:** MQTT(Message Queuing Telemetry Transport) es un protocol de missatgeria basat en TCP/IP que utilitza el sistema publicació/subscripció per comunicar tecnologies. Per poder fer la comunicació es necessari 
 un _broker_, un broker el que connecta qui a publicat el missatge i qui esta subscrit. Hi ha molts brokers gratuïts com poden ser hive o mosquitto però també pots tenir-ne un de privat, el funcionament es així, un client es subscriu a un tema(_Topic_) i quan algú en el mateix broker publica un missatge amb el mateix tema el client el rep.

* **LoRa:** LoRa(Long-Range) es una xarxa LPWAN(Low-Power Wide Area Network) que permet la comunicació mitjançant un gateway y el seu rang es, en cas d'areas urbanes uns 5km i en el cas de pobles o zones rurals 15km. Pel seu rang, entre d'altres qualitats, es una manera de comunicació dintre de Iot molt popular. El gateway pot ser una antena o pots adaptar dispoitius IoT per que serveixin com a [nanogateway](https://docs.pycom.io/tutorials/lora/lorawan-nano-gateway/). Las comunicacions via LoRa funcionen en freqüències diferents segons el area geogràfica en la que et trobes. Podem observar les diferencies en aquesta taula: 

| Area Geogràfica        | Freqüència           | 
| ------------- |:-------------:| 
| Europe      | 863-870 MHz| 
| United States      | 902-928 MHz | 
| Asia | 923 MHz      | 
| India | 865-867 MHz      | 

* **TheThingsNetwork:** [The Things Network](https://www.thethingsnetwork.org/) es un backend que et permet monitoritzar les dades que pasen a traves del gateway.

* **Arduino:** Arduino es un IDE que permeteix carregar codi i programar pel àmbit d'IoT.

* **NodeRed:** Node-RED és una eina de programació visual. Mostra visualment les relacions i funcions, i permet a l'usuari programar sense haver d'escriure una línia. Node-RED és un editor de flux basat en el navegador on es pot afegir o eliminar nodes i connectar-los entre si per tal de fer que es comuniquin entre ells.


* **Snap:** Es un software que te un alt nivell d'abstracció, per tant, permet a gent que no te alts coneixements en el àmbit de programació i/o informàtica pugi controlar un hardware.

* **Grafana:** Grafana es un software de visualització i anàlisi de dades. Et permet fer querys, posar alertes, graficar dades, etc...

* **InfluxDB:** InfluxDB es una base de dades, programada en Go, que permet la inserció de dades de manera rapida, continuada i en poc temps entre insercions.

***

## **1.2 Estudi de la situació actual**

Alhora de fer l'estudi de la situació actual he escollit diferents plaques que hi són ara mateix al mercat, totes poden fer les connexions adients. 

* [WhiteCat Board](https://whitecatboard.org/)

![Board](https://i.ytimg.com/vi/0O-LGh4O1yc/maxresdefault.jpg)

* [IOT_ttnCat](https://github.com/jordibinefa/IoT_ttnCat)

* [Arduino MKR WAN 1300](https://store.arduino.cc/arduino-mkr-wan-1300-lora-connectivity-1414)

* [PLB-IoT-I2C](https://github.com/jordibinefa/PLB-IoT-I2C):


* ttGO LoRa

![Board](https://ae01.alicdn.com/kf/H5fd8d07dd8cb42e8934a44644c5335f5r.jpg)

* ESP8266 Witty

![Board](https://protosupplies.com/wp-content/uploads/2019/02/ESP8266-Witty-Cloud-Module.jpg)

***
## **1.3 Definició dels requisits del sistema**

El sistema necessita diverses tecnologies\*: 

**IoT2:**

* Una placa Iot2

**LoRa:**

* GateWay LoRa
* Antena per poder comunicar-te amb el GateWay(la placa IoT2 ja la porta incorporada)

**Arduino**

* Biblioteques LMIC


_Les seguents tecnologies poden estar allotjades tant a la maquina host, com al núvol o a una VM:_

**MQTT/MQTTS:**

* Un broker MQTT

**Grafana:**
 
* Linux, Windows o macOS

* Un navegador per poder visualitzar les dades. Els navegadors que suporten grafana són: 
    * Firefox
    * Microsoft Edge
    * Safari
    * Chrome
    * Chromium
* Una base de dades des d'on es traurà la informació. Les bases de dades que Grafana suporta són:  
    * MySQL
    * PostgreSQL
    * SQLite


**NodeRed:**

* node.js

**Snap.**

**InfluxDB.**

***

\* _Les tecnologies que nomès tenen el seu nom l'únic requeriment es la seva instal·lació_

***

## 1.4 Estudi de les alternatives a la solució

_**Com alternatives he trobat:**_

**Alternatives a Grafana ->**

* _AdafruitIO:_ Molt semblant a grafana, les llibreries d'Adafruit son les emprades al codi arduino per agafar les dades del BME280, tot i que te una versió gratuita no es software lliure i te una versió de pagament. Més difícil d'utilitzar que Grafana tot i que te mes potencial.

* Chronograf:_ Chronograf es un software de visualitzacio de dades, aquest software esta desenvolupat per la mateixa empresa que InfuxDB. Permet començar el seu us d'una manera molt rapida ja que te diversos dashboards ja pre-fets.

**Alternatives a InfluxDB ->**

* _MySQL:_ Es un gestor de bases de dades que s'ha tornat extremadament popular, pot ser utilitzat en qualsevol tipus de entorn tot i que te les seves desavantatges, com per exemple si intentes introduir moltes dades en un període de temps curt el seu rendiment pot baixar.

* _PostgreSQL:_ Es un gestor de bases de dades que ofereix una alternativa a mySQL, tot i que manquen coses com un sistema de seguiment de errors.

* _SQLite:_ SQLite funciona d'una forma diferent a les bases de dades explicades amb anterioritat, SQLite utilitza un fitxer per emmagatzemar tant l'estructura com les dades i s'integra dins dels altres programes. Es extremadament ràpid a l'hora de llegir dades però molt lent per escriure'n. 

**Alternatives a NodeRed ->**

* _n8n.io:_ Extremadament semblant al NodeRed, pot set executat en local o al núvol, es open source, permet sincronitzar dades i automatitzar tasques. 

**Alternativa a Arduino ->**

* _Platform.io:_ PlatformIO es un plugin per a Visual Studio Code que permet tot el que pot fer l'IDE d'arduino però també l'us de biblioteques propies. 

**Alternativa a LoRa ->**

* _SigFox:_ El projecte de LoRa es un projecte de software lliure aixo fa que els GateWay els posin els propis usuaris o hagin de ser creats, això amb Sigfox no pasa, te una cobertura total a tota Europa, i per això es software propietari.

***

## 1.5 Valoració de les alternatives 

Un cop feta d'investigació sobre les diferents tecnologies que poden ser emprades en el projecte hi ha algunes solucions que podrien ser subsistides com poden ser Grafana o NodeRed. No obstant cada software diferent destaca en projectes diferents i poden no ser la millor opció en aquest cas, per exemple en aquest projecte InfluxDB no pot ser substituït per cap de les opcions esmentades avanç per la quantitat de dades i el temps en el qual s'introduiran.

***

## 1.6 Selecció de la solució

Les opcions que han sigut escollides han sigut per dues raons, la primera es el coneixement, totes les tecnologies, excloent LoRa(Otaa) han estat explicades a classe durant el curs escolar per tant no tenia que aprendre tecnologies noves tot i que he aprofundit el meu coneixement de manera molt gran en els camps alhora de fer el projecte, la segona raó, també molt importat son les llicencies, tot l'emprat durant aquest projecte es software lliure, i, tal com he exposat a dalt, aquest projecte esta basat en l'aprenentatge d'iot amb la placa IoT02 per tant que el software no sigui propietari es extremadament important. 
***
