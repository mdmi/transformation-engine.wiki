## Messages ##

### cdsSample2.xml ###
A CCDA 2.1 ccd document. [Click here to download.](https://github.com/MDMI/MDMI-Transformation-Engine/blob/main/files/cdaSample2.zip) Unzip the file for use.

Use this test message with the ContinuityofCare.mdmi source map. The test message contains general header and allergy, immunization, procedure, problem, and encounter section data. If using your own test message, please make sure 1) YOU DO NOT USE PHI DATA and 2) if you use other sections, e.g., medications, the references for entries in that section will show up in the FHIR result files but the detail bundle resource for that entry will not.
 
### CCDAonFHIRSample.json ###  
[Click here to download.](https://github.com/MDMI/MDMI-Transformation-Engine/blob/main/files/CCDAonFHIRSample.zip) Unzip the file for use.

This message was created from a ccd to fhir transformation. Use this test message with the CCDAonFHIRCompositionGeneralBundle.mdmi source map. If you have your own CDAonFHIR compliance FHIR Bundle, please make sure 1) YOU DO NOT USE PHI DATA and 2) if your use contains other resources besides allergy, immunization, procedure, condition, and encounter, they will not be transformed.  If you do or can create FHIR test message, the HL7 CDA to/from FHIR mapping project would greatly appreciate your contribution.

## Connectathon Swagger ##
A dedicated Swagger implementation has been set up for Connectathon participants. Instructions for its use is the same as the general demonstration site and can be found [here](https://github.com/MDMI/MDMI-Transformation-Engine/wiki/MDMI-Message-Transformations-Using-Swagger).

**Note:** The Swagger URL in the instructions refers to the general demonstration implementation, NOT the setup for Connectathon. Use the URL below.

Please remember, the source message and source MDMI map must be aligned and the source message should be valid. The URL for this Swagger implementation is: http://ec2-13-58-44-77.us-east-2.compute.amazonaws.com:8080/swagger-ui.html


