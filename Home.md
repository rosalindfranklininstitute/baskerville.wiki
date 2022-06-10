# Globus Access

This wiki contains instructions for setting up Globus access to RFI and Baskerville endpoints. 

In order to access the RFI endpoints you must have a valid ORCID account, an ORCID Globus account, and your ORCID must registered with RFI AI team so it can be mapped to your STFC FedID behind the scenes.

To access the Baskerville endpoints you must have a valid ORCID account, an ORCID Globus account, a GlobusID account linked to your ORCID Globus account, and you need to have your Baskerville FedID credentials and access to an authenticator app (such as Google Authenticator).

In general there are at least 5 accounts involved in setting up Globus connectivity between RFI and Baskerville:

| Account           | Description                                                                                                                                                                 |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ORCID             | orcid.org account that is your primary identity for logging into Globus. <br/>Ideally this account uses your RFI email address.                                                  |
| STFC FedID        | STFC FedID and password that you use to log into Guacamole or your DI administrated laptop. <br/>This account can also be an RFI issued FedID if you don't have an STFC FedID. |
| Baskerville FedID | Baskerville FedID and password that you use to log into Baskerville over SSH. <br/>This account is also associated with an authenticator app (such as Google Authenticator).    |
| GlobusID          | globusid.org account that is necessary in order to bind your Baskerville FedID credentials to your ORCID Globus account. <br/>Ideally this account uses your RFI email address. |
| ORCID Globus | globus.org account that uses your ORCID account to sign in. This is your primary account for logging into Globus. |

---

In this wiki we will assume you have been issued an STFC (or RFI) FedID account, have a Baskerville FedID account, and have successfully logged into both accounts previously (such as logging into Guacamole, and SSH'ing into Baskerville). 

We also assume you have created an ORCID account (ideally using your RFI email) and given this ORCID to the RFI AI team to be associated with your STFC FedID.

Then the next steps described in this document are then to:

1. [Configure your GlobusID account, which is needed in order for you Baskerville credentials to be used to access the Baskerville Globus endpoint.](https://github.com/rosalindfranklininstitute/baskerville/wiki/1.-Setting-up-GlobusID-account)
2. [Configure your ORCID Globus account, which is needed in order to access the RFI endpoint.](https://github.com/rosalindfranklininstitute/baskerville/wiki/2.-Setting-up-ORCID-Globus-account)
3. [Link your GlobusID as a "Linked Identity" of your ORCID Globus account.](https://github.com/rosalindfranklininstitute/baskerville/wiki/3.-Link-GlobusID-to-ORCID-Globus-account)
4. [Authorize your ORCID Globus account to access the RFI endpoint for the first time.](https://github.com/rosalindfranklininstitute/baskerville/wiki/4.-Authorize-ORCID-Globus-account-to-access-the-RFI-endpoint)
5. [Authorize your ORCID Globus account to access the Baskerville endpoint for the first time.](https://github.com/rosalindfranklininstitute/baskerville/wiki/5.-Authorize-ORCID-Globus-account-to-access-the-Baskerville-endpoint)