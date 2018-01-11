Im Moment gibt es 2 Routen im Backend:

* /combinedVisitsPerDay - aggregiert alle angefragten Daten und gruppiert sie nach Tag
mögliche Parameter: 

  startDate, endDate(String): Datum im Format: YYYY-MM-DD, default: alle verfügbaren Tage

  fields(cs-Strings): Datenfelder die aggregiert werden sollen, default: alle Datenfelder

  responseObjekt: { date: "YYYY-MM-DD", sum: Int }

* /maxInteractionsInInterval - aggregiert angefragte Daten für den angegebenen Zeitraum (zzt. immer pro Tag)
mögliche Parameter:

  startDate, endDate(String): Datum im Format: YYYY-MM-DD, default: alle verfügbaren Tage

  limit(int): Anzahl ausgegebener iTunes-Serien, default: 1

  fields(cs-Strings): Datenfelder die aggregiert werden sollen, default: alle Datenfelder

  responseObjekt: { date: "YYYY-MM-DD", sum: Int, download: Int, browse: Int, subscribe: Int, stream: Int, auto_download: Int }

Alle Parameter sind GET-Parameter und die Response Objekte befinden sich immer in einem Array.