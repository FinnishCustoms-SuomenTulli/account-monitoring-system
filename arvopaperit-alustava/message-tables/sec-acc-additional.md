# Arvopaperitilin lisätiedot / Securities account additional information

fin.sec.001.01 alisanoma / submessage

<table>
  <colgroup><col /><col /><col /><col /><col /><col /><col /></colgroup>
  <tbody>
    <tr>
      <th>Element name</th>
      <th>Level</th>
      <th >min..max</th>
      <th >Type</th>
      <th> Description </th>
      <th >Kuvaus</th>
      <th> Beskrivning</th>
    </tr>
    <tr>
      <td >SctiesAcctInfoFI</td>
      <td>1</td>
      <td >1..1</td>
      <td >SecuritiesAccountInformationFI</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;StmtGnlDtls</td>
      <td>2</td>
      <td >1..1</td>
      <td >StatementDetails</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;StmtDtTm</td>
      <td>3</td>
      <td >1..1</td>
      <td >ISODateTime</td>
      <td >Date and time of the response</td>
      <td >Vastauksen päivämäärä ja kellonaika</td>
      <td ></td>
    </tr>
    <tr>  
      <td >&nbsp;AcctSvcr</td>
      <td>2</td>
      <td >1..1</td>
      <td >PartyIdentification136</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;Id</td>
      <td>3</td>
      <td >1..1</td>
      <td >PartyIdentification120Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;AnyBIC</td>
      <td>4</td>
      <td >1..1</td>
      <td >AnyBICDec2014Identifier</td>
      <td >BIC of the finance institution</td>
      <td >Finanssilaitoksen BIC</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;SfkpgAcct</td>
      <td>2</td>
      <td >1..1</td>
      <td >SecuritiesAccount26</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;Id</td>
      <td>3</td>
      <td >1..1</td>
      <td >Max35Text</td>
      <td >Account number of the securities account. If the account number is over 35 characters long, the value is set as 1 and the actual account number is in field SfkpgAcct/Nm.</td>
      <td >Arvopaperitilin tilinumero. Jos tilinumero on yli 35 merkkiä pitkä, asetetaan arvoksi 1 ja tilinumero annetaan SfkpgAcct/Nm kentässä.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;Nm</td>
      <td>3</td>
      <td >0..1</td>
      <td >Max70Text</td>
      <td >If the requested account number is over 35 characters long, the account number is reported here. Otherwise the field is not used.</td>
      <td >Jos tilinumero on yli 35 merkkiä pitkä, se annetaan tässä kentässä. Muulloin kenttää ei käytetä.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;RghtsRstrs</td>
      <td>2</td>
      <td >0..1</td>
      <td >RightsRestrictions</td>
      <td >Reported if there are rights or restrictions related to the customer or the account. Rights and restrictions related to a specific security are reported in semt.002 message.</td>
      <td >Ilmoitetaan, jos asiakkaaseen tai tiliin liittyy oikeuksia tai rajoituksia. Tiettyyn arvopaperiin liittyvät oikeudet ja rajoitukset ilmoitetaan semt.002 sanomassa.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;CstmrRghtRstr</td>
      <td>3</td>
      <td >0..n</td>
      <td >CustomerRightRestrictionCode</td>
      <td >Rights and restrictions related to the customer.</td>
      <td >Asiakkaaseen liittyvät oikeudet ja rajoitukset.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;AcctRghtRstr</td>
      <td>3</td>
      <td >0..n</td>
      <td >AccountRightRestrictionCode</td>
      <td >Rights and restrictions related to the account.</td>
      <td >Tiliin liittyvät oikeudet ja rajoitukset.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;RltdAcct</td>
      <td>2</td>
      <td >0..1</td>
      <td >CashAccount39</td>
      <td >Settlement account for the securities account. Reported if there is a related settlement account for the securities account, for example a settelement account for a book-entry account.</td>
      <td >Arvopaperitilin hoitotili. Ilmoitetaan, jos arvopaperitiliin liittyy hoitotili, esimerkiksi arvo-osuustilin hoitotili.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;Id</td>
      <td>3</td>
      <td >1..1</td>
      <td >AccountIdentification4Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;IBAN</td>
      <td>4</td>
      <td >0..1</td>
      <td >IBAN2007Identifier</td>
      <td >IBAN of the account.</td>
      <td >IBAN-muotoinen tilinumero tilille.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;Othr</td>
      <td>4</td>
      <td >0..1</td>
      <td >GenericAccountIdentification1</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;Id</td>
      <td>5</td>
      <td >1..1</td>
      <td >Max34Text</td>
      <td >Other (than IBAN) account identification of the account. If the account number is over 34 characters long, the value is set as 1 and the actual account number is in field RltdAcct/Nm.</td>
      <td >Ei-IBAN-muotoinen tilinumero tilille. Jos tilinumero on yli 34 merkkiä pitkä, asetetaan arvoksi 1 ja tilinumero annetaan RltdAcct/Nm kentässä.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;SchmeNm</td>
      <td>5</td>
      <td >0..1</td>
      <td >AccountSchemeName1Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cd</td>
      <td>6</td>
      <td >1..1</td>
      <td >ExternalAccountIdentification1Code</td>
      <td >"GLID" if the account number is over 34 characters long. Otherwise the field is not used.</td>
      <td >"GLID", jos tilinumero on yli 34 merkkiä pitkä. Muulloin kenttää ei käytetä.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;Nm</td>
      <td>3</td>
      <td >0..1</td>
      <td >Max70Text</td>
      <td ></td>
      <td >Jos tilinumero on yli 34 merkkiä pitkä, se annetaan tässä kentässä. Muulloin kenttää ei käytetä.</td>
      <td >If the account number is over 34 characters long, the account number is reported here. Otherwise the field is not used.</td>
    </tr>
    <tr>
      <td >&nbsp;CashBalance</td>
      <td>2</td>
      <td >0..1</td>
      <td >CashBalance8</td>
      <td >If the securities account has money in addition to securities, cash balance is reported in this element. Otherwise the field is not used.</td>
      <td >Jos arvopaperitilillä on arvopaperien lisäksi rahaa, rahasaldo ilmoitetaan tässä elementissä. Muulloin kenttää ei käytetä.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;Tp</td>
      <td>3</td>
      <td >1..1</td>
      <td >BalanceType13</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;CdOrPrtry</td>
      <td>4</td>
      <td >1..1</td>
      <td >BalanceType10Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;Cd</td>
      <td>5</td>
      <td >1..1</td>
      <td >ExternalBalanceType1Code</td>
      <td >Balance type</td>
      <td >Saldon tyyppi</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;Amt</td>
      <td>3</td>
      <td >1..1</td>
      <td >ActiveOrHistoricCurrencyAndAmount</td>
      <td >Balance amount and currency.</td>
      <td >Saldon määrä ja valuutta.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;CdtDbtInd</td>
      <td>3</td>
      <td >1..1</td>
      <td >CreditDebitCode</td>
      <td >Indicator whether the balance is credit or debit.</td>
      <td >Ilmaisee, onko saldo kredit vai debit.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;Dt</td>
      <td>3</td>
      <td >1..1</td>
      <td >DateAndDateTime2Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;DtTm</td>
      <td>4</td>
      <td >1..1</td>
      <td >ISODateTime</td>
      <td >Balance date and time.</td>
      <td >Saldon päivämäärä ja kellonaika.</td>
      <td ></td>
    </tr>
  </tbody>
</table>
