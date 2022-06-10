# Globus Access

This page contains instructions for setting up Globus access to RFI and Baskerville endpoints. 

In order to access the RFI endpoints you must have an ORCID Globus account and your ORCID must registered with RFI (contact RFI AI team) so that we can map it to your STFC FedID behind the scenes.

To access the Baskerville endpoints you must have a GlobusID account linked to your ORCID Globus account, and you need to have your Baskerville FedID credentials and access to an authenticator app (such as Google Authenticator).

In general there are at least 4 accounts involved in setting up Globus connectivity between RFI and Baskerville:

| Account           | Description                                                                                                                                                                 |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| STFC FedID        | STFC FedID and password that you use to log into Guacamole or your DI administrated laptop. <br/>This account can also be an RFI issued FedID if you don't have an STFC FedID. |
| Baskerville FedID | Baskerville FedID and password that you use to log into Baskerville over SSH. <br/>This account is also associated with an authenticator app (such as Google Authenticator).    |
| GlobusID          | globusid.org account that is necessary in order to bind your Baskerville FedID credentials to your Globus ORCID account. <br/>Ideally this account uses your RFI email address. |
| ORCID             | orcid.org account that is your primary account for logging into Globus. <br/>Ideally this account uses your RFI email address.                                                  |

---

In this document we will assume you have been issued an STFC (or RFI) FedID account, and a Baskerville FedID account, and have successfully logged into both accounts previously (such as logging into Guacamole, and SSH'ing into Baskerville). 

We also assume you have created an ORCID account (ideally using your RFI email) and given this ORCID to the RFI AI team to be associated with your STFC FedID.

Then the next steps described in this document are then to:

- [Configure your GlobusID account, which is needed in order for you Baskerville credentials to be used to access the Baskerville Globus endpoint.](#setting-up-globusid)
- [Configure your ORCID Globus account, which is needed in order to access the RFI endpoint.](#setting-up-orcid-globus)
- [Link your GlobusID as a "Linked Identity" of your ORCID Globus account.](#link-globusid-to-orcid-globus-account)
- [Authorize your ORCID Globus account to access the RFI endpoint for the first time.](#authorize-orcid-globus-account-to-access-the-rfi-endpoint)
- [Authorize your ORCID Globus account to access the Baskerville endpoint for the first time.](#authorize-orcid-globus-account-to-access-the-rfi-endpoint)

---

## Setting up GlobusID

### 1. Go to globusid.org and click "Sign Up"

| 1. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173078357-2bc1c1e7-05ec-467b-8978-c67d64244077.png) |

---

### 2. Enter your details. 

- For "username" use your full name without any spaces or special characters.
- Use a strong random password that is unique to this account.
- Use your RFI email address.
- Select "non-profit research or educational purposes"
- Use "Rosalind Franklin Institute" for Organization.

| 2. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173079133-738c3667-4275-4c21-aa57-f40dd98a4d63.png) |

---

### 3. Enter the GlobusID email verification code. 

- Activate your GlobusID account by getting the verification code that was sent to your RFI email address.

| 3. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173080972-0047a422-67cc-42be-a307-5934f30c71cf.png) |

---

### 4. Click "Continue" to activate your GlobusID account.

- Do **not** click "Link to an existing account".

| 4. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173084162-9f82059c-c4ef-4e5c-b981-0315be9b51f1.png) |

---

### 5. Click "Allow" to allow Globus to use your GlobusID account.

| 5. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173084836-36349fd5-5e3d-4a8c-af43-32a45a81f260.png) |

---

### 6. Logout of Globus.

- You are currently logged into Globus using your GlobusID account. 
- Now you need to logout so that we can log back in using your ORCID Globus account.
- Click "Logout" on the left-hand menu.

| 6. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173085702-8dee2222-ee74-4386-8d48-ba3b833cf2fe.png) |

---

### 7. Click "Log Out" to confirm you want to logout of your GlobusID account.

| 7. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173086814-d11d8ecf-fd1b-4dd8-98ea-41f4690fc88e.png) |

---

## Setting up ORCID Globus

### 1. Go to globus.org and click "Sign In with ORCID"

