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

## Setting up ORCID Globus

---

## Link GlobusID to ORCID Globus account

---

## Authorize ORCID Globus account to access the RFI endpoint

---

## Authorize ORCID Globus account to access the Baskerville endpoint