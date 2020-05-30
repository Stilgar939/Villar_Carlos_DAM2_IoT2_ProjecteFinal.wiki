Que es LoRa ja ha estat explicat amb anterioritat a [aquest punt](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/wiki/Estudi-de-viabilitat#11-establiment-de-labast-del-sistema). Ara explicarem com funciona LoRa a la placa IOT02, els diferents modes i com funciona.

Es molt important que la freqüència sigui la mateixa que la teva zona geografia sinó no funcionarà.

## Classes de LoRa

LoRa poseeix tres classes diferents A, B i C. 

* **A:**  Quan es tramet dades fent un upLink s'obre una finestra de recepció que comprova dos cops, un cop al segon d'acabar am la transmisió i un altre a dos segons, si hi ha missatges nous la placa rep les dades i les gestiona de la manera que ha estat programada. Aqui es pot veure com funciona:

![Lora Class](https://www.thethingsnetwork.org/docs/lorawan/rx-window.png)


* **B:** La classe B funciona de la mateixa manera que l'A però amb la diferencia que te programat de manera periòdica que escolti si te missatges nous 

* **C:** La classe C esta escoltant SEMPRE que no esta trametent.

La placa IOT02 funciona amb la Classe A.

## Credencials: 

Per poder utilitzar LoRa, a qualsevol versió, son necessàries unes credencials que pots aconseguir a TheThingsNetwork, has de tenir acces a un gateway i crear-hi un device adintre (el dispositiu pot estar configurat tant amb ABP con OTAA, per defecte sera OTAA), això pot ser canviat a qualsevol moment a settings.

**ABP:**

![LoRa Credentials](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_835.png)

 Allà pots mirar les credencials del dispositiu, per fer-ho has de entrar-hi dintre i agafar aquests tres camps

![LoRa Credentials](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_833.png)

Als dos ultims avanç de copiar la credencial has de clickar al boto remarcat en vermell per que canviï de base

**OTAA:**

A la versió OTAA has d'agafar camps diferents, concretament aquests tres: 

![LoRa Credentials](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_856.png)

**IMPORTANT:** Cambiar els dos primer camps (a l'icona de les fletxes horitzontals) de MSB(Most Significant Bit) a LSB (Lest Significant Bit)

**LoRa ABP (Activation By Personalisation):** 

A l'ABP has de omplir aquests camps que hi son al lora_credentials.h 

![LoRa Credentials](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_834.png)

I el programa funciona de la següent manera:

Al setup: 

![LoRa Credentials](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_840.png)

al loop s'actualitzen les dades a cada volta

![LoRa Credentials](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_844.png)
 
i quan es prem el botó IO0 s'envien les dades del BME280 a traves de Lora. 

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_843.png)

Per poder trametre les dades primer s'han de transformar de float a byte per que pugin passar a traves del gateway, quan es prem el botó s'activa la funció ttnSend(), això agafa les dades, les transforma, les introdueix a un array de bytes i les tramet.

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_836.png)

les agafa utilitzant la funció ReadingBME, agafa la Temperatura, la humitat i la pressió. 

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_845.png)


un cop llegits els valors es transformen a bytes utilitzant aquestes funcions:

```
void vSwap(byte* a, byte* b) {
  byte byAux = *b;

  *b = *a;
  *a = byAux;
}
void float2Bytes(float val, byte* bytes_array) {
  // Create union of shared memory space
  union {
    float float_variable;
    byte temp_array[4];
  } u;
  // Overite bytes of union with float variable
  u.float_variable = val;
  // Assign bytes to input array
  memcpy(bytes_array, u.temp_array, 4);
  vSwap(&bytes_array[0], &bytes_array[3]);
  vSwap(&bytes_array[1], &bytes_array[2]);
}
```
cada mesura te una mesura de 4 bytes i s'introdueixen al array de bytes, un cop el byte ha estat satisfactòriament carregat s'envia l'array amb la funció LMIC_setTxData2, això fa que la funció onEvent s'activi.

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_837.png)

A la funció onEvent hi ha un switch, i alhora d'enviar el codi l'event activat es EV_TXCOMPLETE, i el codi imprimeix per pantalla que ha estat correctament enviat i comprova si hi ha algun missatge rebut. (A la versió OTAA es fa una gestió per el control de la placa) i al final de tot es programa una transmissió de dades per a 300 segons (5 minuts), la freqüència d'aquesta transmissió pot ser modificada canviant el valor de TX_INTERVAL, que ha estat definit al principi del codi.

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_839.png)

