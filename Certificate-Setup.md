Unutar `Common/Certificates` se nalaze sertifikati koji se koriste u projektu.

`.cer` predstavlja javni sertifikat, a `.pfx` privatni deo. U svrhu testiranja je password za svaki "ftn"

Potrebno je instalirati sve unutar `localmachine` (dvoklikom na sertifikate):
1. ReplicatorCA se instalira unutar  `Trusted Root Certification Authorities` foldera
1. `.cer` sertifikati se instaliraju unutar `TrustedPeople` a `.pfx` unutar `Personal`. (instalirati svaki)