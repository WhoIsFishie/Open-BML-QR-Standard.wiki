**Requirements for designs is listed below in the order of most important to least important**

# Readable
data must be readable to anyone using any QR code scanner. this is to make sure users who are using a QR scanner that has not adopted OBMLQRS is not alienated and can still read the contents of the QR Code

this means
* any form of encoding to compress the data is not allowed (_eg: base64 or gzip text compression_)
* syntax heavy languages such as HTML (_reason: would seem too foreign to not tech people_)

# Size Guidelines
[Read First](https://en.wikipedia.org/wiki/QR_code#Storage)

the goal is to keep the QR code under Version 10 so that the QR code is not too complex that it cant be printed in a reasonable size.

**_the QR must not be higher then version 10 with 2 bml account numbers_**


# Offline
the data must be readable offline. this is to prevent people from submitting designs which is just linkes that point to a json file. QR must be handled offline on the users device and the QR itself must hold all the data needed to make a payment.