**Lora OTAA(Over The Air Activation):**

A la versió OTAA la manera que te de comunicar-se amb el gateway es diferent i mes segura, per tant aquest codi esta mes desenvolupat que l'anterior tot i que comparteixen part de codi. (la part del loop i del setup es comuna).

![LoRa](http://www.techplayon.com/wp-content/uploads/2018/10/LoRa-Call4.png)


Primerament s'agafen les credencials com s'ha explicat al principi de la pàgina i s'insereixen a les funcions per que es pugi fer una connexió satisfactòria.

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_846.png)

un cop fet això i es farà la petició al servidor i quan aquest retorni les claus saltarà el onEvent, a aquest event en concret guardarà i imprimirà per pantalla las claus.

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_849.png)

i l'impresió per pantalla: 

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/printer00.jpeg)

Alhora d'enviar dades funciona d'una manera quasi idèntica, però s'ha afegit un nou valor que dirà si l'últim cop que s'ha obert la finestra de recepció ha arribat algun missatge.

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_848.png)

En cas que un missatge arribes es tractaria amb aquesta part de codi: 

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/printer01.jpeg)


Aquesta part del codi mira si LMIC te alguna longitud, en cas que sigui 0 es que no hi ha missatge, si n'hi ha primer imprimirà per pantalla els bytes, la longitud i el missatge rebut.

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_849.png)

Després identifica si es tracta d'un numero o d'un text, en cas que es tracti d'un text escriurà a la pantalla el text rebut, en canvi si es un numero seguirà l'instrucció a fer executant aquesta funció:

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_851.png)

## NodeRed a LoRa

La part de NodeRed que te LoRa es quasi identica tant com per ABP com per OTAA, hi ha dues diferencies, la primera el device que s'utilitza i la segona que a la versió OTAA, com s'ha explicat avanç, hi ha un valor de mes, així que a la versió OTAA ha de ser tractat. Per explicar NodeRed a LoRa agafarem la versió OTAA.

**Configuració de node LoRa:**

Al node LoRa has d'afegir tres coses:

* 1. L'id del dispositu.

* 2. L'id de l'app

* 3. L'acces key

Totes tres poden ser trobades fàcilment a TheThingsNetwork.

Primer es crea l'app amb l'acces key i l'id

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_865.png)

i després es selecciona i s'afegeix el device id.

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_864.png)


**UpLink:**

La visió general de l'uplink(pujada de dades) es aquesta: 

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_863.png)

Primerament quan arriben unes dades passen per aquesta funció: 

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_859.png)

Que transforma les dades rebudes de bytes a String, un cop fet això s'envia l'String a una funció que divideix l'String en 4, 1 per cada valor (Temperatura, Humitat, Pressió, Missatge Rebut). La funció es aquesta:

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_860.png)

I s'envien totes les dades menys Missatge rebut, a una funció que les passa d'String a Float (això es per que l'influx DB treballi amb floats i no pas amb Strings). La funció de parse es aquesta:

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_861.png)

I s'insereix al InfluxDB, aquesta part continua al punt [4.3 NodeRed, Grafana i Bots.](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/wiki/NodeRed,-Grafana-i-Bots)

Al Debugger del NodeRed podem apreciar els canvis que es produeixen cada cop que passa per una funció i el resultat final

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_871.png)


**DownLink:**

Per fer DownLinks(baixada de dades) la versió LoRa no posseeix Interfície Gràfica (tot i que podria tenir-ne) i les insercions es faran directament des de el flow del NodeRed.

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_857.png)

L'inject que hem fet passa per una funció que transforma l'String que hem injectat a Bytes per que passin a traves del GateWay:

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_858.png)

Un cop transformat s'envia al gateWay utilitzant el node de Downlink

## TheThingsNetwork

Amb TheThingsNetwork podem mirar tot el que passi pel gateway si hi tenim acces (com es aquest cas). Anem a veure el que rep el GateWay.

* Quan es fa la petició OTAA: 

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_866.png)

* Quan la placa envia dades: 

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_867.png)

Podem mirar-hi a dintre -> 

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_868.png)

* Quan la placa rep dades: 

![LoRa](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_869.png)

