Protocols Microservice might speak in:

* HTTP(REST, SOAP)

* AMQP(Messaging)

* Apache Thrift(Remote Procedure Call Framework)

* gRPC

* custom TCP

Every request to micro service must include a security token that the micro service can easily authenticate and use for making authorization decisions.

Security Tokens

* Kerberose  -> need Kerboros server

* SAML Token  -> SAML server

* JWT Token  -> easily available


JWA (JSON Web Algorithms)  -> Registry to specify the algorithm needed.

JWS Format  -> Header , Payload, Signature

JWS Compact Serialization  BASE64URL(header). BASE64URL(Payload). Signature  -> single string -> depende on payload size as well


JWE -> JSON WEB Encryption 

JWT  -> Either signed or Encrypted -> JWT.io 


JWT vs OAuth 2.0


OpenID

