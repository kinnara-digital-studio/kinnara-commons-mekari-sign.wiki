# Welcome to the kinnara-commons-mekari-sign wiki! #

PDF eSign using Mekari API documentation.

## Postman Documentation

You can get the postman documentation from [here](https://documenter.getpostman.com/view/21582074/2s93K1oecc#intro).

## Mekari eSign contains : 
* Global sign
* PSrE sign
* eMeterai
* eKYC
* Auto Sign
* Bulk Sign

## Overview

Digital signature is an advanced signature could be a secure, electronic way to affirm the realness and astuteness of a report or message utilizing encryption.
* **Global sign** : Worldwide Sign may be a particular type of computerized signature by Mekari eSign that's a universally recognized Certificate Specialist (CA), satisfactory in a wide extend of universal uses of common computerized marks. To approve Worldwide marking legitimacy you'll open the archive utilizing the AdobeReader DC desktop application on the signature board validator.
![image](https://github.com/kinnara-digital-studio/kinnara-commons-mekari-sign/assets/163828168/1b6a78c9-667f-46ec-8c5c-b61af5d83ec4)
* **PSrE sign** : PSrE Sign could be a particular sort of computerized signature by Mekari eSign that particularly complies with the Indonesian Government beneath the Indonesian Certification Specialist (CA) which is directed by the Service of Communication and Informatics (Kemenkominfo). To approve PSrE marking legitimacy you'll be able yield the report through this link [https://tte.kominfo.go.id/verifyPDF](https://tte.kominfo.go.id/verifyPDF).
* **eMeterai** : e-Meterai could be a particular sort of electronic stamp with unmistakable highlights and security components issued by the Peruri. To approve e-Meterai electronic stamp legitimacy you'll yield the archive through this link [https://verification.peruri.co.id/](https://verification.peruri.co.id/).
* **eKYC** : eKYC, or electronic Know Your Client, could be a computerized prepare for confirming the personality of clients. It replaces conventional, paper-based KYC forms, leveraging innovation to streamline and robotize character confirmation. 
* **Auto Sign** : The archive era handle can be overwhelming since it requires much exertion to be entered physically and with the auto-sign highlight, a tall number of records for day by day commerce can be marked naturally by underwriters.
* **Bulk Sign** : Marking a tall number of records for the day by day trade of records can be overwhelming since it requires much exertion to be entered physically. With the bulk-sign include, the underwriter can sign numerous reports at as it were one ask. 

## FlowChart
Here is the flowchart of Mekari eSign, for the details you can check this out from this [link](https://drive.google.com/file/d/1IaF37UxNFVxHj-jMasqnvpWdu6K72FhU/view?usp=drive_link).
![Mekari eSign drawio](https://github.com/kinnara-digital-studio/kinnara-commons-mekari-sign/assets/163828168/0377cb49-3a31-4757-8409-bf57d9a70e3c)


```mermaid 
flowchart TD 
     B --> L[Client ID and Client Secret]
     C --> M[Authorization Code]
     D --> N[Bearer Token]
     subgraph Requestor
          A([Start]) --> B[Get Client ID and Client Secret]
          C
          D
          O --> P{Request Auto Sign}
          P -- Yes --> E[Request Auto sign by global sign digital signature]
          P -- No --> F[Request sign the document by global sign digital signature]
          
     end

     subgraph Mekari
          L --> C["Get Authorized Code (via browser)"]
          M --> D[Get User Auth Token]
          N --> O[Upload document and request sign]
          E --> G{eKYC Request}; 
          F --> G{eKYC Request};
          G -- Yes --> H[Signed Document]
          G -- Yes --> I[Signed Manually]
          I -- Yes --> H[Signed Document]
          G -- No --> J[Preview Document]
          H --> K([End]); 
          J --> K([End]);
     end
```

## Change Log ##


