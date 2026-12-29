# Parliamentary terms

[Production setup and examples: PHP · Node.js · Python](docs/USAGE.md)

`data/<country_code>.json` maps `terms` IDs to dates reported by the national legislature. `election_date`, when present, is the first polling day. The country notes explain how to interpret `start_date` and `end_date`. [JSON Schema](terms.schema.json)

## Estonia (`ee`)

[Estonian snapshot](data/ee.json) · [Riigikogu API](https://api.riigikogu.ee/api/memberships) · [Election archive](https://www.valimised.ee/en/previous-elections)

The API covers terms VII–XV. `ee:parliament:15` is the XV Riigikogu. The API's `memberships` endpoint returns terms and sessions. Match these terms to the Riigikogu elections in the archive.

For terms VII–XV, `start_date` and `end_date` preserve the API's session calendar. It starts term VII on 28 September 1992. The first sitting took place on 5 October. An end date after `retrieved_on` is scheduled. [Official history of term VII](https://www.riigikogu.ee/en/introduction-and-history/history-riigikogu/7th-riigikogu/)

The XV Riigikogu election took place on 5 March 2023 (`election_date`). [Official election archive](https://www.valimised.ee/et/valimiste-arhiiv/riigikogu-valimised/riigikogu-valimised-2023)

The National Electoral Committee adopted decision no. 79 on 30 March. Riigi Teataja published it on 31 March. Under § 74(3) of the Riigikogu Election Act, the results were declared the following day, 1 April 2023. The elected members' powers began that day under § 61 of the Constitution. [Decision no. 79](https://www.riigiteataja.ee/akt/331032023001) · [Election Act § 74](https://www.riigiteataja.ee/akt/103012020013#para74) · [Constitution § 61](https://www.riigiteataja.ee/akt/115052015002#para61)

The President convened the first sitting for 10 April 2023, and the Riigikogu met that day. The API's session calendar also begins on 10 April, the `start_date` recorded for `ee:parliament:15`. [Convening decision](https://www.riigiteataja.ee/akt/304042023001) · [First sitting](https://stenogrammid.riigikogu.ee/et/202304101400) · [Riigikogu API, term XV](https://api.riigikogu.ee/api/memberships/15)

The Board adopted decision No. 115 on 11 June 2024 and specified 13 June for the substitute to take office. The sitting on 13 June confirms that date and records the oath. The composition table records 12 June for the outgoing mandate. The statutory rules in force at the time would ordinarily give 11 June for the outgoing mandate and 12 June for the substitute. The discrepancy remains unresolved, so the decision date alone is insufficient to fill individual mandate dates. [Board minutes No. 40, p. 1, item 4](https://www.riigikogu.ee/tegevus/dokumendiregister/dokument/aee6dd74-9bf2-491f-be71-0b826bbccf95/) · [Decision No. 115, clause 1](https://www.riigikogu.ee/tegevus/dokumendiregister/dokument/b62f752f-9483-4c2f-9f89-509fa7d3c62d/) · [XV composition changes](https://www.riigikogu.ee/riigikogu/koosseis/muudatused-koosseisus/) · [13 June sitting, item 1](https://stenogrammid.riigikogu.ee/et/202406131000) · [Status of Members Act, §§ 9(8) and 13(3), June 2024 text](https://www.riigiteataja.ee/akt/121062016022#para9)

For terms I–V, `date_basis: legislative_period` records the date range in each overview of the Riigikogu's legislative activity. The first sitting can fall later than the start of this period. The last day of the fifth period is 2 October 1934. The state regent formally ended the fifth Riigikogu's powers effective 1 January 1938. [Riigikogu history](https://www.riigikogu.ee/tutvustus-ja-ajalugu/riigikogu-ajalugu/) · [Riigi Teataja 1937, no. 103, art. 841](https://dea.digar.ee/?a=d&d=AKriigiteataja19371230.2.11)

| Term | Polling period | First sitting |
| --- | --- | --- |
| [I](https://www.riigikogu.ee/tutvustus-ja-ajalugu/riigikogu-ajalugu/i-riigikogu-koosseis/) | 27–29 November 1920 | [4 January 1921](https://dea.digar.ee/?a=d&d=paevalehtew19210105.2.8) |
| [II](https://www.riigikogu.ee/tutvustus-ja-ajalugu/riigikogu-ajalugu/ii-riigikogu-koosseis/) | 5–7 May 1923 | [7 June 1923](https://www.digar.ee/viewer/et/nlib-digar:378888/327057/page/7) |
| [III](https://www.riigikogu.ee/tutvustus-ja-ajalugu/riigikogu-ajalugu/iii-riigikogu-koosseis/) | 15–17 May 1926 | [22 June 1926](https://dea.digar.ee/?a=d&d=postimeesew19260623.2.8) |
| [IV](https://www.riigikogu.ee/tutvustus-ja-ajalugu/riigikogu-ajalugu/iv-riigikogu-koosseis/) | 11–13 May 1929 | [2 July 1929](https://dea.digar.ee/?a=d&d=postimeesew19290703.2.13) |
| [V](https://www.riigikogu.ee/tutvustus-ja-ajalugu/riigikogu-ajalugu/v-riigikogu-koosseis/) | 21–23 May 1932 | [20 June 1932](https://dea.digar.ee/?a=d&d=postimeesew19320622.2.37) |
| [VI](https://www.riigikogu.ee/tutvustus-ja-ajalugu/riigikogu-ajalugu/vi-riigikogu-riigivolikogu-ja-riiginoukogu/) | 24–25 February 1938 (Riigivolikogu) | [21 April 1938](https://dea.digar.ee/?a=d&d=postimeesew19380421.2.19) |

Term VI also uses `date_basis: legislative_period`. The two chambers first convened on 21 April, after the reported 7 April start. The president called for new compositions of both chambers on 5 July 1940, the end recorded by the Riigikogu history. [Riigikogu history](https://www.riigikogu.ee/tutvustus-ja-ajalugu/riigikogu-ajalugu/vi-riigikogu-riigivolikogu-ja-riiginoukogu/) · [Decision of 5 July 1940](https://dea.digar.ee/?a=d&d=AKriigiteataja19400706.2.3)

The February poll was for the 80-seat Riigivolikogu. Each constituency returned one person. In constituencies with a sole candidate, the electoral committee declared the candidate elected without a poll. The 40-member Riiginõukogu comprised 24 members selected by municipalities and other bodies, six ex officio members and ten appointed by the state regent. [Constitution, §§ 66–67 and 84](https://dea.digar.ee/?a=d&d=AKriigiteataja19370903.2.3) · [Riigivolikogu Election Act, §§ 40 and 71](https://dea.digar.ee/?a=d&d=AKriigiteataja19370903.2.5) · [Riiginõukogu Formation Act](https://dea.digar.ee/?a=d&d=AKriigiteataja19370903.2.6)

### Other representative assemblies

`assemblies` gives each body its own ID, name and dates. `activity_period` follows the period of activity reported by the Riigikogu. `sitting_dates` gives the first and last sitting.

- **Maapäev** was the representative council of the Estonian governorate. Its reported period ends on 23 April 1919. The Riigikogu history dates its last sitting to 1–5 February and its formal transfer of powers to 24 April. [Riigikogu history](https://www.riigikogu.ee/tutvustus-ja-ajalugu/riigikogu-ajalugu/eestimaa-ajutine-maanoukogu-ehk-maapaev/)
- **Asutav Kogu** was elected on 5–7 April 1919. It began work on 23 April and exercised legislative power until 20 December 1920, when the first Riigikogu took office. [Riigikogu history](https://www.riigikogu.ee/tutvustus-ja-ajalugu/riigikogu-ajalugu/asutav-kogu/)
- **Rahvuskogu** convened to draft the constitution. Its 80-member first chamber was elected on 12–14 December 1936. Its 40-member second chamber comprised representatives and appointees. The first and last sittings took place on 18 February and 17 August 1937. [Riigikogu history](https://www.riigikogu.ee/tutvustus-ja-ajalugu/riigikogu-ajalugu/rahvuskogu/)

#### Selection of Maapäev in 1917

The Provisional Government's order of 12 April (30 March Old Style) provided for rural and urban representation. In the rural process, parish voters chose electors beginning on 5 June (23 May). County electoral assemblies were scheduled for 7–8 July (24–25 June) and selected the rural delegates. City councils selected their own delegates separately. The National Library records 39 elected rural members present at the opening on 14 July (1 July) and 62 members after urban delegates joined. Those dates describe different stages of selection and the opening. [Provisional Government order](https://www.riigiteataja.ee/failid/AVotsus.pdf) · [Rural regulations](https://dea.digar.ee/?a=d&d=ekmteataja19170427.2.5) · [County instructions](https://dea.digar.ee/?a=d&d=ekmteataja19170615.2.6.1) · [National Library chronology](https://meieparlamentjaaeg.nlib.ee/1917-maapaev)

The [National Library chronology](https://meieparlamentjaaeg.nlib.ee/1917-maapaev) dates the Tallinn and Narva city council elections to 19 August (6 August Old Style). [Postimees, 8 August Old Style, PDF p. 2](https://dea.digar.ee/?a=is&oid=postimeesew19170808&type=staticpdf#page=2) confirms the Tallinn date. For Narva, [Meie Elu, 12 August Old Style, PDF p. 1](https://dea.digar.ee/?a=is&oid=meieelu19170812&type=staticpdf#page=1) announced voting for **26 August (13 August Old Style)**. [Rahvaleht, 21 December Old Style, PDF p. 3](https://dea.digar.ee/?a=is&oid=rahvalvenemaa19171221&type=staticpdf#page=3) later referred to the election on that date. The one-week discrepancy remains unexplained.

Tallinn’s city council elected **nine Maapäev representatives on 14 September (1 September Old Style)**. [Tallinna Teataja, 2 September Old Style, PDF p. 3](https://dea.digar.ee/?a=is&oid=tallinnateataja19170902&type=staticpdf#page=3) reports six lists submitted. [Postimees, 4 September Old Style, PDF p. 3](https://dea.digar.ee/?a=is&oid=postimeesew19170904&type=staticpdf#page=3) confirms the sitting date and the nine elected. The dates of credential approval and first attendance remain unverified.

At the Maapäev sitting on 16 July (3 July Old Style), a proposal called for Narva and Valga to send one representative each. [Tallinna Teataja, 5 July Old Style, PDF p. 3](https://dea.digar.ee/?a=is&oid=tallinnateataja19170705&type=staticpdf#page=3) describes the proposal and [Postimees, 7 July Old Style, PDF p. 2](https://dea.digar.ee/?a=is&oid=postimeesew19170707&type=staticpdf#page=2) reports its adoption. These accounts leave open whether the cities received invitations or filled the proposed seats.

Viljandi’s new council first met on 8 August (26 July Old Style) and again on 10 August (28 July Old Style). [Wõru Teataja, 8 August Old Style, PDF p. 3, column 3](https://dea.digar.ee/?a=is&oid=woruteataja19170808&type=staticpdf#page=3) places both sittings in Viljandi. [Postimees, 3 August Old Style, PDF p. 3](https://dea.digar.ee/?a=is&oid=postimeesew19170803&type=staticpdf#page=3) also reports the election of the city executive at the second sitting.

Tartu voters elected their city council on 2 September (20 August Old Style). The council first met on 24 September (11 September Old Style). *Päevaleht* reported a separate sitting to choose Tartu’s representatives to Maapäev. [Postimees, 24 August Old Style, PDF p. 3](https://dea.digar.ee/?a=is&oid=postimeesew19170824&type=staticpdf#page=3) · [Postimees, 12 September Old Style, PDF p. 2](https://dea.digar.ee/?a=is&oid=postimeesew19170912&type=staticpdf#page=2) · [Päevaleht, 28 September Old Style, PDF p. 2](https://dea.digar.ee/?a=is&oid=paevalehtew19170928&type=staticpdf#page=2)

*Päewaleht* gives 11,291 participants from a roll of 45,275 in 33 of Virumaa's 36 parishes on the scheduled first-stage date. A governorate-wide turnout and final seat split between rural and urban delegates remain unverified. [Päewaleht, 29 May Old Style, p. 2](https://dea.digar.ee/?a=d&d=paevalehtew19170529.2.15)

## Finland (`fi`)

[Eduskunta / Riksdagen](data/fi.json) uses the election year as the term ID suffix, not an ordinal. Under [Constitution § 24](https://www.finlex.fi/fi/lainsaadanto/1999/731), the institution's term starts on confirmation of the results (`date_basis: result_confirmation`). The [2 April 2023 vote](https://valtioneuvosto.fi/en/-/1410853/results-of-parliamentary-elections-available-online-on-2-april-starting-at-20.00) was [confirmed on 5 April](https://valtioneuvosto.fi/-/1410853/eduskuntavaalien-vahvistetut-tulokset-nyt-verkossa), before the opening ceremony.

The [20–21 March 1966 election](https://otos.stat.fi/handle/123456789/17123) produced the term that [SemParl](https://ldf.fi/semparl/sparql?query=SELECT%20%3Fp%20%3Fo%20WHERE%20%7B%20%3Chttp://ldf.fi/semparl/times/electoral-terms/e_1966-04-05-1970-03-22%3E%20%3Fp%20%3Fo%20%7D&format=json) dates from **5 April 1966** through **22 March 1970** inclusive. We use `date_basis: legislative_period` and record the next term’s start, 23 March, as the handover boundary. The 1966 result confirmation date remains unverified.

For the two-day elections from 1970 through 1987, `election_date` is the first polling day. Section 90 of [Act 391/1969](https://www.finlex.fi/fi/lainsaadanto/saadoskokoelma/1969/391) set confirmation and publication for the fifth day after the second polling day. In [1970](https://otos.stat.fi/handle/123456789/17125) and [January 1972](https://otos.stat.fi/handle/123456789/17126) that day was a Saturday. The original §103 shifted the deadline to the next working day, **23 March 1970** and **10 January 1972** respectively. Section 107 retained §90 for the first election under the Act.

From 15 May 1972, [Act 358/1972, §103](https://www.finlex.fi/fi/lainsaadanto/saadoskokoelma/1972/358) exempted publication of results from this shift. The [September 1975 election](https://otos.stat.fi/handle/123456789/17127) therefore led to a handover on **Saturday 27 September**. For 1979, 1983 and 1987 the deadline was again the fifth day after the second polling day ([1969 Act](https://www.finlex.fi/fi/lainsaadanto/saadoskokoelma/1969/391), [1972 exception](https://www.finlex.fi/fi/lainsaadanto/saadoskokoelma/1972/358), [1985 amendment](https://www.finlex.fi/fi/lainsaadanto/saadoskokoelma/1985/370)), then the fifth day after the single polling day in 1991 and 1995 ([1990 amendment](https://www.finlex.fi/fi/lainsaadanto/saadoskokoelma/1990/434)). These boundaries follow the statutory schedule, not individually checked confirmation minutes.

For [1999](https://otos.stat.fi/handle/123456789/17135), before the current Constitution took effect, [HE 1/1998, commentary on § 24](https://www.finlex.fi/fi/hallituksen-esitykset/1998/1) describes the existing confirmation practice. The 24 March start is calculated, not taken from a confirmation protocol.

For 1999–2019 the boundaries are derived from polling days and the statutory confirmation rule ([Election Act § 95](https://www.finlex.fi/fi/lainsaadanto/saadoskokoelma/1998/714), [consolidated text](https://www.finlex.fi/fi/lainsaadanto/1998/714)): the third day after the election. `end_date` is the handover boundary, the next term's start, not the last full day in office. These are institutional dates, not dates copied from individual biographies. Polling days: IPU [2003](https://data.ipu.org/election-summary/HTML/2111_03.htm), [2007](https://data.ipu.org/election-summary/HTML/2111_07.htm), [2011](https://data.ipu.org/election-summary/HTML/2111_11.htm), [OSCE/ODIHR calendar](https://www.osce.org/odihr/elections/finland) for 2015–2023.

## Latvia (`lv`)

[5th–15th Saeima](data/lv.json). Voting for the [5th Saeima](https://www.saeima.lv/lv/sasaukumi/5-saeima/) took place on 5 and 6 June 1993. Its [first sitting](https://www.saeima.lv/steno/st_93/060793.html) was on 6 July 1993. The [6th Saeima](https://www.saeima.lv/lv/sasaukumi/6-saeima/) was elected on 30 September and 1 October 1995 and [first sat on 7 November](https://www.saeima.lv/steno/st_95/st0711.html). For both elections, `election_date` records the first polling day. The ID suffix is the legislature number. The [first sitting of the next legislature](https://www.saeima.lv/lv/aktualitates/otrdien-uz-pirmo-sedi-sanaks-15-saeima/) ends the previous term (`date_basis: first_sitting`). Both sides of the latest handover therefore use 3 November 2026. The early 2011 election led to an October handover instead of the usual November date.

## Lithuania (`lt`)

[VII–XIV Seimas](data/lt.json). After the [20 October 1996 election](https://pre-prod.vrk.lt/statiniai/puslapiai/n/rinkimai/seim96/index.html), the VII Seimas opened on 25 November. The VIII Seimas first sat on 19 October 2000 after the [8 October election](https://pre-prod.vrk.lt/statiniai/puslapiai/n/rinkimai/20001008/grafikas.htm). The IX Seimas opened on 15 November 2004 after the [10 October election](https://pre-prod.vrk.lt/lt/2004-m-spalio-10-d-lietuvos-respublikos-seimo-rinkimai/2004-m-spalio-10-d-lietuvos-respublikos). The register gives 16 November 2008 as its last day. We use 17 November as the boundary, when the next term opened. See the [term register](https://get.data.gov.lt/datasets/gov/lrsk/kadencijos_sesijos/Kadencija), [session dates](https://get.data.gov.lt/datasets/gov/lrsk/kadencijos_sesijos/Sesija/:format/csv) and [12 October 2008 election](https://pre-prod.vrk.lt/statiniai/puslapiai/2008_seimo_rinkimai/output_lt/rinkimu_diena/index.html). The [XI Seimas opened on 16 November 2012](https://www2.lrs.lt/sip/portal.show?p_k=1&p_r=35616&printVersion=1), before the two district reruns in March 2013. The ID suffix is the legislature number. Each term starts at its first sitting and ends when the next term opens. For 2024, `election_date` is the [first round on 13 October 2024](https://www.lrs.lt/sip/portal.show?p_k=2&p_r=35354), not the 27 October runoffs. The [first sitting](https://www.lrs.lt/sip/portal.show?p6=25&p_k=2&p_r=35403&p_t=290049) on 14 November defines the start (`date_basis: first_sitting`). See also [IPU Parline](https://data.ipu.org/parliament/LT/LT-LC01/election/LT-LC01-E20241013/).

An unknown end date is `null`. Never impute it from the nominal term length. Estonian terms VII–XV use the session calendar when `date_basis` is absent.

## Corrections

Optional `flags` describe open questions, not confirmed errors. [Report an issue, add a flag or submit a correction](docs/CONTRIBUTING.md).

## License

[![License: MITNC-1.0](https://img.shields.io/badge/license-MITNC--1.0-blue)](LICENSE)

The [MIT + NO CLAUDE License](LICENSE) covers original contributions to this repository, including the selection and arrangement of data where protected. It does not restrict reuse of public-domain facts or change the terms of third-party material. See `sources` in each country file for the original sources.
