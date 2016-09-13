Willkommen bei der pk-one - pvclan Schnittstelle

Neben dem Schema das die Schnittstelle normiert liegt eine Klasse Bei die JSON nach XML wandelt um es der Validierung durch einen Schemavalidator zu zuführen.

Die Methode parse der Klasse JSON2SAX übernimmt das parsen des JSON und erzeugt eine SAX-Event-Folge Benutzt kann sie folgendermassen werden

		InputStream is = getClass().getResourceAsStream("EKSimExecuteResponse.json"); 
		SchemaFactory factory = SchemaFactory.newInstance(XMLConstants.W3C_XML_SCHEMA_NS_URI);
		Schema schema = factory.newSchema(getClass().getResource("/ch/claninfo/pkone/pkOne-Meldungen.xsd"));
		ValidatorHandler validator = schema.newValidatorHandler();
		JSON2SAX.parse(new InputStreamReader(is), "EKSimExecuteResponse", validator);
