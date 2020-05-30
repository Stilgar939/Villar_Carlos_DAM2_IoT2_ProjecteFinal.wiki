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

![LoRa Credentials](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_835.png)

 Allà pots mirar les credencials del dispositiu, per fer-ho has de entrar-hi dintre i agafar aquests tres camps

![LoRa Credentials](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_833.png)

Als dos ultims avanç de copiar la credencial has de clickar al boto remarcat en vermell per que canviï de base

Al versió **OTAA** a més de fer això també has de clickas a les dues fletches en horitzontal per cambiar de msb(most significant bit) a lsb(lest significant bit).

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

A la versió OTAA la manera que te de comunicar-se amb el gateway es diferent i mes segura, per tant aquest codi esta mes desenvolupat que l'anterior tot i que comparteixen part de codi. (la part del loop i del setup es comuna)


## NodeRed a LoRa
