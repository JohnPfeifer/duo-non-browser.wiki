_Keith Wessel notes:_

If you're using a proxy in front of your Java application server (such as Apache mod_jk or mod_proxy) and you have a timeout on the proxy, you should increase the timeout for the ECP endpoint. The MFA response, especially if it's with a Duo push, could take longer than your default timeout. For Apache mod_proxy, your configuration might look like the following. This sets a 15-second timeout for all IdP interactions but increases it to 2 minutes for the ECP endpoint:

    ProxyPass /idp/profile/SAML2/SOAP/ECP http://localhost:8080/idp/profile/SAML2/SOAP/ECP connectiontimeout=5 timeout=120  
    ProxyPass /idp http://localhost:8080/idp connectiontimeout=5 timeout=15
