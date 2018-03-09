## Welcome to the ZDP Command Line Interface (zdp-cli) wiki!

This is a set of commands available to the user to work with ZDP network using a native client (C++). We provide the binaries for Windows/Linux/MacOS. If you would like to compile it yourself or integrate the code to your application, please go to this GitHub repository: https://github.com/zerodaypayments/zdp-cl



***

### Get current network fee
```bash
zdp-cli.exe fee
```
Output:

```json
{
    "fee": "0.001",
    "metadata": {
        "iso-date": "2018-03-09T03:39:31.087Z",
        "node": "741782753428B766C2179AE54A4D084AB5FB9A54",
        "time": 1520566771087,
        "uuid": "83B3E7A44DF18132D8C96B4293713929"
    },
    "response-type": "get-fee"
}
```


***

### Ping network
```bash
zdp-cli.exe ping
```
Output:

```json
{
    "metadata": {
        "iso-date": "2018-03-09T03:39:50.198Z",
        "node": "741782753428B766C2179AE54A4D084AB5FB9A54",
        "time": 1520566790198,
        "uuid": "62B6A4F27CA32FE3C6E5535BE57044FC"
    },
    "response-type": "ping"
}
```

***

### Create new account 
```bash
zdp-cli.exe newaccount
```
Output:

```json
{
    "metadata": {
        "iso-date": "2018-03-09T07:36:52.255Z",
        "node": "5F5DA2247BE6C2F396553C706EFF77D2BC2903F1",
        "time": 1520581012255,
        "uuid": "182EEEB411647011E3DB47E6922039E3"
    },
    "private-key": "2CRcRGmojGivFTXy6GsNdRv56gNJN4dEBeRSLGHTbEoq",
    "public-key": "265GZzNCURLoCV5kSMMEPkx398vq2BynNtz8DgAa86x98",
    "response-type": "new-account"
}
```

***

### Generate public key

```bash
zdp-cli.exe publickey --key=E959B2F602AF1DFAC10B095F379C0512695F01074532EADD757E6822D46B66A6
```

Output:

```json
{
    "privateKey": "E959B2F602AF1DFAC10B095F379C0512695F01074532EADD757E6822D46B66A6",
    "publicKey": "02D9B28DBA676C81C67B5A66F6E89956AD63CCE6598AD28424BD91BECC371D3E87"
}
```

***

### Get account's balance by a secret key

```bash
zdp.exe balance --key=6344505e5641b67aeeb286c6b19653501e56f869bea3c1dce8b1815b84002bc9
```

Output:

```json
{
    "balance": "100.00000000",
    "date": 1519698141619
}
```

***

### Generate a unique address for an existing account

```bash
zdp.exe newaddress --key=6344505e5641b67aeeb286c6b19653501e56f869bea3c1dce8b1815b84002bc9
```

Output:

```json
{
    "address": "zdp0rFwbyAqDdSpqmNQdFZtdo1ZDSnNF8oPC7GenuZLeS9YVBSwrnyuhLyQj8kM8HwZbPHoP9vgMGuYxA8jvDTcbzFn4aBRhayhe2PoA4H3bsC5uuq7ft4bYDtuQiTTmC9cpNa7MMw4msvfRVzRkjB6fHwLW23rnHdsVJkgjH3weTTAWixnp3UzGE6wtYQMA2o6mVizP4MwW7GPddAcjh5SZBqH6Wbp6zLr7usfgMCiv1xSwSgJMW471a5HZ38Xb4Jo3kpQSewsemYyq4HWxRUpN6Ufxnw2Sd8MAnY6WNz65mWkKT1qoTTNF2kBGooeA25zoUm6zcbA9Y7ssZNs3yUNJRCs36BNDU6Di4ZKijgKBKy2EgJ1bpvdNdLbrS97fnSCU2ph3SmnzLbh9SRAJUtEEziLT9pL27kDWxwcgu3CcZrsEcoVupcM9BWo1CNqGMCK3oivT7FPrLLMjZJ5sPMMCWnwGGDCvpo2kiBUANg9J9Zs3Lkz2shTG6LoxjFZ4z89yoLYQJVYH3HhVqsST5aaWeSfnP8D7pqrdJFjVEu2uu5wPzuwAyX2ixgrYJy76vuDxjtLTCxG2JXsdHRrejS7tUmDZzDTYMcXkr4RMn55YHcHasSoZD9hPo5YsBb4qVUv9nJjxDhgWyTfZQ8Qu9RepUNCfHcjQx1wib7cbY9jUM84z49D5KgntLTZYQU8"
}
```

Each request generates a new unique address. You can generate any number of unique addresses for a given account and use them in your transactions. While you can re-use the same address in  your transactions it is advisable to generate a new address for each transaction to guarantee untraceability of your transfers. Each address starts with "zdp" and its format follows Base58 notation.

