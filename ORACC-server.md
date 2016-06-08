The ORACC server is hosted at University of Pennsylvania (Philadelphia) and maintained by Prof. Steve Tinney. 

It provides with SOAP web services for validation and lemmatisation of ATF files, as well as other advanced uses not yet implemented in Nammu. 

Nammu acts as a SOAP client, requesting the server to validate and lemmatise ATF files, and then presents the server output in the GUI.

# SOAP
SOAP (Simple Object Access Protocol) is a protocol specification for exchanging structured information in the implementation of web services via HTTP. It attaches XML text in [WSDL](https://en.wikipedia.org/wiki/Web_Services_Description_Language) (Web Service Domain Language) as part of the HTTP request exchanged in the communication.

The ORACC server is a SOAP server, and it's permanently listening for new SOAP requests coming from clients like Nammu. The type of requests Nammu does at the moment are for lemmatising and validating ATF files, although the server provides with more functionality which Nammu will consume in future stages of development. 

#### Asynchronous communication
 * See the steps followed during the ATF validation/lemmatisation process [here](SOAP Asynch Communication Steps).

#### SOAP Envelopes
 * Structured information embedded in the HTTP POST sent to the ORACC server is contained inside a [SOAP Envelope](http://www.w3schools.com/xml/xml_soap.asp). See an ORACC example [here](SOAP Envelopes in ORACC).

#### HTTP messages 
 * See more on the format of the HTTP message sent to the ORACC server [here](HTTP messages sent to ORACC server).


