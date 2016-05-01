**Multiwii**

***

Multiwii è un progetto francese basato su arduino. E'open source e ne esistono diverse tipologie. Noi usiamo  multiwii se v2.6. E' un controller di volo e il suo compito e mandare massaggi al controller elettronico di velocità (ESC) per mantenere in aria il quadricottero. 

**Raspberry**

***

La raspberry svolge un ruolo centrale. All'accensione crea una rete privata grazie a un server dhcp. La rete è priva di collegamento a internet e serve solo per far comunicare pi con lo smartphone. Avvia un [programma](https://github.com/matenoz/pimake/tree/master/multiwiiControll) in python che crea un websocket ossia una connessione permanente  tra server (raspberry) e client (app lato smartphone). Lo stesso programma gestisce il collegamento tramite usb tra raspberry e multiwii. Svolge la funzione fondamentale di inoltro dei comandi e informazioni che provengono dallo smartphone verso il multiwii.

** L'applicazione **

***
L'[app](https://github.com/matenoz/pimake/tree/master/quadcopterControl) è scritta in html/css/javascript con cordova, una tecnologia che consente di creare applicazioni con tecnologia web compatibile con android, ios. Sui dispositivi mobili appaiono come applicazioni native ma in realtà sono viste web.

**Schema**
![](http://isicast.dyndns.org/pimake/schema.png)