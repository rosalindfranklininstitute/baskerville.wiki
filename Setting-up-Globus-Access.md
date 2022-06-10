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