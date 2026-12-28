# fortigate-opsview

`plugins/fortigate_opsview.py` leverer overvåkingsresultater til Opsview. Bevar formatet på status, returverdier og ytelsesdata.

## Arbeidsflyt

- Sjekk `git status` først og les relevante deler av `README.md`. Bevar andres lokale endringer.
- Hold hemmeligheter og reelle kundedata utenfor Git. Bruk lokale testdata som standard.
- Oppdater README når bruksmåten endres. Oppgi hvilke kontroller du kjørte og hva som gjenstår.

## Kontekst og sikkerhet

- Les kun filer og dokumentasjon relevante for oppgaven; unngå full repoanalyse med mindre det er nødvendig.
- Gjør små, målrettede endringer. Kjør relevante tester og utvid testdekningen ved behov.
- Unngå unødvendig kommandoutskrift og hold svar korte.
- Ikke rull ut eller endre produksjonssystemer eller nettverksutstyr uten eksplisitt godkjenning.
- Bevar read-only API-tilgang og CRITICAL-varsling når forventede funksjoner eller enheter mangler.

## Kontroll

Kjør `bash tests/run_tests.sh` med de simulerte tjenestene. Kontroller både frittstående enheter og scenarioet med flere enhetstyper.
