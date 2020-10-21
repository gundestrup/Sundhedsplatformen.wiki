# SmartPhrase konvention
Det er vigtigt at du anvender en systematisk navngivning til dine smartphrases, da det ellers kan give problemer for andre hvis begynder at dele smartphrases<br/>
## Navnet
Du vil have en smartprase som hedder "footer" da du vil bruge den når du underskriver dit notat<br>
Den skal så hedde "lungesygdbfhfooter (lungesygd-dit speciale)bfh(dit hospital)footer(navnet)<br/>
Du kan så oprette et alias for din smartphrase som du så kalder "footer"<br/>
## Beskrivelse
SP laver en automatisk håbløs beskrivelse af din smartphrase<br/>
Jeg vil anbefale at du rettet den så den bliver kort og præcis<br/>
Du skal også skrive hvilke andre smartphrases som den er "anhængig af", se længere nede for en forklaring af dette.
# Vigtigt at vide m. SmartPhrases<br/>
Du kan hente alle data fra dagens eller seneste værdi fra alle ordinations ark ved at bruge.<br/>
@VURSKEMAER(1066)@ - Dette viser seneste værdi for variable 1066<br/>
@VURSKEMAERDATO(11)@ - Dette viser dagens værdi for variable 11<br/>
<br/>

# Vurderingsskema data

Se mere her 
https://github.com/gundestrup/Sundhedsplatformen/wiki/Vurderingsskema-Data

# ParaKlinik
Se også mere her Blodprøver (Resultat gennemgang)
https://github.com/gundestrup/Sundhedsplatformen/wiki/Blodpr%C3%B8ver

Du skal finde "basename" når du skal vise blodprøve resultater automatisk i din journal fx <br/>
@RESUSIDST[BASENAME:1@ - viser seneste værdi<br/>
iflg. vejl, burde du kunne bruge common name, component name osv, vt NPU koder, men intet virker!<br/>
<br/>
## NPU koder til blodprøver
@SENESTEPROC(NPU19748)@ virker (CRP)<br/>
Men den bruger dato, for hvornår kontakte er oprettet, ikke hvornår blodprøver er tager!
# Mikrobiologi
@mikro[xxxxxx]@	samt	@SENESTEPROC(10011)@<br/>
Du skal anvende "Order ID i Epic" for korrekte kode
<br/>
# Indhente andre smartphrases?
Du kan lave smart phrase "bidder" af information du bruger ofte, eller flere steder.<br/>
Det kan fx være hvordan du underskriver dit notat fx<br/>
## Oprette bidden
Du laver en smartphrase kaldet footer fx inden for lungemedicin på BFH (Bispebjerg Frederiksberg Hospital) dvs
"lungesygdbfhfooter"<br/>
Du skriver den tekst / kode som genbruges andre steder i smartphrasen<br/>
Du går en til den Smartphrase hvor "bidden" skal indsættes<br/>
skriver så @lungesygdbfhfooter@<br/>
Gemmer SmartPhrasen, men husker at opdatere beskrivelse af din SmartPhrase er afhængi af "lungesygdbfhfooter".<br/>
## Hvorfor oprette bidder?
Hvis I bestemmer jer for at fx jeres måde at underskrive notater på skal ændres<br/>
Behøver du kun at rette det i "lungesygdbfhfooter", så slår alle rettelsen igennem andre steder.
# Hvorfor skal jeg lave det på den måde?
Da du eller på ingen må kan finde en fejl, når du deler smartphrases med andre.<br/>
Da du skal dele smartphrasen samt alle de "bidder" din smartphrase er afhængig af<br/>
Hvis du ikke laver fx navner som beskrevet over for kan du resikere at andre har lavet ligende Smartphrases med samme navn, så kan I IKKE dele smartphrases