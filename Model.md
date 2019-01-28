# Model
Abbiamo scelto di utilizzare MySQL (versione 8.0.5), database già utilizzato nel corso di Basi di Dati e che si presenta come un server stand-alone capace di sostenere più connessioni contemporanee a differenza di Apache Derby che nella versione embedded viene integrato nell’applicazione Java che lo utilizza. MySQL è inoltre supportato da Flyway come database su cui eseguire le migrazioni.

Presentiamo di seguito il diagramma ER della versione finale del nostro database.

![Database diagram](https://i.imgur.com/KfXPrei.jpg)

La struttura delle tabelle del database è replicata nei Java Bean (package ueb.shoppinglist.entities) che rappresentano le entità corrispondenti nel database. 
La connessione con il database viene instaurata tramite driver JDBC per MySQL al momento del deploy dell’applicazione. Ogni azione compiuta sul database avviene tramite questa unica connessione.
Dal punto di vista del codice Java, abbiamo deciso di implementare, per ogni risorsa, un Data Access Object, il quale gestisce l’accesso al database e il passaggio delle informazioni ottenute da esso verso il livello di controllo. Il modulo di Data Access Object è costruito tramite interfacce e rispettive implementazioni, in modo da permettere di cambiare il database mantenendo invariate le modalità di accesso ai dati da parte delle classi che hanno bisogno di accedere al model. Questo ha inoltre permesso di utilizzare dei DAO dummy, i quali restituiscono informazioni fittizie a chi li invoca e salvano i dati nella memoria dell’applicazione, dando l’impressione di un database già popolato. Grazie a questo abbiamo potuto procedere nello sviluppo dell’applicazione prima che fossero state scritte tutte le queries necessarie.
Nel processo produttivo abbiamo usato Flyway, un software da riga di comando che permette di fare migrazioni del database in modo che tutti avessimo sempre la stessa versione del database in locale.