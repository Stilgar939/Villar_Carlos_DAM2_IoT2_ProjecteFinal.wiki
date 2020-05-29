| Continguts        |
| ------------- |
|  [2.1 Definició del sistema](https://github.com/Stilgar939/IoT2_ProjecteFinal/wiki/An%C3%A0lisi-del-sistema#21-definici%C3%B3-del-sistema)      | 
| [2.2 Establiment dels requisits](https://github.com/Stilgar939/IoT2_ProjecteFinal/wiki/An%C3%A0lisi-del-sistema#22-establiment-dels-requisits)      | 
| [2.3 Definició d'interfícies d'usuari](https://github.com/Stilgar939/IoT2_ProjecteFinal/wiki/An%C3%A0lisi-del-sistema#23-definici%C3%B3-dinterficies-dusuari) | 
| [2.4 Especificació del pla de proves](https://github.com/Stilgar939/IoT2_ProjecteFinal/wiki/An%C3%A0lisi-del-sistema#24-especificaci%C3%B3-del-pla-de-proves) | 

## 3.1. Arquitectura del sistema

A l'arquitectura del meu projecte es poden diferenciar clarament dos arquitectures, una que utilitza MQTTS i un altre que utilitza LoRa. A continuació explicaré el funcionament d'ambdues tot i que un cop rebudes les dades al NodeRed la resta es quasi igual.

**MQTTS:** 
Com podem observar abaix la placa IOT02 es subscriu als tòpics adients amb el broker que te asignat per tal de poder rebre i trametre dades, un cop al broker envia les dades al nodered, i, gracies al flux que estem utilitzant de NodeRed: 
![alt text](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_822.png "flux NodeRed")

Filtrem si es la nostra MAC (com ja he explicat amb anterioritat per evitar dades que no són nostres), i si es el tòpic adient, en cas afirmatiu agafa les dades i les tracta de diferent manera per adequar-se a l'arquitectura que estem explicant. Un cop las dades han estat tractades s'hi injecten al InfluxDB i el Grafana les agafa i les grafica i son enviades al bots per que es publiquin les dades. 

Hi ha dues formes de seleccionar les accions per les quals les dades s'enviaran dades, la primera directament desde el nodered, o desde el dashboard. Quan prems un botó, un switch o introdueixes un text s'envia un missatge i un topic que el codi de la placa IOT02 s'encarregarà de gestionar-lo i executar l'ordre que se li ha encomanat.

![alt text](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Diagrama%20MQTTS.png "Arquitectura MQTT")

**LoRa:**

En el cas de LoRa l'enviament de dades es mes dificil, no es poden enviar directament i han de pasar pel gateway en forma de bytes per tant tan el nodered com el codi a la placa han de tenir conversors, en aquest cas de Strings a Bytes.

Conversors ByteToFloat/String:

* Nodered:

```var tr = Buffer.from(msg.payload);```
* Arduino:
```void vSwap(byte* a, byte* b) {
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

Conversors String/FloatToByte:

* Nodered:
```function parseFloat2(str) {
    var float = 0, sign, order, mantiss,exp,
    int = 0, multi = 1;
    if (/^0x/.exec(str)) {
        int = parseInt(str,16);
    }else{
        for (var i = str.length -1; i >=0; i -= 1) {
            if (str.charCodeAt(i)>255) {
                console.log('Wrong string parametr'); 
                return false;
            }
            int += str.charCodeAt(i) * multi;
            multi *= 256;
        }
    }
    sign = (int>>>31)?-1:1;
    exp = (int >>> 23 & 0xff) - 127;
    mantissa = ((int & 0x7fffff) + 0x800000).toString(2);
    for (i=0; i<mantissa.length; i+=1){
        float += parseInt(mantissa[i])? Math.pow(2,exp):0;
        exp--;
    }
    return float*sign;
}

msg.payload = parseFloat2('0x'+msg.payload);
flow.set("Temp", msg.payload);

return msg;
```

* Arduino: 

```int ln = 0;
for (int i = 0; i < LMIC.dataLen; i++) {
    if (LMIC.frame[LMIC.dataBeg + i] < 0x10) {
       Serial.print(F("0"));
    }
    Serial.print(LMIC.frame[LMIC.dataBeg + i], HEX);
    str[i] = (char)LMIC.frame[LMIC.dataBeg + i];
    Serial.print(" ");
    ln++;
}
str[LMIC.dataLen] = '\0';
```

Un cop convertides les dades, es poden enviar i passen a traves de TheThingsNetwork des d'on poden ser monitoritzades, un cop enviades es reben al nodered on es gestionen adientment i s'injecten a la base de dades d'InfluxDB, el Grafana agafa les dades i els bots emeten els respectius missatges.

Alhora d'enviar el mètode es molt semblant, prems un trigger(boto, switch, etc...) es converteix a byte l'ordre donada passa a traves del gateway i TheThingsNetwork i la placaIOT2 gestiona l'ordre donada.
 
![alt text](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Diagrama%20LoRa.png "Arquitectura MQTT")

## 3.2. Revisió de casos d’ús

* ### 3.2.1. Elecció de les llicències més adequades.
   * MQTT: Royalty-free License.
   * LoRa: Free License
   * NodeRed: Apache License.
   * Grafana: Apache License.
   * InfluxDB: MIT License.

* ### 3.2.2. Requisits d’implantació.

Els requisits d'aquest sistema ja han estat degudament explicats al punt 1.3 de l'estudi de viabilitat

[Enllaç als requisits](https://github.com/Stilgar939/IoT2_ProjecteFinal/wiki/Estudi-de-viabilitat#13-definici%C3%B3-dels-requisits-del-sistema)

## 3.3. Persistència de dades

La persistència de dades que te el meu projecte es una base de dades gestionada per InfluxDB a on es guarden les dades del BME280 (Temperatura, Humitat i Pressió Atmosfèrica) i que Grafana recull per poder fer una grafica de aquestes dades.

Les raons per haver escollit aquest gestor de bases de dades es perquè permet i te optimitzat les insercions cada poc temps i les cerques, motius pels quals en recol·lector de dades meteorològiques es exactament el que es necessita. 

InfluxDB tampoc te dependències externes i el seu llenguatge es semblant al SQL. Una de les desaventatges mes grans es que un cop posada un tipus de dada a una taula no es pot introduir un altre tipus, per tant si intentes introduir "15.96" i 15.96 des de flows diferents et donarà una excepció que no diu quin es el problema, si es desconeix aquest funcionament pot ocasionar pèrdua d'hores de treball i mals de cap.