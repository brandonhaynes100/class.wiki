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