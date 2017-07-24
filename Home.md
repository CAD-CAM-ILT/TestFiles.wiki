
Validate an IDS xml document against the IDS schema and return back warnings and errors.
***


***HTTP Verb***: POST

***URL***: https://api.glidewelldigitalservices.com/ids/validator

***Headers***:

| | |
| ------------- |:-------------:|
| Content-Type  | application/xml |
| x-api-key     | nHv8vA52uiaDTBGzOtnMRV8fl0i27Vt1HdKA8Vs3 |



***Request Body*** (sample only)
```
<ids:IDS IDSGUID="00000000-0000-0000-0000-000000000000" IDSVersion="2.0" xmlns:ids="http://www.iso.org/2014/IDS/18618" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.iso.org/2014/IDS/18618 https://s3.amazonaws.com/ids-file-catalog/IDS.XSD">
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
			<ids:Scans>
				<ids:Scan GUID="A3345355-609F-4387-BDA2-CBA1A1488E16" ScanType="MODEL" Accuracy="HIGHDEFINITION" Range="2,3,4,5">
					<ids:Scanner Brand="IOS" Model="FastScan Lab" Version="1.0" SerialNumber="Unknown"/>
					<ids:ScanSystem Brand="IOS" Model="FastScan Lab" Version="1.0"/>
					<ids:OcclusalDirection X="0" Y="-1" Z="0"/>
					<ids:Teeth>
						<ids:Tooth Number="2"/>
						<ids:Tooth Number="3"/>
						<ids:Tooth Number="4"/>
						<ids:Tooth Number="5"/>
					</ids:Teeth>
					<ids:ScanFiles>
						<ids:ScanFile ReferenceID="7ef8d5e7-fa8d-42c4-911d-92128606d5e7"/>
						<ids:ScanFile ReferenceID="9214f849-9ac0-45de-9198-14180c37dafd"/>
					</ids:ScanFiles>
				</ids:Scan>
				<ids:Scan ScanType="MODEL" GUID="97D7053A-1C5F-454B-B9AA-C5866F5F4D0B" Accuracy="STANDARD" Range="28,29,30,31">
					<ids:Scanner Brand="IOS" Model="FastScan Lab" Version="1.0" SerialNumber="Unknown"/>
					<ids:ScanSystem Brand="IOS" Model="FastScan Lab" Version="1.0"/>
					<ids:OcclusalDirection X="0" Y="1" Z="0"/>
					<ids:Teeth>
						<ids:Tooth Number="28"/>
						<ids:Tooth Number="29"/>
						<ids:Tooth Number="30"/>
						<ids:Tooth Number="31"/>
					</ids:Teeth>
					<ids:ScanFiles>
						<ids:ScanFile ReferenceID="245c60cf-0b02-4aeb-8137-7d4ad4a6cdb6"/>
						<ids:ScanFile ReferenceID="e9d7f571-5ccc-4fdc-8bf6-5af6f8535954"/>
					</ids:ScanFiles>
				</ids:Scan>
			</ids:Scans>
			<ids:Designs>
				<ids:Design GUID="666A0C60-E5E2-40CC-83F2-5C376DDD1BA4" Name="3" ProductGUID="cf237840-5f41-4f8d-8c62-6b66426204d2" RestorationGUID="107face6-fc51-4366-805d-2ee23014d835">
					<ids:DesignProperties MinimumThickness="0.6">
						<ids:ToolRadiusCompensation Done="true" Radius="0.7"/>
						<ids:UndercutsRemoved Done="true" DraftAngle="1"/>
						<ids:InsertionDirection X="0" Y="0" Z="1"/>
						<ids:BoundingBox>
							<ids:Point X="-5.722727" Y="-6.030636" Z="-3.371456"/>
							<ids:Point X="5.722727" Y="6.030636" Z="3.371456"/>
						</ids:BoundingBox>
					</ids:DesignProperties>
					<ids:DesignFiles>
						<ids:DesignFile ReferenceID="16563e82-a76d-54f7-39a1-7f298f2a254c">
							<ids:Teeth>
								<ids:Tooth Number="3"/>
							</ids:Teeth>
						</ids:DesignFile>
						<ids:DesignFile ReferenceID="2f569c85-a74b-44f6-b8f7-7f291b1e613e">
							<ids:Teeth>
								<ids:Tooth Number="3"/>
							</ids:Teeth>
						</ids:DesignFile>
					</ids:DesignFiles>
					<ids:InternalMarginLines>
						<ids:MarginPoint Index="1" X="-5.722727" Y="-6.030636" Z="-3.371456"/>
					</ids:InternalMarginLines>
					<ids:ExternalMarginLines>
						<ids:MarginPoint Index="1" X="-4.722727" Y="-5.030636" Z="-6.371456"/>
					</ids:ExternalMarginLines>
					<ids:PartingLine>
						<ids:DesignFile ReferenceID="758213c4-c1f2-4bc9-bb67-b36a5c351bea">
							<ids:Teeth>
								<ids:Tooth Number="3"/>
							</ids:Teeth>
						</ids:DesignFile>
					</ids:PartingLine>
				</ids:Design>
			</ids:Designs>
		</ids:CADDataCatalog>
		<ids:DentistCatalog>
			<ids:Dentist GUID="770E8671-426A-4AC9-AF1B-9FE2097A4262" LastName="McHauel" FirstName="Andrew" MiddleName="Ti" Title="Mr" BusinessPhone="2345677889">
				<ids:Contact Name="McHauel, Andrew"/>
			</ids:Dentist>
		</ids:DentistCatalog>
		<ids:PatientCatalog>
			<ids:Patient GUID="C308C8A2-FA2C-4141-87EC-7A167FCC0EA8" LastName="sdrgsdf" FirstName="xcvbxc" MiddleName="" DateOfBirth="0001-01-01"/>
		</ids:PatientCatalog>
		<ids:OrderCatalog>
			<ids:Order GUID="0fff67cd-12eb-423b-8eea-c22a3fba417d" OrderType="OTHER">
				<ids:Dentist ReferenceID="969911D3-B712-46F5-9033-EABD749758E7"/>
				<ids:Products>
					<ids:Product Brand="" GUID="cf237840-5f41-4f8d-8c62-6b66426204d2">
						<ids:Material GUID="3F167F42-DD3E-4479-BB67-C292894CF082" Class="All Ceramic" Brand="Obsidian"/>
						<ids:Restorations>
							<ids:Restoration Index="1" RType="SINGLE" Quantity="1" GUID="107face6-fc51-4366-805d-2ee23014d835">
								<ids:Teeth>
									<ids:Tooth Number="3">
										<ids:Shading Hue="Red" Chroma="B3" Vendor="Vita"/>
										<ids:Staining OcclusalValue="Light" OcclusalColor="A1" CervicalColor="C1"/>
										<ids:AdjacentTeethNodes Value="2,4" />
										<ids:OpposingDentition Value="30" />
									</ids:Tooth>
								</ids:Teeth>
								<ids:ReinforcementMethod Value="Wire">
									<ids:Description>Optional additional material that can be added to strengthen the restoration</ids:Description>
								</ids:ReinforcementMethod>
							</ids:Restoration>
						</ids:Restorations>
					</ids:Product>
				</ids:Products>
				<ids:Designs>
					<ids:Design ReferenceID="666A0C60-E5E2-40CC-83F2-5C376DDD1BA4"/>
				</ids:Designs>
				<ids:DeliveryRequests>
					<ids:DeliveryRequest DateUTCRequestedDelivery="0001-01-01T00:00:00"/>
				</ids:DeliveryRequests>
				<ids:Status StatusCode="Designed"/>
				<ids:TeethInfo>
					<ids:Edentulous Number="1"/>
					<ids:Edentulous Number="16"/>
					<ids:Edentulous Number="17"/>
					<ids:Edentulous Number="32"/>
				</ids:TeethInfo>
			</ids:Order>
		</ids:OrderCatalog>
		<ids:IdMapCatalog>
			<ids:IdMapItem GUID="D35F6294-7EDC-44E4-81CD-0FCFEEE57DCF">
				<ids:AlternateId IdRole="Originator" SourceSystem="FastDesign" IdValue="4df9ed42-eb3b-452b-9ecf-033a80e995c3"/>
				<ids:AlternateId IdRole="Provider" SourceSystem="DLPLUS" IdValue="OBH13"/>
			</ids:IdMapItem>
			<ids:IdMapItem GUID="C308C8A2-FA2C-4141-87EC-7A167FCC0EA8">
				<ids:AlternateId IdRole="Originator" SourceSystem="FastDesign" IdValue="c255efda-6737-498d-949c-352c77b32421"/>
			</ids:IdMapItem>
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





