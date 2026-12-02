
# Code lists in fin.sec.001.01

### CustomerRightRestrictionCode

Code|Description|Kuvaus
---|---|---
BRUP|Bankruptcy|Konkurssi|
DECE|Estate of a deceased person|Kuolinpesä|
GRDS|Guardianship|Edunvalvonta|
LQDN|Liquidation|Selvitys/suoritustila|
INCO|Company to be incorporated|Perustettava yhtiö|
ROPR|Reorganization proceedings|Saneerausmenettely|
REMV|Entity removed from the register|Rekisteristä poistettu yhteisö|


### AccountRightRestrictionCode

Code|Description|Kuvaus
---|---|---
ACHO|Account holder|Tilinhaltija|
AHJA|Accoun holder of a joint ownership account|Yhteisomistustilin tilinhaltija|
TRNR|Treasurer of nominee registration|Hallintarekisteröinnin varainhoitaja|
CUNR|Custodian of nominee registration|Hallintarekisteröinnin hoitaja|
ATPR|Attorney for property|Omaisuudenhoitovaltuutettu|
ACIN|Right to access information|Tietojen saantioikeus|
SPLT|Service provider (Long term savings account)|Palveluntarjoaja (PS-tili)|
SPES|Service provider (Equity savings account)|Palveluntarjoaja (Osakesäästötili)|
ADVI|Advising|Avisoitava|
PLDG|Pledging|Panttaus|
ENFA|Enforcement authority|Ulosottoviranomainen|
PREC|Precautionary measure|Turvaamistoimenpide|
RRET|Right to return|Tuotto-oikeus|
RCAP|Right to capital|Oikeus pääomaan|
RSDI|Restriction on the right of disposal|Luovutusrajoitus|
BLPA|Transfer block on a pledged account|Pantatun tilin siirron esto|
GUAR|Guardian|Edunvalvoja|
LQTR|Liquidator|Selvitysmies|
AINC|Assignee of the company to be incorporated|Perustettavan yhtiön oikeudenhaltija|
SVRP|Supervisor reorganization proceedings|Saneerausmenettelyn valvoja|
TBRC|Trustee in bankruptcy|Konkurssipesän pesänhoitaja|
RLEP|Representative of a legal person|Oikeushenkilön edustaja|


### ExternalBalanceType1Code

Code|Description|Kuvaus
---|---|---
OPBD|Book balance of the account at the beginning of the account reporting period|Alkukirjaussaldo|
CLBD|Balance of the account at the end of the pre-agreed account reporting period|Loppukirjaussaldo|
CLAV|Closing balance of amount of money that is at the disposal of the account owner on the date specified|Käytettävissä oleva loppusaldo|
FWAV|Forward available balance of money that is at the disposal of the account owner on the date specified|Määriteltynä päivänä käytettävissä oleva loppusaldo|
INFO|Balance for informational purposes|Informatiivinen saldo|
OPAV|Opening balance of amount of money that is at the disposal of the account owner on the date specified|Käytettävissä oleva alkusaldo|
XPCD|Balance, composed of booked entries and pending items known at the time of calculation, which projects the end of day balance if everything is booked on the account and no other entry is posted|Odotettavissa oleva saldo|
ITAV|Available balance calculated in the course of the account servicer's business day, at the time specified, and subject to further changes during the business day|Päivän sisäinen käytettävissä oleva saldo|
ITBD|Balance calculated in the course of the account servicer's business day, at the time specified, and subject to further changes during the business day|Päivän sisäinen kirjaussaldo|
PRCD|Balance of the account at the previously closed account reporting period|Edellisen päivän loppukirjaussaldo|

# Code lists in semt.002.001.12

### StatementBasis1Code

Code|Description|Kuvaus
---|---|---
CONT|Contractual|
SETT|Settled|
TRAD|Traded|

### TypeOfPrice11Code

Code|Description|Kuvaus
---|---|---
BIDE|Bid|
OFFR|Offer|
NAVL|Net asset value|
CREA|Creation|
CANC|Cancellation|
INTE|Interim|
SWNG|Swing|
MIDD|Mid|
RINV|Reinvestment|
SWIC|Switch|
MRKT|Market|
INDC|Indicative|

### PriceValueType1Code

Code|Description|Kuvaus
---|---|---
DISC|Discount|
PREM|Premium|
PARV|Par|

### Rights and restrictions related to the security

Code|Description|Kuvaus
---|---|---
0012|Right to return|Tuotto-oikeus|
0013|Restriction on the right of disposal|Luovutusrajoitus|
0014|Right to capital|Oikeus pääomaan|
0019|Right of transfer|Siirto-oikeus|
0030|Technical restriction for corporate actions|Tekninen rajoitus yhtiötapahtumille|
0031|Technical restriction for liquidation|Tekninen rajoitus selvitykselle|
0098|General restriction|Yleinen rajoitus|

# Code lists in semt.017.001.14

### StatementBasis2Code

Code|Description|Kuvaus
---|---|---
SETT|Settled|
TRAD|Traded|

### TransactionActivity1Code

Code|Description|Kuvaus
---|---|---
BOLE|Borrowing Lending Activity|
CLAI|Market Claim|
COLL|Collateral Activity|
CORP|Corporate Action Activity|
SETT|Settlementand Clearing Activity|

### Securities transaction type

Code|Description|Kuvaus
---|---|---
ISSU|Transfer to book-entry system (i.e. initial issuance)|Siirto arvo-osuusjärjestelmään (eli ensimmäinen liikkeeseenlasku)
PORT|Transfer to own account|Siirto omalle tilille
CONV|Donation|Lahjoitus
ETFT|Inheritance|Perintö
SWIF<br>SWIT|Switch|Vaihto
RELE|Division of property of spouses|Puolisoiden omaisuuden jako
SYND|Cancellation of co-ownership|Yhteisomistuksen peruutus
NSYN|Correction|Korjaus
TRAD|Transaction executed outside trading venues between direct holding accounts|Kauppapaikkojen ulkopuolella suoritettu transaktio suoran omistuksen tilien välillä
PLAC|Oversubscription, IPO and private placement|Ylimerkintä, listautumisanti ja suunnattu osakeanti
SUBS|Continuous issuance|Jatkuva liikkeeseenlasku
