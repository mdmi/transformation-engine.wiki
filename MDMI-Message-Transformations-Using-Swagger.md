In your web browser, go to the MDMI demonstration Swagger page.  
Click here: 
[![Swagger UI](https://github.com/MDMI/Getting-Started/blob/main/files/images/swagger32.png)](http://ec2-18-117-181-57.us-east-2.compute.amazonaws.com:8282/swagger-ui/index.html?url=/v3/api-docs&validatorUrl=#/mdmi-engine/transformation)

Start by opening the GET /mdmi/transformation section at the top of the page. Click **Try it out**, then **Execute**.

![](https://github.com/MDMI/Getting-Started/blob/main/files/images/swagger1.png)

The **Try it out** button becomes **Cancel** and the results of the execution are displayed. Note the **Server response** block. It contains the names of transformation maps that are active in this implementation.

![](https://github.com/MDMI/Getting-Started/blob/main/files/images/swagger2.png)

Specifically, the “name” elements in the JSON string represent message types. Select the one that represents your message map type and the one to which you want your message transformed.

![](https://github.com/MDMI/Getting-Started/blob/main/files/images/swagger3.png)

Activate the **POST /mdmi/transformation** section by clicking the **Try it out** button. Enter the message type names in the **source** and **target** entry fields.

![](https://github.com/MDMI/Getting-Started/blob/main/files/images/Swagger5.png)

In the **message** block click the **Browse** button to upload your source message. Then click **Execute**. The transformed message is displayed in the **Responses** block.