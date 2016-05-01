Per realizzare il quadricottero abbiamo utilizzato: 
* struttura a forma di X di diametro approssimativo di 45 cm (per garantire maggiore stabilità) con struttura centrale con due livelli per allocare batteria/scheda di distribuzione e raspberry/multiwii;
* 4 motori [Turnigy brushless motors](http://www.hobbyking.com/hobbyking/store/uh_viewItem.asp?idProduct=34224) quelli che abbiamo utilizzato noi;
* 4 controller elettronici di velocità [Hobbyking 30A ESC](http://www.hobbyking.com/hobbyking/store/__37254__Hobby_King_30A_ESC_3A_UBEC_EU_warehouse_.html) per regolare la velocità dei motori grazie alle informazioni ricevute dal controller multiwii;
* una batteria. Abbiamo usato [Turnigy 3S 3300mAh](http://www.hobbyking.com/hobbyking/store/__32627__Turnigy_nano_tech_3300mah_3S_25_50C_Lipo_Pack_EU_Warehouse_.html) per alimentare motori, multiwii e raspberry.
* [una scheda di distribuzione di potenza ](http://www.hobbyking.com/hobbyking/store/uh_viewItem.asp?idProduct=34528) per connettere i motori alla batteria;
* [connettori](http://www.hobbyking.com/hobbyking/store/__42051__Gold_Plated_Spring_Connector_3_5mm_10pair_20pc_EU_warehouse_.html) da 3,5 mm 20 maschio e 12 femmina per collegare motori e ESC;
* [connettori ](http://www.hobbyking.com/hobbyking/store/__36264__HXT_4mm_Gold_Connector_w_Protector_10pcs_set_EU_warehouse_.html)da 4,5 mm, un maschio e una femmina per sostituire quelli presenti nella scheda di distribuzione di potenza e collegarla alla batteria;
* 4 [eliche](http://www.hobbyking.com/hobbyking/store/uh_viewItem.asp?idProduct=46536) lenght=10,pitch=4,5;
* multiwii controller di volo per comandare i motori e distribuire la potenza. Abbiamo utizzato un multiwii crius se v2.6 con breakboard FTDI per il collegamento usb;
* [Raspberry Pi 2 Model B.](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/);
* [Pi Camera; Noir la nostra](http://it.farnell.com/raspberry-pi/rpi-camera-board/raspberry-pi-camera-board-5mp/dp/2302279);
* [wifi adapter](http://www.vilros.com/raspberry-pi/rasp-pi-acc/wifi-adapter.html) connette la raspberry e crea una rete wifi per consentire la comunicazione tra app dallo smartphone e raspberry;
* cavo BEC micro usb per alimentare la raspberry collegandola al multiwii. Ne abbiamo fatto uno noi ma ne esistono in commercio [vedi qui](http://www.alibaba.com/product-detail/USB-To-AV-Video-Output-5V_60235927638.html?spm=a2700.7724857.29.99.vSf7sl);