| 1. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173087394-c30825ea-6021-4fac-84da-481e5aa2fa82.png) |

---

### 2. Login to Globus using your ORCID account.

- Use the ORCID account that you have already registered with the RFI AI team.
- Ideally this ORCID account should be associated with your RFI email address.

| 2. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173088031-0deffb2f-b601-4658-8b93-5c3a55ea3365.png) |

---

### 3. Authorize your ORCID account to be used by Globus.

| 3. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173090518-8e108432-32fe-4e95-9acc-92bbf699390e.png) |

---

### 4. Click "Continue" to activate your ORCID Globus account.

- Do **not** click "Link to an existing account".

| 4. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173090789-f4464aaf-3510-4ef7-b12d-14d03c754f00.png) |

---

### 5. Enter your details. 

- Use your RFI email address.
- Use "Rosalind Franklin Institute" for Organization.
- Select "non-profit research or educational purposes"
- Check the box for agreeing to the TOS.
- Do **not** check the box for e-mail marketing from Globus, you will still receive normal Globus notification emails.

| 5. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173091300-b95c3dd9-cb73-4e1a-a98a-d2bbc5bf8f7c.png) |

---

### 6. Click "Allow" to allow Globus to use your ORCID Globus account.

| 6. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173092200-f7d400af-d6ed-4c27-bf26-7bbcd4de8786.png) |

---

### 7. You are now logged into Globus using your ORCID Globus account.

| 7. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173093850-4ddc23ec-fde7-4008-846e-3211d43cc1f5.png) |

---

## Link GlobusID to ORCID Globus account

### 1. Go to "Account" settings in Globus.

- Make sure you are currently signed into Globus using your ORCID Globus account.

| 1. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173093441-6886352f-e79f-4e30-8e6b-25f9239f8d52.png) |

---

### 2. Click "Link Another Identity" to link your ORCID Globus and GlobusID accounts.

| 2. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173095000-516546aa-3175-4df6-be3c-867d5093c427.png) |

---

### 3. Type "Globus ID" into the dropdown selection.

| 3. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173095358-0ea5286e-9d3b-4b83-9baa-40df794ea6b8.png) |

---

### 4. Login to your GlobusID account if prompted.

- It's quite likely that you will be automatically authorized for your GlobusID account from the previous steps, and Globus will return you directly to the Account settings page where you are still logged in as your ORCID Globus account.
- If you are prompted to login to your GlobusID account manually, and asked to authorize the linking of the two accounts, proceed through these steps until you end up back on the Account settings page.

| 4. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173095634-fb99b84b-fa54-4dde-93e5-8aeeeabc13c9.png) |

---

## Authorize ORCID Globus account to access the RFI endpoint

### 1. From the "File Manager" page click on the "Collection" search bar.

- Make sure you are currently signed into Globus using your ORCID Globus account.

| 1. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173097628-aa683b6e-a34b-4070-9b2a-95e76ff97764.png) |

---

### 2. Search for "Rosalind Franklin" to filter for the RFI endpoints.

- Select the "Rosalind Franklin Institute (RFI) CephFS access" enspoint.

| 2. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173098472-153ae955-798a-480e-9f6e-4b0a2e6b0025.png) |

---

### 3. Click "Continue" to authorize your ORCID Globus account to use your STFC FedID credentials to access the endpoint.

| 3. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173100301-9d937cf6-96c8-4a85-9844-6a2cc5c19ec7.png) |

---

### 4. If you see the following error your ORCID and STFC FedID are not associated.

- Contact the RFI AI team with your ORCID and STFC FedID.

| 4. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173100698-8f73b46b-98aa-4340-9012-d84613007fbc.png) |

---

### 5. Click "Allow" to allow your ORCID Globus account to access the RFI Ceph FS endpoint using your STFC FedID credentials.

| 5. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173102381-47e6591c-fbd3-422a-a3e2-2332894de3e3.png) |

---

### 6. Navigate to your "user" Ceph FS directory

- Navigate to the `/users/<stfc-fedid>` directory of the RFI Ceph FS endpoint. Every user has permissions to access their own directory.

| 6. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173104603-b0159109-12f2-4ef3-ab00-70a2bd59d1b5.png) |

---

