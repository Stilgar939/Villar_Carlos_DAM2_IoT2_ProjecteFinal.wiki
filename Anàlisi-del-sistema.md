| Continguts        |
| ------------- |
|  [2.1 Definició del sistema](https://github.com/Stilgar939/IoT2_ProjecteFinal/wiki/Estudi-de-viabilitat#11-establiment-de-labast-del-sistema)      | 
| [2.2 Establiment dels requisits](https://github.com/Stilgar939/IoT2_ProjecteFinal/wiki/Estudi-de-viabilitat#12-estudi-de-la-situaci%C3%B3-actual)      | 
| [2.3 Definició d'interfícies d'usuari](https://github.com/Stilgar939/IoT2_ProjecteFinal/wiki/Estudi-de-viabilitat#13-definici%C3%B3-dels-requisits-del-sistema) | 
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

NodeRed: 

![alt text](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_808.png "DashBoard NodeRed")![alt text](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_809.png "DashBoard NodeRed")

