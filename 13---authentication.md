### Basic Authentication (https://en.wikipedia.org/wiki/Basic_access_authentication)
* Basic authentication is a method for an HTTP user agent (e.g. a web browser) to provide a user name and password when making a request.
* Provides no confidentiality protection for the transmitted credentials. 
* Because the BA field has to be sent in the header of each HTTP request, the web browser needs to cache credentials for a reasonable period of time to avoid constantly prompting the user for their username and password.

### JSON Web Token (https://jwt.io/introduction/)
* JWT is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object.
* Information can be verified and trusted because it is digitally signed.
* JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA.



### User Modeling:
* Can be in plain text
* Should be encrypted before being stored
* if app requires to be able to read info about other users, create a second model (profile) to hold that data, and restrict access

### Cryptography:
* Study of methods for encoding messages w a key
* Includes cryptanalysis

### Hash Algortrithms:
* Produce a hash base on given data
* Given the same data, the same hash will be produced.

### Cypher Algorithms:
* Produced encrypted data given data and key
* User tokens 

### Basic Authorization:
* A common method to send username and password in an HTTP request
* NOT a form of encryption
* Code Example:
```
let encoded = window.btoa('slugbyte:secretpassword')
// c2x1Z2J5dGU6c2VjcmV0cGFzc3dvcmQ=

request({
  method: 'GET',
  url: 'https://api.example.com/login',
  headers: {
    Authorization: `Basic ${encoded}`,
  },
})
.then(handleLogin)
.catch(handleLoginError)
```