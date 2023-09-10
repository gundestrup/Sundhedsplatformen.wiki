# Finde række / gruppe nr i SP 2023
Epic -> hjælp -> help desk rapporter -> Link til rapport og printgruppe assistent -> "Vis rapport- og printgruppe-ID'er " / "Skjul rapport og printgruppe-ID'er "

# Hente data ind med flow
ASA: @FLOW(1600100283:1)@ -> ASA:  <br/>
ASA: @FLOW(1600100283::1)@ -> ASA: En i øvrigt rask patient<br/>
ASA: @FLOW(1600100283:::1)@ -> ASA: ASA klassifikation: En i øvrigt rask patient<br/>
ASA: @FLOW(1600100283::::1)@ -> ASA:  <br/>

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


# Find række ID / FLO ID
Har skiftet navn fra<br/>
ROW ID til idag<br/>
FLO ID hvor værdien står i [ ] yderst til højre<br/>



