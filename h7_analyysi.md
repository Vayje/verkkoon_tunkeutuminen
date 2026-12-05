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

Tehtävän tarkoituksena on analysoida signaali käyttäen jotain uutta työkalua ja nauhoitetta, joita ei ole tähän mennessä vielä kurssin aikana käytetty. 
Löysin tekoälyn (Claude sonnet 5.5) avustuksella githubista repositorion, jossa oli useampi rtl_433 näyte, ja valitsin sieltä itselleni alecto sääanturin näytteen. Työkaluksi valikoitui inspectrum. Työkalun asennus onnistui komennolla "sudo apt install inspectrum".  

Kun näyte oli ladattu ja työkalu asennettu, siirryin avaamaan näytteen komennolla "inspectrum g001_433.92M_250k.cu8".  
<img width="1918" height="679" alt="kuva" src="https://github.com/user-attachments/assets/dc73935e-5108-4a05-a8db-02635cb544ea" />  

---  

Koska työkalu, ja oikeastaan radiosignaalit yleisesti ovat iselleni täysin hepreaa, niin käytin analysoinnin tukena edelleen Clauden Sonnet 5.5 -tekoälymallia. Signaalinäytteeen auki saatuani säädin hieman asetuksista FFT sizeä sekä Power min/max palkkeja kunnes erotin selkeitä pulsseja signaalissa ja zoomasin niihin. Kysyin vielä tekoälyltä selityksen, mitä nuo säädetyt mittarit käytännössä tekevät, mutta en vieläkään ymmärtänyt.  

<img width="1918" height="933" alt="Näyttökuva 2026-12-05 112938" src="https://github.com/user-attachments/assets/67d74c8c-3db3-4034-84a7-4579480c5fc7" />  

---  

Sääanturi lähettää tietoa vilkuttamalla radiosignaalia päälle ja pois, ja se näkyy tasaisena värähtelynä signaalissa. Punaiset kohdat signaalissa on hetkiä jolloin anturi on päällä, ja mustat välit ovat niitä hetkiä kun se on pois päältä. Tästä voisi päätellä että se on OOK/ASK -modulaatio. Päätin vielä varmistaa väitteen rtl_433 työkalulla.  

<img width="957" height="871" alt="Näyttökuva 2026-12-05 114907" src="https://github.com/user-attachments/assets/05c46e34-8beb-491d-9fed-d27b0519ae08" />  

---  

Yhteenvetona voisin sanoa, että työkalun valinta oli ehkä vähän heikko. Inspectrum on laajahko ja vaikean käyttöliittymän omaava työkalu, ja en saanut oikein tekoälyn avullakaan siitä mitään irti. Radiosignaalit tuntuvat hieman haastavilta, ja pään seinään hakkaamisen tahto kasvaa kun linux crashailee kuormittavan työkalun ansiosta. URH käveli tästä kurssista voittajana pihalle inspectrumin yli. 

---  

## Lähteet
1. https://terokarvinen.com/verkkoon-tunkeutuminen-ja-tiedustelu
2. https://github.com/merbanan/rtl_433_tests/blob/master/tests/alecto_ws_1200/01/g001_433.92M_250k.cu8. Ladattu 5.12.2026
3. Claude Sonnet 5.5 -tekoälymalli
