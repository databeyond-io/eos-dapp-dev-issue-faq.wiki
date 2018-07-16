# Development environment

### Cannot create an EOS wallet since the version 1.09.
For the version of 1.0.9 and later, add http-validate-host = false to the config.ini and then restart keosd. 
[Link](https://github.com/EOSIO/eos/issues/4594#issuecomment-404371884)