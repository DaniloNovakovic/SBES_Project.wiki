Unutar `Common/Certificates` se nalaze sertifikati koji se koriste u projektu.

`.cer` predstavlja javni, a `.pfx` privatni deo. U svrhu testiranja je `password` za svaki "**ftn**"

Potrebno je instalirati sve unutar **localmachine** (dvoklikom na sertifikate):
1. `ReplicatorCA` se instalira unutar  `Trusted Root Certification Authorities` foldera
1. `.cer` sertifikati se instaliraju unutar `TrustedPeople` a `.pfx` unutar `Personal`. (instalirati svaki)

### Optional bonus step

Pretpostavka je da windows korisnik/ci koji pokreću servise (Primary Service i Secondary Service) imaju pristup LOCAL_MACHINE\My folderu, međutim ako to nije slučaj potrebno je uraditi sledeće (koristeći [winhttpcertcfg](https://docs.microsoft.com/en-us/windows/win32/winhttp/winhttpcertcfg-exe--a-certificate-configuration-tool?redirectedfrom=MSDN) alat):
```cmd
 winhttpcertcfg -g -c LOCAL_MACHINE\My -s replicatorservice -a my_username
```
sa tim da za korisnika koji pokrece PrimaryService treba `replicatorclient` a za SecondaryService treba `replicatorservice`