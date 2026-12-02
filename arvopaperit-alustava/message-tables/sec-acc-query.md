# Arvopaperitilin tietojen kysely / Securities account information query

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
      <td >InfReqOpng</td>
      <td>1</td>
      <td >1..1</td>
      <td >InformationRequestOpeningV01</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;InvstgtnId</td>
      <td>2</td>
      <td >1..1</td>
      <td >Max35Text</td>
      <td >Investigation identification</td>
      <td >Tapauksen tunniste</td>
      <td >Fallets kod</td>
    </tr>
    <tr>
      <td >&nbsp;LglMndBsis</td>
      <td>2</td>
      <td >1..1</td>
      <td >LegalMandate1</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;Prgrph</td>
      <td>3</td>
      <td >1..1</td>
      <td >Max35Text</td>
      <td >Legal mandate basis</td>
      <td >Laillisuusperuste</td>
      <td >Laglighetsgrund</td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;Dsclmr</td>
      <td>3</td>
      <td >0..1</td>
      <td >Max350Text</td>
      <td >Description of legal mandate basis</td>
      <td >Laillisuusperusteen kuvaus</td>
      <td >Beskrivning av laglighetsgrunden</td>
    </tr>
    <tr>  
      <td >&nbsp;CnfdtltySts</td>
      <td>2</td>
      <td >1..1</td>
      <td >YesNoIndicator</td>
      <td >always "true"</td>
      <td >aina "true"</td>
      <td >alltid "true"</td>
    </tr>
    <tr>
      <td >&nbsp;InvstgtnPrd</td>
      <td>2</td>
      <td >1..1</td>
      <td >DateOrDateTimePeriodChoice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;Dt</td>
      <td>3</td>
      <td >1..1</td>
      <td >DatePeriodDetails</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;FrDt</td>
      <td>4</td>
      <td >1..1</td>
      <td >ISODate</td>
      <td >Investigation period start date. When requesting content of a securities account on a given date, FrDt and ToDt are the same.</td>
      <td >Hakuaikavälin alkamispäivä. Kun haetaan arvopaperitilin sisältöä tiettynä päivänä, FrDt ja ToDt ovat sama päivä.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;ToDt</td>
      <td>4</td>
      <td >1..1</td>
      <td >ISODate</td>
      <td >Investigation period end date. When requesting content of a securities account on a given date, FrDt and ToDt are the same.</td>
      <td >Hakuaikavälin päättymispäivä. Kun haetaan arvopaperitilin sisältöä tiettynä päivänä, FrDt ja ToDt ovat sama päivä.</td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;SchCrit
      </td>
      <td>2</td>
      <td >1..1</td>
      <td >SearchCriteria1Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;Acct</td>
      <td>3</td>
      <td >1..1</td>
      <td >AccountAndParties1</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;Id</td>
      <td>4</td>
      <td >1..1</td>
      <td >CashAccount25</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;Id</td>
      <td>5</td>
      <td >1..1</td>
      <td >AccountIdentification4Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;IBAN</td>
      <td>6</td>
      <td >0..1</td>
      <td >IBAN2007Identifier</td>
      <td >Account identification of the requested account in IBAN format.<br>
      Used only when the requested account has an IBAN account indentification. Either SchCrit/Acct/Id/Id/IBAN or SchCrit/Acct/Id/Id/Othr must be included in the message.</td>
      <td >Haettavan tilin IBAN-muotoinen tilinumero.<br>
      Käytetään kun hakukohteena olevalla tilillä on IBAN-muotoinen tilinumero. Joko SchCrit/Acct/Id/Id/IBAN tai SchCrit/Acct/Id/Id/Othr on oltava sanomassa.
      </td>
      <td >Kontonummer för kontot som söks i IBAN-format.<br> Används när kontot som söks har ett kontonummer i IBAN-format. Antingen SchCrit/Acct/Id/Id/IBAN eller SchCrit/Acct/Id/Id/Othr ska inkluderas i meddelandet.</td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Othr</td>
      <td>6</td>
      <td >0..1</td>
      <td >GenericAccountIdentification1</td>
      <td >Account information of a non-IBAN account. Either SchCrit/Acct/Id/Id/IBAN or SchCrit/Acct/Id/Id/Othr must be included in the message.</td>
      <td >Ei-IBAN tilin tiedot. Joko SchCrit/Acct/Id/Id/IBAN tai SchCrit/Acct/Id/Id/Othr on oltava sanomassa.</td>
      <td >TODO Antingen SchCrit/Acct/Id/Id/IBAN eller SchCrit/Acct/Id/Id/Othr ska inkluderas i meddelandet.</td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Id</td>
      <td>7</td>
      <td >1..1</td>
      <td >Max34Text</td>
      <td >Account identification of the requested account, if the account is not an IBAN account. If the account number is over 34 characters long, the value is set as 1 and the actual account number is in field SchCrit/Acct/Id/Nm.</td>
      <td >Haettavan tilin tilinumero, jos kyseessä ei ole IBAN-tili. Jos tilinumero on yli 34 merkkiä pitkä, asetetaan arvoksi 1 ja tilinumero annetaan SchCrit/Acct/Id/Nm kentässä.</td>
      <td >Kontonummer för kontot som söks om det inte är ett IBAN-konto. Om kontonumret är över 34 tecken lång värdet är 1 och den verkliga kontonumret ges i fältet SchCrit/Acct/Id/Nm.</td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SchmeNm</td>
      <td>7</td>
      <td >0..1</td>
      <td >AccountSchemeName1Choice</td>
      <td >Only used when the requested account is not an IBAN account.</td>
      <td >Käytetään ainoastaan, kun hakukohteena ei ole IBAN-tili. </td>
      <td >Används bara när sökobjektet inte är ett IBAN-konto.</td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cd</td>
      <td>8</td>
      <td >1..1</td>
      <td >ExternalAccountIdentification1Code</td>
      <td >Only used when the requested account is not an IBAN account. The value is "GLID" if the account number is over 34 characters long, otherwise "OTHR".</td>
      <td >Käytetään ainoastaan, kun hakukohteena ei ole IBAN-tili. Arvona "GLID", jos tilinumero on yli 34 merkkiä pitkä, muutoin "OTHR".</td>
      <td >Används bara när sökobjektet inte är ett IBAN-konto. Värdet är "GLID" om kontonumret är över 34 tecken lång, annars "OTHR".</td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;Nm</td>
      <td>5</td>
      <td >0..1</td>
      <td >Max70Text</td>
      <td >If the requested account number is over 34 characters long, the account number is reported here. Otherwise the field is not used.</td>
      <td >Jos haettavan tilin tilinumero on yli 34 merkkiä pitkä, ilmoitetaan tilinumero tässä kentässä. Muutoin kenttää ei käytetä.</td>
      <td >Om kontonumret som sökas är över 34 tecken lång, reporteras kontonumret i det här fältet. Annars fältet används inte.</td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;InvstgtdPties</td>
      <td>4</td>
      <td >1..1</td>
      <td >InvestigatedParties1Choice</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;Cd</td>
      <td>5</td>
      <td >1..1</td>
      <td >InvestigatedParties1Code</td>
      <td >"ALLP"</td>
      <td >"ALLP"</td>
      <td >"ALLP"</td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;AuthrtyReqTp</td>
      <td>4</td>
      <td >1..n</td>
      <td >AuthorityRequestType1</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;MsgNmId</td>
      <td>5</td>
      <td >1..1</td>
      <td >Max35Text</td>
      <td >Message identification of the requested response message. The messages are semt.002.001.12 and fin.sec.001.01 when requesting securities account content, and semt.017.001.14 when requesting transactions of a securities account.</td>
      <td >Halutun vastaussanoman tunniste. Sanomat ovat semt.002.001.12 ja fin.sec.001.01 kun haetaan arvopaperitilin sisältöä, ja semt.017.001.14 kun haetaan arvopaperitilin tapahtumia.</td>
      <td >Identifierare för önskat svarsmeddelande. .</td>
    </tr>
    <tr>
      <td >&nbsp;SplmtryData</td>
      <td>2</td>
      <td >1..1</td>
      <td >SupplementaryData1</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;Envlp</td>
      <td>3</td>
      <td >1..1</td>
      <td >SupplementaryDataEnvelope1</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;Document</td>
      <td>4</td>
      <td >1..1</td>
      <td >Document</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;InfReqFin012</td>
      <td>5</td>
      <td >1..1</td>
      <td >InformationRequestFIN012</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;AuthorityInquiry</td>
      <td>6</td>
      <td >1..1</td>
      <td >AuthorityInquirySet</td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OfficialId</td>
      <td>7</td>
      <td >1..1</td>
      <td >Max140Text</td>
      <td >Identification of official sending the request</td>
      <td >Kyselyn lähettävän viranomaisen tunniste</td>
      <td >Identifierare för myndigheten som skickar förfrågan</td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OfficialSuperiorId</td>
      <td>7</td>
      <td >1..1</td>
      <td >Max140Text</td>
      <td >Identification of official approving the request</td>
      <td >Kyselyn hyväksyvän viranomaisen tunniste</td>
      <td >Identifierare för myndigheten som godkänner förfrågan</td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OfficialOrgId</td>
      <td>7</td>
      <td >1..1</td>
      <td >Max140Text</td>
      <td >Organisation identification of the requesting authority</td>
      <td >Kyselevän viranomaisen organisaation tunniste</td>
      <td >Identifierare för den frågande myndighetens organisation</td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RequestedDataSources</td>
      <td>6</td>
      <td >1..1</td>
      <td ></td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DataSourceOrgId</td>
      <td>7</td>
      <td >1..1</td>
      <td >Max35Text</td>
      <td >Data supplier to whom the request is directed (Business ID). The field is not forwarded to the data supplier.</td>
      <td >Tiedonluovuttaja, jolle kysely on osoitettu (Y-tunnus). Kenttää ei välitetä tiedonluovuttajalle.</td>
      <td >Uppgiftslämnare till vilken förfrågan tilldelats (FO-nummer). Fältet skickas inte till uppgiftslämnaren.</td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;InvestigationType
      </td>
      <td>6</td>
      <td >1..1</td>
      <td ></td>
      <td ></td>
      <td ></td>
      <td ></td>
    </tr>
    <tr>
      <td >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;InvestigationTypeCode</td>
      <td>7</td>
      <td >1..1</td>
      <td >InvestigationTypeCode</td>
      <td >If requesting securities account transactions, the element is sent with value "TRAN".<br> If requesting content of a securities account, the element is send with value "BALN".</td>
      <td >Jos haetaan arvopaperitilin tilitapahtumia, lähetetään elementti arvolla "TRAN". <br>Jos haetaan arvopaperitilin sisältöä, lähetetään elementti arvolla "BALN".</td>
      <td ></td>
    </tr>
  </tbody>
</table>


