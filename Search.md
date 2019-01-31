Il Web service dà la possibilità di effettuare una ricerca anagrafica impresa

L’URL è https://dis.cribis.com/Search/2012-04-20/

```C#
// esempio di chiamata in C#

var transactionGuid = Guid.NewGuid();
string username = @"<username>", password = @"<password>";

var searchData = new CompanySearchData
{
    //TaxCode = "<tax code to search for>",
    //VATCode = "<vat code to search for>",
    CompanyName = "<company name to search for",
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
