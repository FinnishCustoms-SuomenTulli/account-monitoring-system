
# Arvopaperitilin sisältö / Contents of a securities account

semt.002.001 alisanoma / submessage

<table>
  <colgroup><col /><col /><col /><col /><col /><col /><col /></colgroup>
  <tbody>
    <tr>
      <th>Element name</th>
      <th>Level</th>
      <th >min..max</th>
      <th >Type</th>
      <th >Description</th>
      <th >Kuvaus</th>
      <th> Beskrivning</th>
    </tr>
    <tr>
      <td >SctiesBalCtdyRpt</td>
      <td>1</td>
      <td >1..1</td>
      <td >SecuritiesBalanceCustodyReportV12</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;Pgntn</td>
      <td>2</td>
      <td >1..1</td>
      <td >Pagination1</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;PgNb</td>
      <td>3</td>
      <td >1..1</td>
      <td >Max5NumericText</td>
      <td >Page number of the message. If the whole response is sent in one message, the number is 1.</td>
      <td >Sanoman sivunumero. Jos vastaus lähetetään yhdessä sanomassa, numero on 1.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;LastPgInd</td>
      <td>3</td>
      <td >1..1</td>
      <td >YesNoIndicator</td>
      <td >Is this message the last page of the response</td>
      <td >Onko tämä sanoma vastauksen viimeinen sivu</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;StmtGnlDtls</td>
      <td>2</td>
      <td >1..1</td>
      <td >Statement73</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;StmtDtTm</td>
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
      <td >Date and time of the response</td>
      <td >Vastauksen päivämäärä ja kellonaika</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;Frqcy</td>
      <td>3</td>
      <td >1..1</td>
      <td >Frequency22Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;Cd</td>
      <td>4</td>
      <td >1..1</td>
      <td >EventFrequency7Code</td>
      <td >"ADHO"</td>
      <td >"ADHO"</td>
      <td >"ADHO"</td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;UpdTp</td>
      <td>3</td>
      <td >1..1</td>
      <td >UpdateType15Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;Cd</td>
      <td>4</td>
      <td >1..1</td>
      <td >StatementUpdateType1Code</td>
      <td >"COMP"</td>
      <td >"COMP"</td>
      <td >"COMP"</td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;StmtBsis</td>
      <td>3</td>
      <td >1..1</td>
      <td >StatementBasis7Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;Cd</td>
      <td>4</td>
      <td >1..1</td>
      <td >StatementBasis1Code</td>
      <td >Usually "SETT"</td>
      <td >Yleensä "SETT"</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;ActvtyInd</td>
      <td>3</td>
      <td >1..1</td>
      <td >YesNoIndicator</td>
      <td >"Yes"</td>
      <td >"Yes"</td>
      <td >"Yes"</td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;SubAcctInd</td>
      <td>3</td>
      <td >1..1</td>
      <td >YesNoIndicator</td>
      <td >"No"</td>
      <td >"No"</td>
      <td >"No"</td>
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
      <td >&nbsp;BalForAcct</td>
      <td>2</td>
      <td >0..n</td>
      <td >AggregateBalanceInformation46</td>
      <td >One element per security must be returned.</td>
      <td >Vastauksessa tulee palauttaa elementti per arvopaperi.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;FinInstrmId</td>
      <td>3</td>
      <td >1..1</td>
      <td >SecurityIdentification19</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;ISIN</td>
      <td>4</td>
      <td >1..1</td>
      <td >ISINOct2015Identifier</td>
      <td >ISIN identification of the security</td>
      <td >Arvopaperin ISIN tunniste</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;Desc</td>
      <td>4</td>
      <td >1..1</td>
      <td >Max140Text</td>
      <td >Type of security, for example the name of the share or fund.</td>
      <td >Arvopaperin laji, esimerkiksi osakkeen tai rahaston nimi.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;AggtBal</td>
      <td>3</td>
      <td >1..1</td>
      <td >Balance17</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;ShrtLngInd</td>
      <td>4</td>
      <td >1..1</td>
      <td >ShortLong1Code</td>
      <td >
      SHOR if the balance is negative<br>
      LONG if the balance is positive</td>
      <td >
      SHOR jos saldo on negatiivinen<br>
      LONG jos saldo on positiivinen</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;Qty</td>
      <td>4</td>
      <td >1..1</td>
      <td >BalanceQuantity13Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;Qty</td>
      <td>5</td>
      <td >1..1</td>
      <td >Quantity51Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Qty</td>
      <td>6</td>
      <td >1..1</td>
      <td >FinancialInstrumentQuantity33Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Unit</td>
      <td>7</td>
      <td >0..1</td>
      <td >DecimalNumber</td>
      <td >Quantity as a number, for example the number of shares. Either Unit or FaceAmt must be reported.</td>
      <td >Määrä numerona, esimerkiksi osakkeiden lukumäärä. Joko Unit tai FaceAmt on ilmoitettava.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FaceAmt</td>
      <td>7</td>
      <td >0..1</td>
      <td >ImpliedCurrencyAndAmount</td>
      <td >Quantity as a face amount. Either Unit or FaceAmt must be reported.</td>
      <td >Määrä nimellisarvona. Joko Unit tai FaceAmt on ilmoitettava.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;AvlblBal</td>
      <td>3</td>
      <td >0..1</td>
      <td >Balance18</td>
      <td >Available balance of the security i.e. the part of the security that has no rights or restrictions related to it. The element is included only if there are rights or restrictions related to the security.</td>
      <td >Arvopaperin käytettävissä oleva saldo eli osuus arvopapereista, johon ei liity oikeuksia tai rajoituksia. Elementtiä käytetään vain jos arvopaperiin liittyy oikeuksia tai rajoituksia.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;ShrtLngInd</td>
      <td>4</td>
      <td >1..1</td>
      <td >ShortLong1Code</td>
      <td >
      SHOR if the balance is negative<br>
      LONG if the balance is positive</td>
      <td >
      SHOR jos saldo on negatiivinen<br>
      LONG jos saldo on positiivinen</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;Qty</td>
      <td>4</td>
      <td >1..1</td>
      <td >BalanceQuantity14Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;Qty</td>
      <td>5</td>
      <td >1..1</td>
      <td >FinancialInstrumentQuantity33Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Unit</td>
      <td>6</td>
      <td >1..1</td>
      <td >DecimalNumber</td>
      <td >Amount of securities</td>
      <td >Arvopaperien lukumäärä</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;NotAvlblBal</td>
      <td>3</td>
      <td >0..1</td>
      <td >BalanceQuantity14Choice</td>
      <td >Not available balance of the security i.e. the part of the security that has rights or restrictions related to it. The element is included only if there are rights or restrictions related to the security.</td>
      <td >Arvopaperin ei-käytettävissä oleva saldo eli osuus arvopapereista, johon liittyy oikeuksia tai rajoituksia. Elementtiä käytetään vain jos arvopaperiin liittyy oikeuksia tai rajoituksia.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;Qty</td>
      <td>4</td>
      <td >1..1</td>
      <td >FinancialInstrumentQuantity33Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;Unit</td>
      <td>5</td>
      <td >1..1</td>
      <td >DecimalNumber</td>
      <td >Amount of securities</td>
      <td >Arvopaperien lukumäärä</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;PricDtls</td>
      <td>3</td>
      <td >0..n</td>
      <td >PriceInformation29</td>
      <td >Price details of a single security</td>
      <td >Yksittäisen arvopaperin hintatiedot</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;Tp</td>
      <td>4</td>
      <td >1..1</td>
      <td >TypeOfPrice28Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;Cd</td>
      <td>5</td>
      <td >1..1</td>
      <td >TypeOfPrice11Code</td>
      <td >Type of price. Usually "Market".</td>
      <td >Hinnan tyyppi. Yleensä "Market".</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;Val</td>
      <td>4</td>
      <td >1..1</td>
      <td >PriceRateOrAmountOrUnknown2Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;Amt</td>
      <td>5</td>
      <td >1..1</td>
      <td >ActiveOrHistoricCurrencyAnd13DecimalAmount</td>
      <td >Price and currency</td>
      <td >Hinta ja valuutta</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;ValTp</td>
      <td>4</td>
      <td >1..1</td>
      <td >YieldedOrValueType1Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;ValTp</td>
      <td>5</td>
      <td >1..1</td>
      <td >PriceValueType1Code</td>
      <td >Usually "Par"</td>
      <td >Yleensä "Par"</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;QtnDt</td>
      <td>4</td>
      <td >1..1</td>
      <td >DateAndDateTime2Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;DtTm</td>
      <td>5</td>
      <td >1..1</td>
      <td >ISODateTime</td>
      <td >Time stamp when the price was determined</td>
      <td >Aikaleima milloin hinta on määritetty</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;FXDtls</td>
      <td>3</td>
      <td >0..n</td>
      <td >ForeignExchangeTerms34</td>
      <td >Foreign exchange details. Must be reported if the currency of the security is different than the currency of the account.</td>
      <td >Valuutan vaihtokurssien tiedot. Ilmoitettava, jos arvopaperin valuutta on eri kuin tilivaluutta.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;UnitCcy</td>
      <td>4</td>
      <td >1..1</td>
      <td >ActiveOrHistoricCurrencyCode</td>
      <td >Calculated base currency of the exchange rate.</td>
      <td >Vaihtokurssin laskennallinen perusvaluutta.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;QtdCcy</td>
      <td>4</td>
      <td >1..1</td>
      <td >ActiveOrHistoricCurrencyCode</td>
      <td >Quoted currency</td>
      <td >Noteerausvaluutta</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;XchgRate</td>
      <td>4</td>
      <td >1..1</td>
      <td >BaseOneRate</td>
      <td >Exchange rate</td>
      <td >Vaihtokurssi</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;AcctBaseCcyAmts</td>
      <td>3</td>
      <td >0..1</td>
      <td >BalanceAmounts3</td>
      <td >Total value of the securities of this type in the account, in the currency of the account.</td>
      <td >Tilillä olevien saman arvopaperilajin arvopaperien kokonaisarvo tilivaluutassa.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;HldgVal</td>
      <td>4</td>
      <td >1..1</td>
      <td >AmountAndDirection6</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;Amt</td>
      <td>5</td>
      <td >1..1</td>
      <td >ActiveOrHistoricCurrencyAndAmount</td>
      <td >Total value of the securities in the currency of the account.</td>
      <td >Tilillä olevien arvopaperien kokonaisarvo tilivaluutassa.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;Sgn</td>
      <td>5</td>
      <td >1..1</td>
      <td >PlusOrMinusIndicator</td>
      <td >Indicator for whether the value is positive or negative.</td>
      <td >Indikaattori onko arvo positiivinen vai negatiivinen.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;InstrmCcyAmts</td>
      <td>3</td>
      <td >0..1</td>
      <td >BalanceAmounts3</td>
      <td >Total value of the securities of this type in the account, in the currency of the financial instrument.</td>
      <td >Tilillä olevien saman arvopaperilajin arvopaperien kokonaisarvo instrumentin valuutassa.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;HldgVal</td>
      <td>4</td>
      <td >1..1</td>
      <td >AmountAndDirection6</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;Amt</td>
      <td>5</td>
      <td >1..1</td>
      <td >ActiveOrHistoricCurrencyAndAmount</td>
      <td >Total value of the securities in the currency of the financial instrument.</td>
      <td >Tilillä olevien arvopaperien kokonaisarvo arvopaperin valuutassa.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;Sgn</td>
      <td>5</td>
      <td >1..1</td>
      <td >PlusOrMinusIndicator</td>
      <td >Indicator for whether the value is positive or negative.</td>
      <td >Indikaattori onko arvo positiivinen vai negatiivinen.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;BalBrkdwn</td>
      <td>3</td>
      <td >0..n</td>
      <td >SubBalanceInformation20</td>
      <td >Rights and restrictions related to the security. Only used when there are rights or restrictions related to the security. If there are multiple rights or restrictions, each of them is reported in its own element.</td>
      <td >Arvopaperiin liittyvät oikeudet ja rajoitukset. Käytössä vain, kun arvopaperiin kohdistuu oikeuksia tai rajoituksia. Jos oikeuksia tai rajoituksia on useita, jokainen niistä raportoidaan omassa elementissään.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;SubBalTp</td>
      <td>4</td>
      <td >1..1</td>
      <td >SubBalanceType11Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;Prtry</td>
      <td>5</td>
      <td >1..1</td>
      <td >GenericIdentification30</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Id</td>
      <td>6</td>
      <td >1..1</td>
      <td >Exact4AlphaNumericText</td>
      <td >Rights and restrictions related to the security code list</td>
      <td >Arvopaperiin kohdistuvat oikeudet ja rajoitukset -koodilista</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Issr</td>
      <td>6</td>
      <td >1..1</td>
      <td >Max35Text</td>
      <td >"PMJ"</td>
      <td >"PMJ"</td>
      <td >"PMJ"</td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;Qty</td>
      <td>4</td>
      <td >1..1</td>
      <td >Balance21</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;Qty</td>
      <td>5</td>
      <td >1..1</td>
      <td >SubBalanceQuantity8Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Qty</td>
      <td>6</td>
      <td >1..1</td>
      <td >FinancialInstrumentQuantity33Choice</td>
      <td >Quantity of securities to which the right or restriction is related to.</td>
      <td >Arvopaperin määrä, jota oikeus tai rajoitus koskee.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Unit</td>
      <td>7</td>
      <td >0..1</td>
      <td >DecimalNumber</td>
      <td >Quantity as a number, for example the number of shares. Either Unit or FaceAmt must be reported.</td>
      <td >Määrä numerona, esimerkiksi osakkeiden lukumäärä. Joko Unit tai FaceAmt on ilmoitettava.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FaceAmt</td>
      <td>7</td>
      <td >0..1</td>
      <td >ImpliedCurrencyAndAmount</td>
      <td >Quantity as a face amount. Either Unit or FaceAmt must be reported.</td>
      <td >Määrä nimellisarvona. Joko Unit tai FaceAmt on ilmoitettava.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;AcctBaseCcyTtlAmts</td>
      <td>2</td>
      <td >1..1</td>
      <td >TotalValueInPageAndStatement1</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;TtlHldgsValOfPg</td>
      <td>3</td>
      <td >0..1</td>
      <td >AmountAndDirection6</td>
      <td >Total value of securities reported in this message. Only used if the response is split into multiple messages.</td>
      <td >Tässä sanomassa ilmoitettujen arvopaperien kokonaisarvo. Käytetään vain, kun vastaus on jaettu useaan sanomaan.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;Amt</td>
      <td>4</td>
      <td >1..1</td>
      <td >ActiveOrHistoricCurrencyAndAmount</td>
      <td >Amount and currency</td>
      <td >Määrä ja valuutta</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;Sgn</td>
      <td>4</td>
      <td >1..1</td>
      <td >PlusOrMinusIndicator</td>
      <td >Indicator for whether the value is positive or negative.</td>
      <td >Indikaattori onko arvo positiivinen vai negatiivinen.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;TtlHldgsValOfStmt</td>
      <td>3</td>
      <td >1..1</td>
      <td >AmountAndDirection6</td>
      <td >Total value of securities in the response.</td>
      <td >Vastauksen arvopaperien kokonaisarvo.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;Amt</td>
      <td>4</td>
      <td >1..1</td>
      <td >ActiveOrHistoricCurrencyAndAmount</td>
      <td >Amount and currency</td>
      <td >Määrä ja valuutta</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;Sgn</td>
      <td>4</td>
      <td >1..1</td>
      <td >PlusOrMinusIndicator</td>
      <td >Indicator for whether the value is positive or negative.</td>
      <td >Indikaattori onko arvo positiivinen vai negatiivinen.</td>
      <td ></td>
    </tr>
  </tbody>
</table>


