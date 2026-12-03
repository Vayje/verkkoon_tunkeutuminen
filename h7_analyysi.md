# H7 Analyysi

## a) Luntti 

Tiivistelmä, tai "cheatsheet" kurssin materiaalista. Jotta osio pysyy selkolukuisena, jaan sen kuuteen alaotsikkoon joissa analysoin viikottain vaihtuneita aiheita. 

### Ohjelmaradio
Kurssi alkoi tehtävällä jossa analysoitiin WebSDR-ohjelmaradiossa erilaisia signaaleja ja modulaatioita. Eräänlainen johdanto radiosignaaleihin, niiden leveyteen ja yleiseen teoriaan. Kun aallon taajuus kasvaa, tiedonsiirtokyky 
kasvaa sen myötä. Kun aallon pituus kasvaa, niin kasvaa myös kyky läpäistä "esteitä" sekä antennin koko suurenee. Ei ehkä ollut oma suosikkiosioni kurssista, koska websdr radiossa joutui kuuntelemaan paljon suhinaa. 

### Wireshark
Seuraavaksi kurssi siirtyi "kädet saveen" -osioon kun analysoimme wiresharkilla kaapattua liikennettä. Analyoimme liikenteestä TCP/IP pakettien neljää ensimmäistä kerrosta eli: 
- Link layer, Ethernet otsikko joka kuljettaa paketin nykyisestä pisteestä seuraavaan.
- Network layer, kertoo käytetyn internet protokollan esim. ipv4 tai ipv6. Tämä merkkaa pakettiin lähde- ja kohdeosoitteen.
- Transport layer, UDP protokolla joka ohjaa paketin oikeaan porttiin
- Application layer, esimerkiksi dns kyselyn suorittaminen.

Wiresharkilla pääsi myös hieman syvemmälle, kun selvitettiin materiaalissa käytettyä selainta pelkkien TCP pakettien avulla. Wireshark tarjoaa myös useita muita analysointiin tarkoitettuja lisätyökaluja esim. 
conversations josta näkee kuinka monta laitetta on kaapatussa materiaalissa ollut mukana, ja ketkä ovet jutelleet keskenään. 

### URH

Viikon tehtävien ytimessä oli URH, universal radio hacker, jolla analysoimme Karvisen tarjoamia materiaaleja. URH oli itselleni vaikein osio kurssista, kun en päässyt täysin jyvälle signaalien analyyseista, 
lähinnä siksi kun muokattavia speksejä analysointiin on runsaasti ja vähän päälle. URH:lla pystyy purkamaan signaaleja raakabiteiksi, josta pystyy päättelemään minkälaisesta modulaatiosta on kyse. Myös bittien pituuden pystyy laskemaan, kunhan on 
tarpeeksi tietoa annettuna etukäteen, koska URH ei pysty kaikkea tarjoamaan. 

### RFC & RFID

Seuraavaksi siirryttiin Lari Iso-Anttilan osioon kurssissa, ja keskityimme RFID laitteisiin sekä NFC skannailuun. Tutustuimme hieman skannattavien korttien tietoturvaan, ja niiden käyttämien APDU:n rakenteeseen. 
APDUa on kahta erilaista, komento APDU sekä vastaus APDU. Komento sisältää seitsemän kenttää: 
- Komentoluokka (CLA), kertoo kenelle ja millä säännöillä viesti on tarkoitettu.
- Komento (INS), joka on itse käsky (lue tai kirjoita).
- Parametrit 1-2 (P1-P2), joka antaa mahdolliset tarvittavat lisätiedot keskusteluun.
- LC, joka kertoo kuinka monta tavua dataa lähetetään.
- Data, itse lähetys esimerkiksi vaikkapa PIN-koodi.
- LE, kuinka monta tavua dataa lukija odottaa vastaukseksi enintään.

Vastaus APDU:ssa on vain kaksi kenttää: 
- Vastattava data (Data), pyydetty data
- SW1, kertoo tuloksen että onnistuiko datan lähetys, onko virheitä, onko varoituksia
- SW2, täydentää SW1, esim paljonko siirrettävää dataa on jäljellä ja mitä mahdollisia virheitä on tullut

### Verkkolabrat

Haastavin viikko tehtävien osalta. Ajoimme ARP-hyökkäys, TCP-spoofing ja ICMP-hijacking skriptejä suljetussa laboratorioympäristössä. ARPissa ujutettiin yksi virtuaalitietokone kahden muun yhteyden väliin, 
ja ohjattiin ykkös koneelta tarkoitettu liikenne kolmos koneelle, vaikka sen oli tarkoitus mennä kakkos koneelle. ICMP-hijackissa skripti saa kolmos koneen näyttämään itsensä kakkos koneelta, jolloin ykkös 
koneen pingatessa kakkosta, siihen vastaakin kone kolmonen. TCP-spooffissa skriptin avulla sai kone1-kone2 välisen liikenteen TCP paketit myös näkyviin kone kolmosessa. 

Lopuksi ajoimme vielä samassa labraympäristössä perinteistä DDos-hyökkäystä. Skriptin tarkoituksena oli lähettää useita ACK pyyntöjä, mutta ei kuitenkaan ikinä suorita kättelyä (yhteyden avaamista) loppuun, 
joten palvelin tukkeutuu keskeneräisistä ACK-pyynnöistä. 

### Wifi

Tällä viikolla suoritin Wifi Challenge Lab hakkerointiharjoituksia. Virtuaaliympäristössä oli erilaisia yhteyksiä, joita pääsi analysoimaan airodump komennolla. Komento paljasti esimerkiksi erilaisia yhteyksiä, reitittimiä, 
niiden MAC-osotteita, kanavia sekä salausmenetelmiä. Tuon viikon tehtävät olivat erityisen haastavia, kun teoriaa ei varsinaisesti käyty läpi. Viikon pääpointti oli kuitenkin Wifi verkkojen turvallisuus, ja 
demonstrointi siitä kuinka helposti wifi yhteyksiin pääsee käsiksi, ja miten paljon tietoa niistä saa irti. 

## b) Analysoi signaali

## Lähteet
1. https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu/
