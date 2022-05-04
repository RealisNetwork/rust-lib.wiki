[Vault](https://learn.hashicorp.com/tutorials/vault/getting-started-intro?in=vault/getting-started) secures access to tokens, passwords and other secrets. 
***

We use [role_id and secret_id](https://learn.hashicorp.com/tutorials/cloud/vault-auth-method) to pass authentication, kind of login & password authentication. You probably can find it in `.env`.
***

To get an Encrypted Key, use key from dot env `realis/encryptKey`. Response will be in json format 
`{"encryptKey": "..."}`.

***
To get an IV, use key from dot env `realis/iv`. Response will be in json format `{"iv": "..."}`.