### 7. Bookmark your "user" Ceph FS directory in Globus for easy future access.

- Navigate to the `/users/<stfc-fedid>` directory of the RFI Ceph FS endpoint.
- Click the bookmark "banner" icon on the right side of the screen. It will turn from white to orange when you click it.
- Name the bookmark something meaningful so you can keep track of it. A good naming convention is simply to append the directory path to the name of the endpoint.  

| 7. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173105644-7930d4ad-3290-4501-b341-4ac49ff8938d.png) |

---

## Authorize ORCID Globus account to access the Baskerville endpoint

### 1. From the "File Manager" page click on the "Collection" search bar.

- Make sure you are currently signed into Globus using your ORCID Globus account.

| 1. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173097628-aa683b6e-a34b-4070-9b2a-95e76ff97764.png) |

---

### 2. Search for "Baskerville" to filter for the endpoint.

- Select the "Baskerville Tier2 System" enspoint.

| 2. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173108610-95a60434-798d-4e56-8d81-5fb438006ca1.png) |

---

### 3. Click "Continue" to authorize your ORCID Globus account to use your Baskerville FedID credentials to access the endpoint.

| 3. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173108709-be5f8b23-12b3-4a3c-9a1d-d791ed85d6ff.png) |

---

### 4. Click the link to add your Baskerville credentials to your ORCID Globus account.

| 4. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173108878-546e38b6-736f-4e0b-9d79-0af1fb6a030e.png) |

---

### 5. Enter your Baskerville credentials.

- You will need to use your authenticator app (such as Google Authenticator) to generate an OTP code.

| 5. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173109143-79bcfb5c-bfad-469d-9095-e03885bf63f2.png) |

---

### 6. Click "Allow" to allow your ORCID Globus account to access the Baskerville endpoint using your credentials.

| 6. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173109401-19a3bb80-e038-4446-82c0-0b54798105f2.png) |

---

### 7. Click "Continue" to access the Baskerville endpoint.

| 7. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173109677-80e3992f-6ec2-46b2-baa5-7cacd1c8c752.png) |

---

### 8. Click the link for your Baskerville credentials to use them to access the Baskerville endpoint.

- If you have multiple credentials listed choose the one that begins with your Baskerville FedID.

| 8. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173110498-beb8eaad-0b37-440d-986e-0d4057cd4145.png) |

---

### 9. Enter your Baskerville credentials again if prompted to.

- You may be asked to enter your Baskerville credentials again to complete this initial connection to the endpoint.
- You will need to use your authenticator app (such as Google Authenticator) to generate an OTP code.

| 9. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173109143-79bcfb5c-bfad-469d-9095-e03885bf63f2.png) |

---

### 10. You should now be connected to your home directory on the Baskerville endpoint.

- The default directory on the Baskerville endpoint is your Baskerville home directory `/bask/homes/<initial>/<baskerville-fedid>`.
- The initial is the first character of your Baskerville FedID.
- Home directories on Baskerville only have a 20GB file limit.
- Only use your home directory for user specific config files and keys.
- For large data storage and storing the code and containers for jobs, use your project storage directories that have larger quotas.

| 10. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173113028-6fe4327a-34d3-4de7-8956-7aad0ee25057.png) |

---

### 11. Navigate to your Baskerville "project" directory

- Navigate to the `/bask/projects/<initial>/<project-name>` directory of the Baskerville endpoint.
- The initial is the first character of the project name.

| 11. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173112008-aff3305b-25c9-44fb-a2e8-0f98e6b52ba3.png) |

---

### 12. Bookmark your Baskerville "project" directory in Globus for easy future access.

- Navigate to the `/bask/projects/<initial>/<project-name>` directory of the Baskerville endpoint.
- The initial is the first character of the project name.
- Click the bookmark "banner" icon on the right side of the screen. It will turn from white to orange when you click it.
- Name the bookmark something meaningful so you can keep track of it. A good naming convention is simply to append the directory path to the name of the endpoint.  

| 12. |
|----------------------------------------------------------------------------------------------------------------|
| ![image](https://user-images.githubusercontent.com/1933494/173112732-cdc065f6-5f96-4500-bcf7-5f30b3c252cf.png) |