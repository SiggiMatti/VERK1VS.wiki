5.1 **Pushbutton (Digital Input)**
1. Ef þú lætur viðnámið í 5V þá er alltaf kveikt á ljósinu nema ef þú heldur inni takkanum, þá slokknar á því.
2. Pinni tvö þarf að vera tengdyr við jörð því annars væri allt öfugt þá væri kveikt á ljósinu þangað til að maður ýtir á takkann.
3. Kóðinn breyttur er sýndur í vídjóinu sem ég skila inn á innu.

5.2 **Potentiometer (Analog Input)**
1. ADC stendur fyrir analog digital converter tekur gildi frá analog pinna á milli 0V og 5V og breytir því í digital merki sem að eru tölur frá 0-1023. ADC notar voltin frá analog til að reikna út digital gildin á milli 0-1023.
2. 

5.3 **Using the Serial monitor**
1. Baud merkir hversu hratt upplýsingar eru færðar og 9600 baud þýðir að serial portið getur fært 9600 bita á hverri sekúndu. Einn baud er einn biti. Ef þú breytir gildinu þá ertu bara að minnka hversu hratt upplýsingar eru færðar sem að þú vilt oftast ekki gera.

5.4 **Photoresistor (Analog Input)**
1. Við byrjum á analog write til að breyta ljósstyrknum á LEDinu síðan segjum við 9 til að segja við hvaða pinna LEDið er tengt við. Við notum síðan map til að breyta ljósstyrknum á LEDinu byggt á því hvaða gildi er á milli 0-1023. Við notum tölurnar á bilinu 0-1023 því að analog breytir rafstraumnum í tölu þar á milli. Hinar tölurnar þurfa að vera á bilinu 0-255 því að ef það er á 0 þá er slökkt á LEDinu en ef það er á 255 þá er það á fullri birtu.