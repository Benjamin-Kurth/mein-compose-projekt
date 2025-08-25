Reflexion
Denke über die folgenden Fragen nach, um dein Verständnis zu festigen:

Der entscheidende Moment: Was war der größte "Aha!"-Effekt für dich, als du die
Anwendung mit nur einem Befehl gestartet hast?

Der größte "Aha!"-Effekt ist, wenn man nach all der Vorbereitung einfach docker-compose up -d eingibt und plötzlich zwei voneinander abhängige Services gleichzeitig starten und miteinander kommunizieren. Es fühlt sich an wie Magie, dass aus einzelnen Code-Dateien eine funktionierende Anwendung entsteht, ohne dass man jeden Container einzeln starten oder Netzwerke manuell konfigurieren muss. Diese Einfachheit und Effizienz, eine komplexe Umgebung mit einem einzigen Befehl zu orchestrieren, ist wirklich beeindruckend.

Service-Kommunikation: Wie hat dein app-Container den redis-Container gefunden?
Welcher Teil der Konfiguration war dafür entscheidend?

Der App-Container hat den redis-Container über dessen Service-Namen gefunden. Der entscheidende Teil der Konfiguration war die Zeile in der index.js:

const client = redis.createClient({ host: 'redis', port: 6379 });

Hier wurde 'redis' verwendet. Docker Compose erstellt intern ein virtuelles Netzwerk für alle Services, die in derselben docker-compose.yml definiert sind. Innerhalb dieses Netzwerks können die Services einander über ihre Service-Namen als Hostnamen erreichen. Der app-Container kennt also den redis-Container, weil er in der docker-compose.yml als redis definiert ist.

Datenverlust: Was ist mit dem Zählerstand passiert, nachdem du docker-compose down
und danach wieder docker-compose up ausgeführt hast?

Nachdem docker-compose down und danach wieder docker-compose up -d ausgeführt wurde, ist der Zählerstand verloren gegangen.

Das liegt daran, dass der redis-Container bei jedem Neustart von Docker Compose neu erstellt wird. Ein Container ist standardmäßig efemär; das bedeutet, dass alle Daten, die er speichert und die nicht explizit auf ein Volume gemappt werden, beim Entfernen des Containers ebenfalls gelöscht werden. Da wir in unserer docker-compose.yml noch kein persistentes Volume für Redis definiert haben, startete Redis jedes Mal mit einem leeren Datensatz, und der Zähler wurde wieder auf 0 gesetzt.

Um Datenverlust zu vermeiden, müsste in der docker-compose.yml ein Named Volume oder ein Bind Mount für den redis-Service definiert werden.