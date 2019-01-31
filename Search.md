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
