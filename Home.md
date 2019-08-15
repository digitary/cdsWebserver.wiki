The following is a list of changes introduced in various commits across the Directory Server / Network Server and PESC SDK

(Directory Server)
- GEOCODE added as a valid SchoolCodeType
- Amends to CSV Upload functionality to facilitate uploading GEOCODE and non-US/Canadian Institutions
- Created discrete, maintainable SchoolCodeType enum
- Column amendments in Organization table to add "country" as a valid field (using 2 char ISO3166 code)
- Amended maxSize of address related data types to bring in line with PESC XSD maxima
 - Typographic fix that was breaking Spring/Hibernate from auto populating Organization Country field
 - Revert unnecessary renaming of logger
 - Replace multiple if statements for xsdSafeOrganizationCity with rightPad invocation to slim things down

(Network Server)
 - Uplift CollegeTranscript version to v1.8 (in line with uplifted PESC SDK)
 - Uplift references to Coremain from 1.14 to 1.19 in line with uplifted PESC SDK
 - Uplift references to AcademicRecord from 1.9 to 1.13 in line with uplifted PESC SDK
 - Introduce reference to CountryAlpha2CodeSimpleType (ISO3166 2 character country code, in line with PESC SDK)
 - Add GEOCODE as a valid SchoolCodeType
 - Introduce Country to the TranscriptRequestBuilder (facilitating global addresses outside of the US and Canada)
 - Introduce handling to create InternationalSourceDestinationType in TranscriptRequestBuilder as well as DomesticSourceDestinationType (previously defaulted to Domestic in all cases)
 - Introduce "originating_transaction_id" request parameter to DocumentController: network server's sending college transcripts may make use of this parameter to send through the transaction id of the original transcript request as stored on the requestor's database
 - Amended TranscriptRequestController's source organization details construction to account for global -v- US/Canadian addresses and requisite fields
 - Amended TranscriptRequestController.transcriptRequest to ascertain fileFormat for CollegeTranscript from the fileFormat field of the TranscriptRequestDto
 - Amended pom.xml to reference version 0.0.2 of the PESC SDK
 - Removal of hardcoded strings for country values and replaced with CountryAlpha2CodeSimpleType
 - Reordering of imports in FileProcessorService, TranscriptAcknowledgementService

(PESC SDK)
 - Uplift SDK version to 0.0.2
 - Uplift CollegeTranscript version to v1.8 (in line with uplifted PESC SDK)
 - Uplift Coremain from 1.14 to 1.19 in line with uplifted PESC SDK
 - Uplift AcademicRecord from 1.9 to 1.13 in line with uplifted PESC SDK
 - Amend files to use CountryAlpha2CodeSimpleType for country code references
