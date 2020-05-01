The lay-out of the output of the CDA.xsl follows the same outlines for every CDA document

<table>
<caption>ClinicalDocument.title and effectiveTime</caption>
<tbody>
<tr>
<td>div element with id <I>documentheader</i> containing the most import details as far as available in the document:

* Patient demographics (name, date of birth, age, gender, patient ID
* Patient guardian details
* Consent details
* Encounter details
* DocumentationOf details
* InFulfillmentOf details
* Author details
* Table of Contents button (unless javascript is off or if there are no sections to build a table of contents from)
</td>
</tr>
<tr>
<td>div element with id <i>documentbody</i> containing the nonXMLBody or structuredBody contents. Each section has a header tag starting from 3 (&lt;h3&gt;). Sub sections go to (&lt;h4&gt;) etc. From any section the following things are rendered:

* Title
* Code
* Author, Informant, Subject
* Text
</td>
</tr>
<tr>
<td>div element with id <i>documentfooter</i> containing all CDA Header details: 

* Document
* Custodian
* Patient
* Author
* Authenticator
* Legal Authenticator
* Informant
* etc.
</td>
</tr>
</tbody>
</table>