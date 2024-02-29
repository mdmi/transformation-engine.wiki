### API Test (Postman) ###
Postman is a popular tool for API development. It is a standalone application available at https://www.postman.com/

A set of Postman API requests is provided for ease of use. Download this zip file, [MDMI_Demo.zip,](https://github.com/MDMI/Getting-Started/blob/main/files/MDMI_Demo.zip) and expand it. The resultant file is *MDMI_Demo.json*.

#### Using the Prepackaged Requests ####
After installing Postman, download and expand the zip file as described above. From within Postman, click the **Import** button at the top of the left pane and select this file. It will create a "collection" named **MDIX Demonstration**. This provides six requests:
- GET Get  
- POST CDAtoFHIR  
- POST FHIR2CDA  
- POST V2toFHIR  
- POST SBHAtoFHIR 
- POST SBHAtoCDA  

#### Running Postman ####
The POST requests are used for message transformation. For example, to transform a CDA message, click on **POST CDAtoFHIR** from the left pane. 

![](https://github.com/MDMI/Getting-Started/blob/main/files/images/Postman2.png)

In the right pane, click on **Body** as shown. In this example, `{(test-url)}` is a Postman variable set to http://localhost:8282/mdmi/transformation.


![CDAtoFHIR](https://github.com/MDMI/Getting-Started/blob/main/files/images/Postman1.png)

From there click the **Select Files** button and enter your message file.

![](https://github.com/MDMI/Getting-Started/blob/main/files/images/Postman3.png)


At this point you can run by clicking the **Send** button in the upper right of the window. The resultant message will appear at the bottom of the right pane.
<!--
#### Creating POST Requests ####
In Postman, create a new request with this information:  
**Type:** POST  
**URL:** http://localhost:5000/mdmi/transformation  
**Params Keys**  
*source:* CDAR2.ContinuityOfCareDocument (MDMI source map)   
*target:* FHIRR4JSON.MasterBundle (MDMI target map)  
**Body Key**  
*message:* your CDA source message file  
-->