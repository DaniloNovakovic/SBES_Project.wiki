PrimaryService moze da se startuje iz visual studia (debug-F5), a Client mora da se startuje iz `/bin/Debug/Client.exe` kao **drugi user**.

Potrebno je kreirati **3 Windows grupe** na racunaru:

    1. AlarmAdmin
    2. AlarmGenerator
    3. Reader

Pozeljno je kreirati i vise klijenata koji ce biti u ovim grupama, pa preko njih pokretati **Client.exe**.