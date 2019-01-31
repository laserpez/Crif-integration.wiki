Il web service di CRIF da la possibilità di effettuare una ricerca anagrafica impresa

L’URL è https://dis.cribis.com/Search/2012-04-20/

```C#
// esempio di chiamata in C#

var transactionGuid = Guid.NewGuid();
string username = @"<username>", password = @"<password>";

var searchData = new CompanySearchData
{
    //TaxCode = "<tax code to search for>",
    //VATCode = "<vat code to search for>",
    CompanyName = "<company name to search for>",
    // following are mandatory field.
    FlagActiveOnly = true,
    FlagHQOnly = true,
    MaximumHits = 10
};

var response = searchClient.CompanySearch(
                                    username,
                                    password,
                                    transactionGuid.ToString(),
                                    null,
                                    searchData,
                                    out InquiryCompanyDetails inquiryDetails,
                                    out CompanyItem[] companyList);
```

il `transactionGuid` appena generato verrà riportato nella `response` della chiamata.

Maggiori dettagli sul parametro `searchData` sono disponibili [qui](Search-CompanySearchData).

La chiamata, oltre a restituire l'oggetto `response`, valorizzerà altri due oggetti: `inquiryDetails` e `companyList`. 

In sostanza il primo, `inquiryDetails`, riporta i valori che sono stati passati in ingresso con `searchData`, mentre `companyList` è l'elenco di società che corrispondono ai criteri di ricerca selezionati (se la chiamata ha avuto successo).

La chiamata ha avuto successo se la risposta è "OK":

```C#

if (response.Result.Code.Equals("OK"))
{
    // happy path here... 
}

```

[Qui](Search-CompanyItem) è possibile vedere il dettaglio dell'oggetto `CompanyItem`.

Qui invece è possibile vedere i possibili codici di errore in `response.Result.Code`:

|Codice|Severity|Message (en)|Messaggio (it)|
|------|--------|-------|---------|
|AU001|Error|Invalid UserID|UserID non valido
|AU002|Error|Invalid Password|Password non valida
|AZ002|Error|Product not authorized|Prodotto non autorizzato
|GE001|Fatal|System Error|Errore di sistema
|CS001|Error|At least one of the following fields is mandatory: Company Name, Tax Code, Vat Code, CCIAA and REA;|Almeno uno dei seguenti criteri di ricerca deve essere compilato: Denominazione, CF, PIVA, CCIAA e REA
|CS002|Error|If one of CCIAA and REA is not null, then both must be not null|Se uno fra CCIAA e REA è presente allora entrambi sono obbligatori.
|CS003|Error|TAX code has wrong format|Il codice fiscale ha formato sbagliato
|CS004|Error|VAT code has wrong format|La partita IVA ha formato sbagliato
|CS005|Error|REA Number has wrong format|Il numero REA ha formato sbagliato
|CS006|Information|No candidates resulted for the given input criteria.|Nessun risultato trovato per i criteri di ricerca forniti.
|CIL010|Error|Tax/Vat Code Invalid Format|Formato Cf/Piva Non Valido
