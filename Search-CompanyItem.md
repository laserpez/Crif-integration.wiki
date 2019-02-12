### Descrizione dell'oggetto CompanyItem.

Un array di istanze di questo oggetto viene restituito dalla chiamata [`CompanySearch`](Search).

Questo un esempio di risposta:

```
[
  {
    "Position": 1,	// Posizione della company nella lista dei risultati
    "Ranking": 96.06,	// Ranking (percentuale di corrispondenza del dato trovato sull’input)
    "CompanyName": "FABBRI 1905 SPA",
    "CrifNumber": "IT950E0303S0001",
    "DunsNumber": "",	// Numero DUNS
    "ActivityDescription": "LAVORAZIONE E CONSERVAZIONE DI FRUTTA E DI ORTAGGI (ESCLUSI I SUCCHI DI FRUTTA E\nDI ORTAGGI)",
    "Address": "VIA EMILIA PONENTE 276",
    "Town": "BOLOGNA",
    "Zipcode": "40132",
    "ProvinceCode": "BO",
    "AtecoCode": "1039",
    "AtecoDescription": "Lavorazione e conservazione di frutta e di ortaggi (esclusi i succhi di frutta e di ortaggi)",
    "ProvinceDescription": "Bologna",
    "Region": "EMILIA-ROMAGNA",
    "TAXcode": "00281980375",	// Codice fiscale
    "VATCode": "00281980375",	// Partita IVA
    "CCIAA": "bo",		// Provincia CCIAA
    "REA": "11180",		// Numero REA
    "LegalFormCode": "AU",			// Codice forma giuridica, [a](#legalformcode-e-legalformdescription)
    "LegalFormDescription": "Societa' ...",	// Descrizione forma giuridica
    "UnitTypeCode": "S",			// Codice tipo unità locale
    "UnitTypeDescription": "Sede",		// Descrizione tipo unità locale
    "CompanyStatusCode": "R",			// Codice stato della company
    "CompanyStatusDescription": "Registrata",	// Descrizione stato della company
    "ActivityStatusCode": "A",			// Codice dello stato attività
    "ActivityStatusCodeDescription": "Attiva",	// Descrizione dello stato attività
    "FlagNewsAvailable": true,			// Indica se nel report sono presenti ritagli stampa.
    "FlagPaymentInfoAvailable": true,		// Indica se collegate all’azienda sono presenti informazioni di pagamento.
    "LastBalanceDate": "2017-12-31T00:00:00",	// Data dell’ultimo bilancio (se depositato)
    "FlagBelongToAGroup": true,			// Flag di appartenenza ad un gruppo
    "TradeStyle": [],				// Insegne
    "FlagPa": "0"				// Indica se l'azienda è una Pubblica Amministrazione
  }
]
```
Per quanto riguarda `FlagNewsAvailable` e `FlagPaymentInfoAvailable`, sono da considerarsi per il momento _out of scope_.

