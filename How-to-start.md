## Before using the API

1. Install Chrome and [MetaMask](https://dextop.zendesk.com/hc/en-us/articles/360002743493-Installing-Chrome-and-MetaMask)

2. [Register](https://dextop.zendesk.com/hc/en-us/articles/360004221013-How-to-Sign-up-) DEx.top account

3. [Bind](https://dextop.zendesk.com/hc/en-us/articles/360004236833-How-to-Bind-Trading-Address-) trading address

4. [Deposit](https://dextop.zendesk.com/hc/en-us/articles/360004219834-How-to-Make-Deposit-with-MetaMask-) Eth or Token

## Using DEx.top API

1. All POST requests using JSON in the request body
2. Trading and Account API needs `Authorization: Bearer <auth_token>` in the request header. Token needs to be obtained using Login API.
3. The rate limit is 100/s. The maximum number of open orders per trading address is 100.
4. Endpoint: https://dex.top/v1/ Endpoint for testnet: https://testnet271828.dex.top/v1

