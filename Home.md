# The server Utopia Altai Emergence for Messenger (UAEM)

## Welcome to the Utopia Messenger server wiki!
This is Json code in-between server


Here you will find some basics necessary for the smooth implementation of your Bat ChatScript in Facebook Messenger.


### HyperText Transfer Protocol Secure
Your UAEM server must be hosted and accessible via an HTTPS-compliant address, literally "Secure Hypertext Transfer Protocol".
If you can not get this encryption yourself you can go through a third party free service like CloudFlare.

Install and configure your UAEM server
Accommodation
Fill in the files collecting Facebook ID, Token and Secret.

### Configure the Facebook side
Communicating via Messenger is done from a Facebook page, to a third-party Facebook account.
To do this you will need to be an administrator of a Facebook page as well as a Facebook Developers account.

Here is the link to the Facebook App: [https://developers.facebook.com](https://developers.facebook.com)
Create and configure your Bot as well as the Messenger service.

### Configure the Microsoft side
The link between Messenger and the ChatScript server is via a Microsoft service: Botframework.
Here is the link to the Microsoft Bot App: [https://dev.botframework.com](https://dev.botframework.com)
Fill in the fields giving:
Facebook Page ID
Facebook App ID
Facebook App Secret
Access Token Page


And in the "Settings" tab, place the "Message endpoint" as the service termination on your server:
https://www.mondomaine.fr/monbot/api/messages


That's all. Enjoy !




Do not hesitate to comment, specify and develop this documentation.
Contact: contact at utopia-french.tech