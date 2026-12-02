# Arvopaperitilit

Tässä dokumentissa kuvataan pankki- ja maksutilien valvontajärjestelmästä annetun lain 17 d § kuvatut arvopaperitilin tietoja koskevat kyselyt. Dokumentti on alustava versio, josta voi antaa kommentteja 6.1.2027 asti osoitteeseen [tilirekisteri@tulli.fi](mailto:tilirekisteri@tulli.fi).

Arvopaperitilin tietoja koskevat kyselyt ovat osa keskitettyä sähköistä saldo- ja tilitapahtumajärjestelmää, samoin kuin pankki- ja maksutilien saldo- ja tilitapahtumatietokyselyt. Tiedonluovuttajat vastaavat kyselyihin joko omaa tiedonhakujärjestelmäänsä tai Tullin ylläpitämää tiedonluovutusjärjestelmää käyttäen.

Arvopaperitiliä koskevat haut käyttävät monia samoja sanomia kuin muutkin pankki- ja maksutilien valvontajärjestelmän haut. Sekä kysely- että vastaussanomissa käytetään Business Application Headeria. Kyselysanoma on auth.001.001.01, jota täydennetään alisanomalla fin.012.001.04. Vastaussanoma on auth.002.001.01, jonka alisanomiksi liitetään arvopaperitilin tietoja kuvaavat alisanomat.

Arvopaperitilistä on mahdollista hakea joko tilin sisältöä tiettynä päivänä tai tilitapahtumia tietyllä aikavälillä. Kun haetaan arvopaperitilin sisältöä, vastauksessa käytettävät alisanomat ovat [semt.002.001.12](schemas/semt.002.001.12.xsd) ja fin.sec.001.01. Kun haetaan arvopaperitilin tilitapahtumia, vastauksessa käytettävä alisanoma on [semt.017.001.14](schemas/semt.017.001.14.xsd).

Sanomien sisällöt:
* Kyselysanoma: [sec-acc-query](message-tables/sec-acc-query.md)
* Arvopaperitilin sisältö: [sec-acc-content](message-tables/sec-acc-content.md) ja [sec-acc-additional](message-tables/sec-acc-additional.md)
* Arvopaperitilin tapahtumat: [sec-acc-transactions](message-tables/sec-acc-transactions.md)
* Sanomissa käytettävät [koodilistat](message-tables/codelists.md)

# Securities accounts

This document describes the securities account information queries as described in 17 d § of the Act on the Bank and Payment Accounts Monitoring System. The document is a preliminary version that can be commented until 6 January 2027 to address [tilirekisteri@tulli.fi](mailto:tilirekisteri@tulli.fi).

Queries for securities account information are part of the electronic system for account balance and transaction information, like the queries for account balance and transction information of bank and payment accounts. Data suppliers respond to the queries either using their data retrieval system or the data disclosure system maintained by Customs.

Securities account information queries use many of the same messages as the other queries in the bank and payment account monitoring system. Both request and response messages use Business Application Header. Request message is auth.001.001.01 complemented with submessage fin.012.001.04. Response message is auth.002.001.01, with submessages representing the securities account information.

It is possible to request either content of a securities account on a given date or account transactions of a securities account on a specific time period. When requesting the content of the securities account, the submessages used in the response are [semt.002.001.12](schemas/semt.002.001.12.xsd) and fin.sec.001.01. When requesting account transactions of a securities account, the submessage used in the response is [semt.017.001.14](schemas/semt.017.001.14.xsd).

Message contents:
* Query message: [sec-acc-query](message-tables/sec-acc-query.md)
* Securities account contents: [sec-acc-content](message-tables/sec-acc-content.md) and [sec-acc-additional](message-tables/sec-acc-additional.md)
* Securities acount transactions: [sec-acc-transactions](message-tables/sec-acc-transactions.md)
* [Codelists](message-tables/codelists.md) used in the messages
