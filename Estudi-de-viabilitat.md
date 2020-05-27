# _**Estudi de viabilitat**_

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

In Europe, LoRa operates in the 863 to 870 MHz Frequency Band
In the United States, LoRa operates in the 902 to 928 MHz Frequency Band
In Asia, LoRa operates in the 923 MHz Frequency Band
In South Korea, LoRa operates in the 920 to 923 MHz Frequency Band
In India, LoRa operates in the 865 to 867 MHz Frequency Band


* **TheThingsNetwork:** [The Things Network](https://www.thethingsnetwork.org/) es un backend que et permet monitoritzar les dades que pasen a traves del gateway.

* **Arduino:** Arduino es un IDE que permeteix programar en el àmbit IoT

* **NodeRed:** 

* **Snap:** 

* **Grafana:** 

* **InfluxDB:** 

***

## **1.2 Estudi de la situació actual**

***
## **1.3 Definició dels requisits del sistema**

El sistema necessita diverses tecnologies\*: 

**IoT2:**

* Una placa Iot2

**LoRa:**

* GateWay LoRa
* Antena per poder comunicar-te amb el GateWay(la placa IoT2 ja la porta incorporada)

**Arduino.**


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

* _AdafruitIO:_

* _Prometheus:_

* _Graphite:_

**Alternatives a InfluxDB ->**

* _MySQL:_

* _PostgreSQL:_

* _SQLite:_

**Alternatives a NodeRed ->**

* _n8n.io:_

* _ioBroker:_

**Alternativa a Arduino ->**

* _Platform.io:_

**Alternativa a LoRa ->**

* _SigFox:_ 

***

## 1.5 Valoració de les alternatives 

***

## 1.6 Selecció de la solució

