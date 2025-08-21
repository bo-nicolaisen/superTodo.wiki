# Kode beskrivelse
funktioner variabler og data struktur for min toDo app

## Flowcharts
Du kan finde flowcharts [**HER**](https://www.figma.com/board/xMeQynZLcqX1pbYHT2akSW/todo-app-flowcharts?node-id=0-1&t=Lp6eFWlkTocEdhg8-1)

## Landing page

### initApp kræver data navn
* hent data i localStorage med det tilsendte navn
* send resultatat videre til evaluateData 

### evaluateData kræver at modtage data
* er der data
* ja: send data videre til buildLandingPage 
* nej: lav tomt data sæt, gem det og send det videre til buildLandingPage  

### buildLandingPage skal modtage data liste og skal kende liste visning dom elementet
* er listen tom
* ja:
* opret tekst element med teksten lav en ny liste
* tilføj elementet til liste visning dom elementet

* ellers:
* loop igennen liste og gør følgende med hvert element:
* opret en container til card.
* tilføj en tilføj klikfunktion til container der kalder showList med liste id
* tilføj tekst felt til navn

* indsæt edit ikon
* tilføj klikfunktion til edit ikon, som kalder editList med liste id

* indsæt slet ikon
* tilføj klikfunktion til slet ikon, som kalder deleteList med liste id

* tilføj container  til liste visning dom elementet



### editList skal bruge liste id







