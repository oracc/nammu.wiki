The communication with the SOAP server occurs in an asynchronous way, meaning that Nammu won't obtain a lemmatised file right after it requests so, since it takes some time for the ORACC server to prepare the response. Instead, these are the steps followed when validating or lemmatising a file:


1. Nammu sends an HTTP POST requests to Nammu containing the project ID, the command that it wants to run (validate, lemmatise, etc.) and the encoded ATF file. 
![SOAP1](https://raw.githubusercontent.com/oracc/nammu/documentation/doc/diagrams/soap/soap1.png)

2. The ORACC server acknowledges it has received the request and returns a `request_id` identifying the process whilst it starts to unpack the ATF and perform the action requested by Nammu.
![SOAP2](https://raw.githubusercontent.com/oracc/nammu/documentation/doc/diagrams/soap/soap2.png)

3. Nammu receives the `request_id` and asks the ORACC server via HTTP GET if the process associated to that `request_id` is done. Nammu will keep on doing this until the server is done, there's an error in the server or it times out. 
![SOAP3](https://raw.githubusercontent.com/oracc/nammu/documentation/doc/diagrams/soap/soap3.png)

4. When the server is done, it returns a `done` string to the client.
![SOAP4](https://raw.githubusercontent.com/oracc/nammu/documentation/doc/diagrams/soap/soap4.png)

5. Once Nammu knows the server is done, it sends another HTTP POST request asking for the results of the process requested in step 1. The HTTP POST contains a SOAP Envelope containing the `request_id` so the server can return the appropriate results.
![SOAP5](https://raw.githubusercontent.com/oracc/nammu/documentation/doc/diagrams/soap/soap5.png)

6. Finally, the server packs the results of the ATF processing/validation/lemmatisation in a zip file encoded in an HTTP POST, which Nammu receives, extracts and presents to the user.
![SOAP6](https://raw.githubusercontent.com/oracc/nammu/documentation/doc/diagrams/soap/soap6.png)
