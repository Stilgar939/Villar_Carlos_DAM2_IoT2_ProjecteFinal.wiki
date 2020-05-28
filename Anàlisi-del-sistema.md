| Continguts        |
| ------------- |
|  [2.1 Definició del sistema](https://github.com/Stilgar939/IoT2_ProjecteFinal/wiki/An%C3%A0lisi-del-sistema#21-definici%C3%B3-del-sistema)      | 
| [2.2 Establiment dels requisits](https://github.com/Stilgar939/IoT2_ProjecteFinal/wiki/An%C3%A0lisi-del-sistema#22-establiment-dels-requisits)      | 
| [2.3 Definició d'interfícies d'usuari](https://github.com/Stilgar939/IoT2_ProjecteFinal/wiki/An%C3%A0lisi-del-sistema#23-definici%C3%B3-dinterficies-dusuari) | 
| [2.4 Especificació del pla de proves](https://github.com/Stilgar939/IoT2_ProjecteFinal/wiki/Estudi-de-viabilitat#14-estudi-de-les-alternatives-a-la-soluci%C3%B3) | 

## 2.1 Definició del Sistema.

El sistema consta de varies tecnologies esmentades avanç. Al ser un projecte dedicat al control d'una placa IoT i dedicat al secor ensenyament consta de diversos codis i flows(NodeRed), que, tot i fer el mateix, funcionen de manera diferent , els tres codis que hi ha son ->

* MQTTS
* LoRa versió ABP
* LoRa versió OTAA

Amb aquests codis es trameten i es reben dades tal com: Llegir temperatura, humitat i pressió atmosfèrica, escriure missatges per pantalla, canviar d'estat un relé i apagar i encendre diferents LEDS. 

Un esquema general podria ser aquest: 

// Poner esquema

## 2.2 Establiment dels requisits

Els requisits d'aquest sistema ja han estat degudament explicats al punt 1.3 de l'estudi de viabilitat

[Enllaç als requisits](https://github.com/Stilgar939/IoT2_ProjecteFinal/wiki/Estudi-de-viabilitat#13-definici%C3%B3-dels-requisits-del-sistema)

## 2.3 Definició d'interficies d'usuari

En aquest projecte hi ha dues interfícies d'usuari. La primera un dashboard al nodeRed i l'altre l'Snap. Tot i que les versions de LoRa poden tenir dashboard al NodeRed en aquest projecte les interfícies gràfiques fetes estan pensades per els Codis MQTTS.

NodeRed: Amb una interfície intuitiva es pot controlar perfectament la placa IOT2, a les imatges es pot veure com amb diferents botons i switchs es poden controlar leds, mida de la lletra i text de la pantalla, recollir dades de l'LDR(nivell de llum), i la Temperatura, la humitat i la pressió. 

![alt text](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_808.png "DashBoard NodeRed")![alt text](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_809.png "DashBoard NodeRed Lectura")

I ara l'Snap: //Falta

![alt text](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_811.png "DashBoard Snap")

## 2.4 Especificació del pla de proves

En el codi Dashboard nodered he fet que el selector de text per defecte sigui Gran per tal que no hi hagi errors, si l'usuari escrivia un text sense escollir una mesura el text no s'imprimia per pantalla

![alt text](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_812.png "DashBoard NodeRed antiError")

Com el projecte esta plantejat en termes educatius esta pensat per que varies plaques funcionin alhora en una mateixa xarxa per tant per que els topics no es creuin entre ells s'agafa la MAC de la placa i s'insereix dintre del topic per que cada placa tingui un topic unic.

Per saber la MAC d'una placa es pot utilitzar aquesta web creada pel meu ponent Jordi Binefa.

[Saber la MAC](http://www.electronics.cat/mac_IoT-02/)

Aquest control d'errors es troba tant a l'Snap: 

![alt text](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_813.png "DashBoard Snap MAC")

Com al NodeRed: 

![alt text](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_814.png "DashBoard NodeRed MAC")

Podem apreciar que dintre d'aquesta funció et subscrius a topics utilitzant el msg.payload (que es el valor de la MAC)

![alt text](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_815.png "DashBoard Snap MAC")
