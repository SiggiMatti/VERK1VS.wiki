5.1 **Pushbutton (Digital Input)**
1. Ef þú lætur viðnámið í 5V þá er alltaf kveikt á ljósinu nema ef þú heldur inni takkanum, þá slökknar á því.
2. Pinni tvö þarf að vera tengdur við jörð því annars væri allt öfugt, þá væri kveikt á ljósinu þangað til að maður ýtir á takkann.  
[Kóðinn fyrir verkefnið](https://github.com/SiggiMatti/VERK1VS/blob/master/potentiometer_analog_input_1/potentiometer_analog_input_1.ino)  
[Verkefnið í virkni](https://github.com/SiggiMatti/VERK1VS/blob/master/Pushbutton.MOV)

5.2 **Potentiometer (Analog Input)**
1. ADC stendur fyrir analog digital converter tekur gildi frá analog pinna á milli 0V og 5V og breytir því í digital merki sem að eru tölur frá 0-1023. ADC notar voltin frá analog til að reikna út digital gildin á milli 0-1023.
2. Ef að það er tengt eitthvað í analog pinna er oftast ö-1023 stöður en ef þú tengir digital pinna eru bara tvær stöður.  
[Kóðinn fyrir verkefnið](https://github.com/SiggiMatti/VERK1VS/blob/master/potentiometer_analog_input_1/potentiometer_analog_input_1.ino)  
[Verkefnið í virkni](https://github.com/SiggiMatti/VERK1VS/blob/master/Potentiometer.MOV)

5.3 **Using the Serial monitor**
1. Baud merkir hversu hratt upplýsingar eru færðar og 9600 baud þýðir að serial portið getur fært 9600 bita á hverri sekúndu. Einn baud er einn biti. Ef þú breytir gildinu þá ertu bara að minnka hversu hratt upplýsingar eru færðar.  
[Kóðinn fyrir verkefnið](https://github.com/SiggiMatti/VERK1VS/tree/master/using_the_serial_monitor2)  
[Verkefnið í virkni](https://github.com/SiggiMatti/VERK1VS/blob/master/serial_monitor.MOV)

5.4 **Photoresistor (Analog Input)**
1. Við byrjum á analog write til að geta breytt ljósstyrknum á LEDinu síðan segjum við 9 til að segja við hvaða pinna LEDið er tengt við. Við notum síðan map til að segja hvaða sensor við viljum skoða og svo breytum við tölunum frá 0-1023 til talna á bilinu 0 og 255 til að stjórna ljósstyrk LEDsins.

5.5 **Ultrasonic Distance Sensor**
1. Kóðinn breyttur svo að hann mælir bara cm [hér](https://github.com/SiggiMatti/VERK1VS/blob/master/ultrasonic_distance_sensor1/ultrasonic_distance_sensor1.ino)
2. Timeout fallið merkir fjölda míkrósekúnda sem að er beðið þangað til að púlsinn byrjar, sjálfgefna timeoutið er 1 nema maður breytir því.  
[Verkefnið í virkni](https://github.com/SiggiMatti/VERK1VS/blob/master/ultrasonic.MOV)

5.6 **Project 5: Mood Cue (servo motor)**
1. Það þarf að nota rafþétti því að hann minnkar strauminn því að ef að það er allt of mikill straumur að fara í gegnum t.d. LED þá eyðileggst það. Það sem þarf að ber að varast að þú notar réttan rafþétti því að ef að þú notar ekki réttan gæti það ekki virkað sem þú ert að gera eða eitthvað gæti eypileggst því þú ert ekki með nógu sterkan rafþéttir.
2. Servo motor er sérstök tegund af mótor sem að fer ekki í heilan hring en getur snúið sér á sérstakan stað og verið kyrr þar eins lengi og maður vill.

5.7 **Project 6: Light Theremin (hátalari og ljósviðnám)**
1. Verkhlutfall er brot af einu tímabili í merki eða kerfi sem er virkt.
2. Frequency er mælt með Hertz með því að mæla fjölda "alda" sem að koma hjá á hverri sekúndu til dæmis ef að ein sjóalda kæmi á hálfri sekúndu þá er það 2 öldur á sekúndu eða 2 Hertz.