### Domini dei campi
- [`LegalFormCode`](#legalformcode-e-legalformdescription)
- [`LegalFormDescription`](#legalformcode-e-legalformdescription)
- [`UnitTypeCode`](#unittypecode-e-unittypedescription)
- [`UnitTypeDescription`](#unittypecode-e-unittypedescription)
- [`CompanyStatusCode`](#companystatuscode-e-companystatusdescription)
- [`CompanyStatusDescription`](#companystatuscode-e-companystatusdescription)
- [`ActivityStatusCode`](#activitystatuscode-e-activitystatuscodedescription)
- [`ActivityStatusCodeDescription`](#activitystatuscode-e-activitystatuscodedescription)

### LegalFormCode e LegalFormDescription 

| LegalFormCode | LegalFormDescription  |
| -------------: | -----|
|AA|SOCIETA' IN ACCOMANDITA PER AZIONI
|AC|ASSOCIAZIONE
|AE|SOCIETA' CONSORTILE IN ACCOMANDITA SEMPLICE
|AF|ALTRE FORME
|AI|ASSOCIAZIONE IMPRESA
|AL|AZIENDA SPECIALE DI ENTE LOCALE
|AM|AZIENDA MUNICIPALE
|AN|SOCIETA' CONSORTILE IN NOME COLLETTIVO
|AP|AZIENDA PROVINCIALE
|AR|AZIENDA REGIONALE
|AS|SOCIETA' IN ACCOMANDITA SEMPLICE
|AT|AZIENDA AUTONOMA STATALE
|AU|SOCIETA'  PER AZIONI CON SOCIO UNICO
|AZ|AZIENDA SPECIALE
|CC|CONSORZIO CON ATTIVITA' ESTERNA
|CE|COMUNIONE EREDITARIA
|CF|CONSORZIO FIDI
|CI|SOCIETA' COOPERATIVA A RESPONSABILITA ILLIMITATA
|CL|SOCIETA' COOPERATIVA A RESPONSABILITA LIMITATA
|CM|CONSORZIO MUNICIPALE
|CN|SOCIETA' CONSORTILE
|CO|CONSORZIO
|CR|CONSORZIO INTERCOMUNALE
|CS|CONSORZIO SENZA ATTIVITA' ESTERNA
|CZ|CONSORZIO DI CUI AL DLGS 267/2000
|DI|IMPRESA INDIVIDUALE
|EC|ENTE PUBBLICO COMMERCIALE
|ED|ENTE DIRITTO PUBBLICO
|EE|ENTE ECCLESIASTICO
|EI|ENTE IMPRESA
|EL|ENTE SOCIALE
|EM|ENTE MORALE
|EN|ENTE
|EP|ENTE PUBBLICO ECONOMICO
|ER|ENTE ECCLESIASTICO CIVILMENTE RICONOSCIUTO
|ES|ENTE DI CUI ALLA L.R. 21-12-93, N.88
|FI|FONDAZIONE IMPRESA
|FO|FONDAZIONE
|GE|GRUPPO EUROPEO DI INTERESSE ECONOMICO
|IC|ISTITUTO DI CREDITO
|ID|ISTITUTO DI CREDITO DI DIRITTO PUBBLICO
|IF|IMPRESA FAMILIARE
|IR|ISTITUTO RELIGIOSO
|LL|AZIENDA SPECIALE DI CUI AL DLGS 267/2000
|MA|MUTUA ASSICURAZIONE
|OC|SOCIETA' COOPERATIVA CONSORTILE
|OO|COOPERATIVA SOCIALE
|OS|SOCIETA' CONSORTILE COOPERATIVA A RESPONSABILITA' LIMITATA
|PA|ASSOCIAZIONE IN PARTECIPAZIONE
|PC|PICCOLA SOCIETA' COOPERATIVA
|PF|PERSONA FISICA
|PS|PICCOLA SOCIETA' COOPERATIVA A RESPONSABILITA' LIMITATA
|RR|SOCIETA' A RESPONSABILITA' LIMITATA A CAPITALE RIDOTTO
|RS|SOCIETA' A RESPONSABILITA' LIMITATA SEMPLIFICATA
|SA|SOCIETA' ANONIMA
|SC|SOCIETA' COOPERATIVA
|SD|SOCIETA' EUROPEA
|SE|SOCIETA' SEMPLICE
|SF|SOCIETA' DI FATTO
|SG|SOCIETA' COOPERATIVA EUROPEA
|SI|SOCIETA' IRREGOLARE
|SL|SOCIETA' CONSORTILE A RESPONSABILITA' LIMITATA
|SM|SOCIETA' DI MUTUO SOCCORSO
|SN|SOCIETA' IN NOME COLLETTIVO
|SO|SOCIETA' CONSORTILE PER AZIONI
|SP|SOCIETA' PER AZIONI
|SR|SOCIETA' A RESPONSABILITA' LIMITATA
|SS|SOCIETA' COSTITUITA IN BASE A LEGGI DI ALTRO STATO
|ST|SOGGETTO ESTERO
|SU|SOCIETA' A RESPONSABILITA' LIMITATA CON UNICO SOCIO
|SV|SOCIETA' TRA AVVOCATI
|SZ|SOCIETA' NON PREVISTA DALLA LEGISLAZIONE ITALIANA
|XX|NON PRECISATA

### UnitTypeCode e UnitTypeDescription
| UnitTypeCode | UnitTypeDescription |
| -------------: | -----|
|S |Sede
|SL|Sede Legale
|UL|Unita’ Locale

### CompanyStatusCode e CompanyStatusDescription
| CompanyStatusCode | CompanyStatusDescription |
| -------------: | -----|
|R|Registrata|
|C|Cancellata|

### ActivityStatusCode e ActivityStatusCodeDescription

| ActivityStatusCode | ActivityStatusCodeDescription |
| -------------: | -----|
|A|Attiva|
|CANC|Cessata|
|I|Inattiva|
|S|Sospesa|
|INC|In chiusura|
