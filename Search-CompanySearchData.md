### Descrizione dell'oggetto CompanySearchData.

Un'istanza di questo oggetto viene passata alla chiamata [`CompanySearch`](Search)

Nessuna delle proprietà deve essere valorizzata per forza ma tenere a mente che 
- `FlagActiveOnly`;
- `FlagHQOnly`;
- `MaximumHits`

per via del loro tipo, avranno sempre un valore di default che potrebbe non essere gradito.

```C#

var searchData = new CompanySearchData
{
	CompanyName = "...",		// Nome della company che si desidera ricercare
	TaxCode = "...",		// Codice fiscale della company ricercata
	VATCode = "...",		// Partita Iva della company ricercata
	TAXOrVATCode = "...",		// Campo che consente di inserire o il VATCode o il TAXCode
	REANumber = "...",		// Codice REA
	CCIAProvinceCode = "...",	// Codice provincia
	CrifNumber = "...",		// CrifNumber
	LegalForm = "...",		// Forma giuridica della company
	Address = "...",		// Indirizzo della company	
	Region = "...",			// Paese in cui ha sede la company
	Province = "...",		// Provincia in cui ha sede la company	
	Town = "...",			// Città in cui ha sede la company
	Zip	= "...",		// CAP
	FlagActiveOnly = true,		// È il campo che consente di filtrare i risultati mostrando solo le company attive
	FlagHQOnly = true,		// È il campo che consente di filtrare i risultati mostrando solo gli HeadQuarter e non le unità locali. 
	MaximumHits	= 1		// È un campo numerico che consente di specificare il numero max di risultati che si desidera ricevere.
}

```