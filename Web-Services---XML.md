Commonly used formats: JSON and XML
### XML (eXtensible Markup Language)
* tags (indicate the beginning and end of elements)
* Attributes (Keyword-value pairs on the opening tag of XML)
* serialize and deserialize (Convert data in one program into a common format that can be stored and/or transmitted between systems in a programming language-independent manner)
* elements (Nodes) and Text
* primary purpose is to help information systems** share structured data**
* It started as a simplifies subset of the **Standard Generalized Markup Language (SGML)** and is designed to be relatively human-legible

#### XML Schema Contract (Describing a **contract** as to what is an acceptable XML)
**XML validation** - an act of taking a document and a Schema Contract, which itself is also an XML document, and then sending to the Validator.
Languages:
* Document Type Definition (DTD)
* Standard Generalized Markup Language (SGML)
* **XML Schema from W3C - (XSD)**
   * xs:element
   * xs:sequence
   * xs:complexType, xs:simpleType
   * Constraints - name, type, minOccurs, maxOccurs, value
   * Datatypes - xs:string, xs:date, xs:dateTime, xs:decimal, xs:integer
   