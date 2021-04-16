## Recupero dati dal database 
Seguire i passi sotto riportati aprendo la cartella Html al seguente link: **https://github.com/gmartini-gobettivolta/raspb-ino.git**:
* Costruisce una stringa con l host e il nome del database
* Crea una connessione con il database aggiungendo il nome utente e la password
* Imposta alcune opzioni (uso delle eccezioni)
* Imposta la query di inserimento in una stringa aggiungendo i valori arrivati
* Comunica al server db di preparare la query
* Gli dice di eseguirla
* Se qualcosa non funziona viene eseguito il codice sottostante