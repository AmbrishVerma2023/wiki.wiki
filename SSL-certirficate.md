# Addison Certificate Setup
1- SSL Cert and SSL Key Creation Steps: • Create a folder (SSL) at your desktop • Go to SSL folder and right click and click on “Git Bash Here” •

 Execute below command in Git bash cmd

         openssl genrsa -out server.key 2048

         openssl req -new -key server.key -out server.csr
and fill the following details

         Country Name (2 letter code) [AU]:US
         State or Province Name (full name) [Some-State]:California
         Locality Name (eg, city) []:Palo Alto
         Organization Name (eg, company) [Internet Widgits Pty Ltd]:Hewlett Packard Enterprise Company
         Organizational Unit Name (eg, section) []: Servers
         Common Name (e.g. server FQDN or YOUR name) []: emdm-uat.its.hpecorp.net 
         Email Address []:xyz@hpe.com
Please enter the following 'extra' attributes to be sent with your certificate request A challenge password []: An optional company name []:

• Now you can see below files in SSL folder server.csr server.key

• Login to below application using HPE credentials and click on “internal certificate” https://myitsupport.ext.hpe.com/myITsupport/ITSArticle?ArticleNumber=000001599

• And click on” Click here to accept agreement and begin enrollment”

• Add below details

         Enterprise Directory Global Group: emdm@groups.int.hpe.com
         Enter EPR-ID: 208885
         Required: Server generated CSR: Copy the generated SSL.Cert value and paste in the box
Click on “click here to continue enrollment”

• Copy the SSL.Cert Copy and paste into Vault docker • Reference URL: https://github.hpe.com/global-it-addison/documentation/blob/master/DeploymentStrategy.md