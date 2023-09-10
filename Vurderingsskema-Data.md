# Finde række / gruppe nr i SP 2023
Epic -> hjælp -> help desk rapporter -> Link til rapport og printgruppe assistent -> "Vis rapport- og printgruppe-ID'er " / "Skjul rapport og printgruppe-ID'er "

# Hente data ind med flow
ASA: @FLOW(1600100283:1)@ -> ASA:  <br/>
ASA: @FLOW(1600100283::1)@ -> ASA: En i øvrigt rask patient<br/>
ASA: @FLOW(1600100283:::1)@ -> ASA: ASA klassifikation: En i øvrigt rask patient<br/>
ASA: @FLOW(1600100283::::1)@ -> ASA:  <br/>

#FLOWXTID
FLOWEXTID[VurderingsskemaEksterneID'er:Tidspunkt:SkjulLabel:MineData:Fagområder:KunGemte

Dette SmartLink har følgende brugerindtastede parametre:<br/>
1. VurderingsskemaEksterneID'er - (Påkrævet) En semikolonsepareret liste over den eksterne ID-type for rækker/grupper i vurderingsskema og ID-par (kommasepareret) du ønsker at se data for.<br/>
2. Tidspunkt - Bestemmer, hvilken tidskolonne der findes data fra. Du kan indtaste "SIDST" for de senest gemte data, "FØRST" for at se de første gemte data, eller et specifikt tidspunkt, fx "0700", i 24-timers format. Ved indtastning af et specifikt tidspunkt vil både gemte og afventende værdier vises, uanset hvad parameteren KunGemte er sat til. Standardværdien er "SIDST".<br/>
3. SkjulLabel - Bestemmer, om rækkelabels vises. Lad denne parameter være tom eller sæt den til "0" for at vise rækkelabels. Sæt denne parameter til noget andet end "0" for at skjule labels. Denne parameter ignoreres, hvis et gruppe-ID i vurderingsskema eller mere end ét række-ID for vurderingsskema er angivet i den første brugerindtastede parameter.<br/>
4. MineData - Bestemmer, hvilke data trækkes ind. Sæt denne parameter til "1" for at trække data ind fra ressourcer, der har samme fagområde som den aktuelle bruger. Indtast "2" for kun at trække den aktuelle brugers dokumentation ind. Parameter 4 og 5 er kumulative, så data vises, hvis det lever op til en betingelse i hvilken som helst parameter. Men hvis parameter 4 er sat til "0" eller efterladt tom, og den aktuelle brugers fagområde ikke er angivet i parameter 5, udelades den aktuelle brugers data.<br/>
5. Fagområder - En kommasepareret liste over post-ID'er for ressourcefagområder. Trækker kun data ind, der dokumenteres af ressourcer med fagområder, der er angivet i denne parameter.<br/>
6. KunGemte - Bestemmer, om der vises afventende data. Sæt denne parameter til "1", hvis du ønsker at skjule afventende data. Hvis parameter 2 er angivet til et fast tidspunkt, inkluderes afventende data uanset denne indstilling.<br/>
<br/>
Eksempler:<br/>
.FLOWEXTID[1 afleverer indtastningen fra gruppe 1 i vurderingsskema.<br/>
.FLOWEXTID[5:SIDST afleverer den seneste indtastning for række 5 i vurderingsskema.<br/>
.FLOWEXTID[5:FØRST afleverer den første indtastning fra række 5 i vurderingsskema.<br/>
.FLOWEXTID[5,6:0800 afleverer vurderingsskemaindtastningerne for rækkerne 5 og 6 kl. 8 om morgenen.<br/>
.FLOWEXTID[5::1 afleverer vurderingsskemaindtastningen for række 5 uden en label og linjeskift.<br/>
.FLOWEXTID[5:SIDST::1 afleverer den seneste indtastning for række 5 fra en ressource med den samme fagområde som dig.<br/>
.FLOWEXTID[5:FØRST::2 afleverer den første indtastning for række 5 fra den aktuelle bruger.<br/>
.FLOWEXTID[5:SIDST:::1 afleverer den seneste indtastning for række 5 fra en ressource med fagområdet 1.<br/>
.FLOWEXTID[5:FØRST::1:1 afleverer den første indtastning i indtastning i vurderingsskema for række 5 fra enhver ressource med samme fagområde som den aktuelle bruger eller enhver ressource med disciplinen 1.<br/>
.FLOWEXTID[1:::::1 afleverer den senest gemte indtastning fra gruppe 1 i vurderingsskema.<br/>

# Med Vurderingsskema dato
Eksempler:<br/>
.VURSKEMAERDATO[1 afleverer indtastningen fra gruppe 1 i vurderingsskema.<br/>
.VURSKEMAERDATO[5:SIDST afleverer den seneste indtastning for række 5 i vurderingsskema.<br/>
.VURSKEMAERDATO[5:FØRST afleverer den første indtastning fra række 5 i vurderingsskema.<br/>
.VURSKEMAERDATO[5,6:0800 afleverer vurderingsskemaindtastningerne for rækkerne 5 og 6 kl. 8 om morgenen.<br/>
.VURSKEMAERDATO[5::1 afleverer vurderingsskemaindtastningen for række 5 uden en label og linjeskift.<br/>
.VURSKEMAERDATO[5:SIDST::1 afleverer den seneste indtastning for række 5 fra en ressource med den samme fagområde som dig.<br/>
.VURSKEMAERDATO[5:FØRST::2 afleverer den første indtastning for række 5 fra den aktuelle bruger.<br/>
.VURSKEMAERDATO[5:SIDST:::1 afleverer den seneste indtastning for række 5 fra en ressource med fagområdet 1.<br/>
.VURSKEMAERDATO[5:FØRST::1:1 afleverer den første indtastning i indtastning i vurderingsskema for række 5 fra enhver ressource med samme fagområde som den aktuelle bruger eller enhver ressource med disciplinen 1.<br/>
.VURSKEMAERDATO[1:::::1 afleverer den senest gemte indtastning fra gruppe 1 i vurderingsskema.<br/>

Dette SmartLink har følgende brugerindtastede parametre:<br/>
1. Vurderingsskemapost-ID'er - (Påkrævet) En kommasepareret liste over de rækker/gruppe-ID'er i vurderingsskema, du vil se data for.<br/>
2. Tidspunkt - Bestemmer, hvilken tidskolonne der findes data fra. Du kan indtaste "SIDST" for de senest gemte data, "FØRST" for at se de første gemte data, eller et specifikt tidspunkt, fx "0700", i 24-timers format. Ved indtastning af et specifikt tidspunkt vil både gemte og afventende værdier vises, uanset hvad parameteren KunGemte er sat til. Standardværdien er "SIDST".<br/>
3. SkjulLabel - Bestemmer, om rækkelabels vises. Lad denne parameter være tom eller sæt den til "0" for at vise rækkelabels. Sæt denne parameter til noget andet end "0" for at skjule labels. Denne parameter ignoreres, hvis et gruppe-ID i vurderingsskema eller mere end ét række-ID for vurderingsskema er angivet i den første brugerindtastede parameter.<br/>
4. MineData - Bestemmer, hvilke data trækkes ind. Sæt denne parameter til "1" for at trække data ind fra ressourcer, der har samme fagområde som den aktuelle bruger. Indtast "2" for kun at trække den aktuelle brugers dokumentation ind. Parameter 4 og 5 er kumulative, så data vises, hvis det lever op til en betingelse i hvilken som helst parameter. Men hvis parameter 4 er sat til "0" eller efterladt tom, og den aktuelle brugers fagområde ikke er angivet i parameter 5, udelades den aktuelle brugers data.<br/>
5. Fagområder - En kommasepareret liste over post-ID'er for ressourcefagområder. Trækker kun data ind, der dokumenteres af ressourcer med fagområder, der er angivet i denne parameter.<br/>
6. KunGemte - Bestemmer, om der vises afventende data. Sæt denne parameter til "1", hvis du ønsker at skjule afventende data. Hvis parameter 2 er angivet til et fast tidspunkt, inkluderes afventende data uanset denne indstilling.<br/>

# Find række ID / FLO ID
Har skiftet navn fra<br/>
ROW ID til idag<br/>
FLO ID hvor værdien står i [ ] yderst til højre<br/>



