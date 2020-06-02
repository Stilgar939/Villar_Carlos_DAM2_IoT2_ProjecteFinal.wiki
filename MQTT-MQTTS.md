Que es MQTT ja ha estat explicat a [aquest punt](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/wiki/Estudi-de-viabilitat#11-establiment-de-labast-del-sistema). MQTTS es exactament igual a MQTT però amb mesures de seguretat (S de security), per això el broker ha de estar configurat, i has de tenir un certificat, l'usuari i la contrasenya, en aquest cas les tenim i utilitzem el broker del meu professor ponent, Jordi Binefa. Per saber com aconseguir el certificat del teu broker click [aquí](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Documentacion%20MQTTS.pdf).

## MQTTS a Arduino:

Com ja hem comentat avanç es necessari un usuari, una contrasenya i un certificat, calen colocar-se al codi, en aquest cas en mqttCredentials.h.

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_873.png)

també es necessari posar els tòpics amb els quals es farà la connexió MQTT, en aquest cas els posarem al fitxer mqttTopics.h

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_874.png)

un cop fetes les preparacions per que el MQTT funcioni anem a fer un cop d'ull al codi principal:

Al setup preparem el Wifi, agafem la MAC per que la necessitarem pels tòpics, això esta fet per que no hi hagi tòpics iguals que derivin en rebre o trametre informació a desconeguts.

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_889.png)

també preparem la BME280 per trametre dades, la pantalla per poder printear i el MQTT, aquí es prepara el certificat, el port i el broker, també es prepara la funció receivedCallback que s'activarà quan es rebin dades.

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_876.png)

i la conexio MQTT on es conectara al broker utilitzant l'usuari i la contrasenya i es subscriurà a tots els tòpics

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_875.png)

 
i el loop que mirarà si la connexió es correcta a cada iteració i en cas que no ho sigui intentarà reconectar-se, també activarà la funció vSupervisingButtons que això comprova si els botons han canviat d'estat i en cas afirmatiu envia un missatge conforme ha estat premut.

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_890.png)

La part principal del codi es a la funció receivedCallback. Primerament es carrega el tòpic rebut i el payload rebut a variables locals i les printa al monitor serie. Ara comença a comprovar el tòpic, si es el topic_request_mac envia la MAC. 

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_877.png)

Amb els tòpics es pot gestionar tot el que pot fer la placa IOT02 des de apagar i encendre relés i LEDS

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_878.png)

fins escriure a la pantalla en diferents mides, enviar la LDR, la Temperatura, Humitat i Pressió Atmosfèrica 

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_879.png)

Quan s'executa el codi es connecta a la wifi i després a MQTT i ho imprimeix tot pel monitor serie

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_872.png)


## MQTT NodeRed:

Alhora de fer funcionar el NodeRed es neccesari saber quina es la MAC de la teva placa, per poder saber-ho tens una eina online desenvolupada per en Jordi Binefa:

[Com saber la teva MAC](http://www.electronics.cat/mac_IoT-02/)

Un cop ja saps la MAC de la teva placa has de injectarla al flux del nodeRed i configurar-ho per que cada cop que es desplegui el node s'injecti

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_880.png)

i es carreguin els tòpics a les variables de flux (variables disponibles a qualsevol lloc del flux)

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_883.png)

Ara enviarem i rebrem dades, per fer això primer s'ha de configurar el node MQTT al nodered on s'ha de colocar el topic, utilitzant la # en aquest cas per que agafi tot el que passi pel broker

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_891.png)

i es configura el broker escrivint la adreça, el port i si es MQTTS, com es aquest cas, es selecciona la casella i a l'apartat de Security s'introdueix l'usuari i la contrasenya

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_892.png)

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_893.png)


un cop fet això al receptor i al transmissor (el servidor es el mateix i no volem posar cap tòpic, hi anirà dintre del payload) anem a veure la resta del flux, començant per la recepció:

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_881.png)

Primerament quan es rep unes dades es comprova si la MAC es la teva, com ja he comentat amb anterioritat es per no rebre dades que no son teves, si es la teva MAC gestiona quin es el tòpic que s'ha rebut, en aquest cas hi ha si s'ha pres el botó I35, si s'ha demanat l'LDR o les dades del BME280.

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_882.png)

En el cas de l'LDR es transforma només en un numero per poderse visualitzar correctament i es enviat al Dashboard.

En el cas de les dades del BME280, primer es fa un split entre les tres (Temperatura, Humitat i Pressió)

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_895.png)

es transformen a float, per que la taula de l'influxDB treballa amb Floats i son inserits a l'influxDB i son mostrats al Dashboard

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_888.png)

Quan s'envien dades el flux es així:

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_885.png)

utilitzant botons, switches i insercions de text s'envien missatges i a les funcions s'insereix el tòpic adient, aquí un exemple del tòpic que s'insereix al msg quan es vol encendre o apagar el led blanc:

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_884.png)

i s'envia al broker sense cap tòpic, perque ja s'encarrega la placa IOT02 de comprovar si el missatge es per ell o no.

## Snap:

L'snap permet que usuaris que no tenen ni idea pugi fer servir la placa sense cap mena de problema o amb unes instruccions molt bàsiques, el codi Snap quan es executat es conecta al broker i es subscriu als tòpics, desprès **mentre es manté pressionat el boto IO0** s'ha de clickar al bloc de codi de la dreta, això agafara la MAC de la placa un cop fet això amb els trossos de codi a la part inferior es pot controlar la placa, per que envií dades, encengui o apagui LEDS, controli el relé, etc...

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_896.png)

Exemple de com funciona l'Snap:

[![Carregar Codi a la Placa IOT02](http://img.youtube.com/vi/gSruMDWyRiQ/0.jpg)](http://www.youtube.com/watch?v=gSruMDWyRiQ)


## NodeRed DashBoard:

El dashboard del nodeRed es una interfície gràfica que en aquest cas te dues parts ben diferenciades. 

La primera la part on es pot controlar la placa:

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_897.png)

Des d'aquí es pot controlar la placa demanar dades, encendre i apagar LEDS, el relé, enviar textos amb diferents mides...

i la segona part on es grafiquen les dades que es demanen a la placa

![MQTTS](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_898.png)

les maneres de graficar no son tant extenses ni potents com las de grafana, tot i que hi ha diverses maneres de graficar-les, però si busques una solució per no tenir que fer servir bases de dades ni altres programes es extremadament útil i amb una interfície simple es pot controlar sense cap mena de problemes la placa.
