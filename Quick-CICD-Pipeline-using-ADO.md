# ADO Pipelines step by step

## 1. Create a new Connected App in Your Salesforce Instance
* Enable Oauth Settings
* Make sure to have (api, refresh_token, offline_access, web)
* Set up a callback URL (can Be anything) we used https://cicd.com in our example
* Enable digital Signatures (we will set up later)
* Save
![image](https://user-images.githubusercontent.com/827323/220837719-cf25d760-bca2-43e2-81f5-193307d040e4.png)

## 2. Create a Digital Certificate Signature to use with the SSO process.
The Certificate can be self-signed or C.A Signed depending on the security requirements of your company. We will show the process`` of a Self-Signed Certificate
* From your prompt generate the intermediate digital Signature file:
`openssl genpkey -des3 -algorithm RSA -pass pass:SomePassword -out server.pass.key -pkeyopt rsa_keygen_bits:2048` (make sure to change the password to something you will remember)
* Generate the .key file
`openssl rsa -passin pass:SomePassword -in server.pass.key -out server.key`
* Generate the signing request:
`openssl req -new -key server.key -out server.csr` (Follow the on screen prompts)
* Sign the request with your signature
`openssl x509 -req -sha256 -days 365 -in server.csr -signkey server.key -out server.crt`
* Edit your connected app and add the .crt file as the certificate
* Click on manage on the connected app and edit policies.
* Change the permitted users option to Admin approved users are pre-authorized and save
* On prfile or permission set add the profile/permission set assigned to your CI/CD user

