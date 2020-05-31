Les altres eines que utilitzo al projecte son influxDB, Grafana i dos bots, un a telegram i un altre a Mastodon. 

Que son InfluxDB i Grafana han estat explicades a [aquest apartat](https://github.com/Stilgar939/Villar_Carlos_DAM2_IoT2_ProjecteFinal/wiki/Estudi-de-viabilitat).

## InfluxDB

Per poder utilitzar els nodes de InfluxDB a nodered primerament han de ser configurats. Per configurar-los necessites el nom de la taula, en cas que s'intenti inserir en una taula que no existeix el propi sistema la crea per evitar errors.

![InfluxDB](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_903.png) 

i el servidor, que es configura afegint el host(en aquest cas localhost), el port, quina base de dades esta utilitzant i l'usuari i contrasenya.

![InfluxDB](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_902.png) 

un cop configurat s'escriu la taula a la qual es desaran les dades. Temperatura, Humitat i Pressió:

![InfluxDB](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_901.png) 

I si mirem dintre de l'influxDB podrem observar les dades

![InfluxDB](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_911.png) 

un cop inserides a InfluxDB anem a veure com podem graficar-les amb Grafana

## Grafana

Per començar Grafana esta allotjat al port 3000 i un cop allà s'ha de configurar la base dades

![InfluxDB](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_913.png) 

Allà crearem una connexió a  base de dades InfluxDB on la connectarem amb la base de dades Iot2 on estan els valors de Temperatura, Humitat i Pressió, afegirem que volem que es te que identificar el programa quan vol extreure dades i afegirem l'usuari i la contrasenya adients.

![InfluxDB](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_914.png) 

Un cop ja ha estat configurada la base de dades anem als dashboards on crearem un de nou per poder graficar les dades. Afegim un panell nou i a dintre escollim la connexió que hem creat prèviament i escollim la taula que es mirarà, en aquest cas Temperatura, però també es tindrà que fer per a les altres dues mesures.

![InfluxDB](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_915.png) 

Això només es per que agafi les dades, per que les mostri de la manera que nosaltres volem hem de configurar la par de visualització per que es visualitzin amb linies conectades has de posar el swtich d'a dalt a la dreta a encès, i escollir l'opció connected, després pots canviar les unitats de mesura, afegir una llegenda on pots posar màxims, mínims, mitjana entre d'altres coses 

![InfluxDB](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_916.png) 

![InfluxDB](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_917.png) 

un cop fetes les configuracions pertinents et quedarà un dashboard on es graficaran les tres mesures

![InfluxDB](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_912.png) 

## BOTS

Utilitzarem els bots per notificar a aquella xarxa social les mesures preses pel BME280. El flux del nodered es aquest:

![Telegram Bot](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_907.png) 

 
### Telegram

Per poder fer un bot de telegram anem a fer us d'un Bot anomenat Bot Father, has de parlar-li, afegir una comanda de `/newbot` i introduir el nom i el nom d'usuari del teu bot, un cop fet això et crearà el bot i et donarà un token per poder controlar-lo

![Telegram Bot](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_899.png) 

Un cop ja tenim el token ja podem anar al nodered a configurar el node de telegram, afegim al flux un Telegram Sender i configurem el bot on hem d'afegir el nom del bot i el token que ens va donar el bot Father

![Telegram Bot](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_905.png) 

Un cop preparat el node hem de preparar el missatge per que Telegram pugi rebre-ho correctament, per fer això creem una funció que afegeix el missatge, el tipus de informació a enviar i l'id, l'id camvia segons si l'envies a un xat privat o a un grup, en aquest cas utilitzarem un grup així que la manera de aconseguir l'id es diferent, aqui l'has d'aconseguir de la url, són els números que apareix al final

![Telegram Bot](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_918.png) 

amb això ja podem muntar la funció, afegim el text, el tipus de missatge i l'id que acabem da'aconseguir.

![Telegram Bot](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_904.png) 

un cop fet això ja podem enviar el missatge i el grup el rebrà perfectament 

![Telegram Bot](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_900.png) 

### Mastodon

Per fer el bot de mastodon es necessari instal·lar una biblioteca a python anomenada Mastodon, es pot fer a traves del pip3

`pip 3 install Mastodon.py`

un cop fet això necessitarem uns tokens per poder fer funcionar el bot de Mastodon, des de el terminal anem a python i escruirem aquesta comanda 

`Mastodon.create_app('NOM_APP', sopes=['read','write'], api_base_url="https://botsin.space")`

un cop introduïda aquesta comanda ens retornarà 3 tokens que haurem d'anotar. Hem de dir al flux de NodeRed que execuiti un codi python quan sigui necessari, per això agafem un node de execució i afegim on s'executara, en aquest cas a python3.5 i on es l'arxiu .py

![Mastodon Bot](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_907.png) 


Ara hem de crear un codi Python que s'executarà cada cop que el nodeRed rebi l'ordre. El codi de python Mastodon es aquest:

![Mastodon Bot](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_910.png) 

En aquest codi es fan les importacions pertinents, a una llista s'afegeixen els tres tokens, després s'agafa el missatge que s'ha rebut a través de NodeRed, s'adapta per que quedi bonic, es crea una instancia de Mastodon i es fa un toot del missatge. Podem observar que s'ha fet el toot correctament al nostre mur de Mastodon

![Mastodon Bot](https://github.com/Stilgar939/IoT2_ProjecteFinal/blob/master/WikiSRC/Selecci%C3%B3n_908.png) 
