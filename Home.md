
Validate an IDS xml document against the IDS schema and return back warnings and errors.
***


***HTTP Verb***: POST

***URL***: https://api.glidewelldigitalservices.com/ids/validator

***Headers***:

| | |
| ------------- |:-------------:|
| Content-Type  | application/xml |
| x-api-key     | nHv8vA52uiaDTBGzOtnMRV8fl0i27Vt1HdKA8Vs3 |



***Request Body*** (**sample **only)
```
<ids:IDS IDSGUID="00000000-0000-0000-0000-000000000000"  xmlns:ids="http://www.iso.org/2014/IDS/18618" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.iso.org/2014/IDS/18618 https://s3.amazonaws.com/ids-file-catalog/IDS.XSD">
	<ids:IDSSource HostName="JSmith-PC" IPAddress="10.0.0.1" IPAddress6="2001:cdba::3257:9652" MACAddress="6C-F0-49-B9-A1-86" OperatorID="WORK\J.Smith" NetworkDomain="WORK.local" SystemName="IOS FastDesign Lab" SystemID="1.0.8832.1" SystemVersion="1.2.3"/>
	<ids:Submission GUID="C007F347-0825-4C53-B61A-DDF7C190C33D" DateUTCSubmitted="2002-10-10T12:00:00-05:00" DateUTCReceived="2002-10-10T12:00:00-05:00">
		<ids:Originator GUID="EF8B5391-931F-4433-954A-AA9FF5A21847" Name="New Originator" BusinessType="OTH"/>
		<ids:Cases>
			<ids:Case GUID="1AC14244-7BF3-4E32-A432-1C021B1A89DA" CaseDateUTCCreated="2016-06-14T12:10:44Z">
				<ids:Patient ReferenceID="C308C8A2-FA2C-4141-87EC-7A167FCC0EA8"/>
				<ids:Orders>
					<ids:Order ReferenceID="0fff67cd-12eb-423b-8eea-c22a3fba417d"/>
				</ids:Orders>
			</ids:Case>
		</ids:Cases>
	</ids:Submission>
	<ids:Catalogs>
		<ids:ProductCatalogs/>
		<ids:FileCatalog>
			<ids:IdsFile Name="file:///C:/Cases/My Case 2_3/Export/My Case 2/My Case 2-3/My Case 2-3-b00.stl" FileType="stl" GUID="B1187EE8-6C80-4F85-A3D7-0744B13E24C9" FileContentType="SCAN"/>
			<ids:IdsFile Name="file:///C:/Cases/My Case 2_3/Export/My Case 2/My Case 2-3/My Case 2-3-b00.igs" FileType="igs" GUID="B1187EE8-6C80-4F85-A3D7-0744B13E24C9" FileContentType="OTHER"/>
			<ids:IdsFile Name="file:///C:/Cases/My Case 2_3/Export/My Case 2/My Case 2-3/My Case 2-3-separator_boundary.txt" FileType="txt" GUID="B1187EE8-6C80-4F85-A3D7-0744B13E24C9" FileContentType="OTHER"/>
		</ids:FileCatalog>
		<ids:CADDataCatalog>
			
		</ids:IdMapCatalog>
	</ids:Catalogs>
</ids:IDS>
```

***


***Response Body***
```
{
  "valid": false,
  "errors": [
    "[error] cvc-complex-type.4: Attribute 'IDSVersion' must appear on element 'ids:IDS'. (1:212)"
  ],
  "warnings": [
    "[warning] SchemaLocation: schemaLocation value = 'http://www.iso.org/2014/IDS/18618' must have even number of URI's. (1:212)"
  ]
}
```





