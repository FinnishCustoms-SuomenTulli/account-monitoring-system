# Arvopaperitilin tilitapahtumat / Securities account transactions

semt.017.001 alisanoma / submessage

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
      <td >SctiesTxPstngRpt</td>
      <td>1</td>
      <td >1..1</td>
      <td >SecuritiesTransactionPostingReportV14</td>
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
      <td >Statement79</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;StmtPrd</td>
      <td>3</td>
      <td >1..1</td>
      <td >Period7Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;FrDtTmToDtTm</td>
      <td>4</td>
      <td >1..1</td>
      <td >DateTimePeriod1</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;FrDtTm</td>
      <td>5</td>
      <td >1..1</td>
      <td >ISODateTime</td>
      <td >Start time of the time period covered by the report.</td>
      <td >Raportin kattaman aikavälin alkuaika.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;ToDtTm</td>
      <td>5</td>
      <td >1..1</td>
      <td >ISODateTime</td>
      <td >End time of the time period covered by the report.</td>
      <td >Raportin kattaman aikavälin loppuaika.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;StmtBsis</td>
      <td>3</td>
      <td >1..1</td>
      <td >StatementBasis8Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;Cd</td>
      <td>4</td>
      <td >1..1</td>
      <td >StatementBasis2Code</td>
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
      <td >&nbsp;SfkpgAcct</td>
      <td>2</td>
      <td >1..1</td>
      <td >SecuritiesAccount36</td>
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
      <td >&nbsp;FinInstrmDtls</td>
      <td>2</td>
      <td >0..n</td>
      <td >FinancialInstrumentDetails48</td>
      <td >One element per security that has transactions during the investigation period must be returned.</td>
      <td >Vastauksessa tulee palauttaa elementti per arvopaperi, jolla on tapahtumia hakuaikavälillä.</td>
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
      <td >&nbsp;&nbsp;Tx</td>
      <td>3</td>
      <td >1..n</td>
      <td >Transaction165</td>
      <td >Each transaction of the security during the investigation period is returned in a separate Tx element.</td>
      <td >Jokainen arvopaperiin liittyvä tapahtuma hakuaikavälillä palautetaan erillisessä Tx elementissä.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;AcctOwnrTxId</td>
      <td>4</td>
      <td >1..1</td>
      <td >Max35Text</td>
      <td >Unique identification of transaction.</td>
      <td >Tapahtuman yksilöivä tunniste</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;TxDtls</td>
      <td>4</td>
      <td >1..1</td>
      <td >TransactionDetails186</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;TxActvty</td>
      <td>5</td>
      <td >1..1</td>
      <td >TransactionActivity3Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cd</td>
      <td>6</td>
      <td >1..1</td>
      <td >TransactionActivity1Code</td>
      <td >Value "SETT" is used if unknown.</td>
      <td >Käytetään arvoa "SETT", jos ei ole tiedossa.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;SttlmTxOrCorpActnEvtTp</td>
      <td>5</td>
      <td >1..1</td>
      <td >SettlementOrCorporateActionEvent35Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SctiesTxTp</td>
      <td>6</td>
      <td >1..1</td>
      <td >SecuritiesTransactionType48Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Prtry</td>
      <td>7</td>
      <td >1..1</td>
      <td >GenericIdentification30</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Id</td>
      <td>8</td>
      <td >1..1</td>
      <td >Exact4AlphaNumericText</td>
      <td >Securities transaction type (code list)</td>
      <td >Arvopaperitapahtuman tyyppi (koodilista</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Issr</td>
      <td>8</td>
      <td >1..1</td>
      <td >Max35Text</td>
      <td >"PMJ"</td>
      <td >"PMJ"</td>
      <td >"PMJ"</td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;SctiesMvmntTp</td>
      <td>5</td>
      <td >1..1</td>
      <td >ReceiveDelivery1Code</td>
      <td >DELI (delivery) or RECE (receive)</td>
      <td >DELI (delivery) tai RECE (receive)</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;Pmt</td>
      <td>5</td>
      <td >1..1</td>
      <td >DeliveryReceiptType2Code</td>
      <td >FREE (separate settelement) or APMT (against payment settlement)</td>
      <td >FREE (separate settelement) tai APMT (against payment settlement)</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;PstngQty</td>
      <td>5</td>
      <td >1..1</td>
      <td >Quantity51Choice</td>
      <td >Quantity of financial instrument</td>
      <td >Rahoitusvälineen lukumäärä</td>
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
      <td >&nbsp;&nbsp;&nbsp;&nbsp;PstngAmt</td>
      <td>5</td>
      <td >1..1</td>
      <td >AmountAndDirection3</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Amt</td>
      <td>6</td>
      <td >1..1</td>
      <td >ActiveOrHistoricCurrencyAndAmount</td>
      <td >Amount of money</td>
      <td >Rahamäärä</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CdtDbt</td>
      <td>6</td>
      <td >1..1</td>
      <td >CreditDebitCode</td>
      <td >Credit or debit indicator</td>
      <td >Credit vai debit indikaattori</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;TradDt</td>
      <td>5</td>
      <td >1..1</td>
      <td >TradeDate8Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Dt</td>
      <td>6</td>
      <td >1..1</td>
      <td >DateAndDateTime2Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DtTm</td>
      <td>7</td>
      <td >1..1</td>
      <td >ISODateTime</td>
      <td >Trade date</td>
      <td >Kauppapäivä</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;FctvSttlmDt</td>
      <td>5</td>
      <td >1..1</td>
      <td >DateAndDateTime2Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DtTm</td>
      <td>6</td>
      <td >1..1</td>
      <td >ISODateTime</td>
      <td >Effective settlement date i.e. date when payment is effected and securities are delivered.</td>
      <td >Tosiasiallinen selvityspäivä eli päivä jolloin maksu ja arvopaperit siirtyvät.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;SttlmDt</td>
      <td>5</td>
      <td >1..1</td>
      <td >SettlementDate17Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Dt</td>
      <td>6</td>
      <td >1..1</td>
      <td >DateAndDateTime2Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DtTm</td>
      <td>7</td>
      <td >1..1</td>
      <td >ISODateTime</td>
      <td >Settlement date</td>
      <td >Selvityspäivä</td>
      <td ></td>
    </tr>
  </tbody>
</table>
