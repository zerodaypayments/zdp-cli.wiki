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
    "date": 1519649749944,
    "fee": "0.001"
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
    "time": 1519650041693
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
    "language": "ENGLISH",
    "mnemonics": [
        "globe",
        "card",
        "bleak",
        "prosper",
        "bread",
        "dice",
        "river",
        "express",
        "shop",
        "million",
        "network",
        "parent",
        "tornado",
        "label",
        "plunge",
        "stamp",
        "scrub",
        "trap",
        "cluster",
        "actor",
        "reunion",
        "abandon",
        "quality",
        "cricket"
    ],
    "secretKey": "6344505e5641b67aeeb286c6b19653501e56f869bea3c1dce8b1815b84002bc9"
}
```

You can specify the language of your choice to get a list of mnemonics (CHINESE_SIMPLIFIED, CHINESE_TRADITIONAL, ENGLISH, FRENCH, ITALIAN, JAPANESE, KOREAN, SPANISH)

```bash
zdp.exe newaccount --lang=italian
```

Output:

```json
{
    "language": "ITALIAN",
    "mnemonics": [
        "cloro",
        "padrone",
        "pupilla",
        "gatto",
        "elmo",
        "tromba",
        "urlo",
        "sinistro",
        "esultare",
        "aggancio",
        "gracile",
        "cane",
        "figurato",
        "africano",
        "faticare",
        "stima",
        "romantico",
        "ginepro",
        "narciso",
        "vapore",
        "camicia",
        "egli",
        "alunno",
        "zolla"
    ],
    "secretKey": "2db2eeb0ade449da3c86854b80958312851c0853c6e5bc0bc61c7aa24486423f"
}
```

***

### Generate public and private key pair for a secret key

```bash
zdp-cli.exe keys --key=6344505e5641b67aeeb286c6b19653501e56f869bea3c1dce8b1815b84002bc9
```

Output:

```json
{
    "privateKey": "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",
    "publicKey": "MIICIjANBgkqhkiG9w0BAQEFAAOCAg8AMIICCgKCAgEAorZ032/NJfMWeZfI7/idcQvQ8bYjh+E1hScg5GIOPY8CslyLutZfHqT49OU9Pf+Ie59uUx5ePuxpBkYjK9OZjstVIwFmm2cE5H2iS13wi5iVtPO5A5RZ/aEIVo108tCFGQ26dVhrwk8arIpQrtuJETqnKjAAmjg4cjW9kOhVM2aAuIISfOMer8bMVd/wBQ2c7S7L8Vokmn/OqOSAlF6FXHQ6ngTILFoJqphHcuXPLfCGmkdbZ0j8RQWMDXabLYNDa8lAiA4nzkSZ8oyh1Dd9a/r8c9N+QAyvbK9D4nVUoXnXPl5ZJpw21sUDdetRPfjEqqHp7m0suQsdS2D3e+2Xjjd2ehYYNqd0Ty6aWhccIGcrrLzvduH74pkHPozz/228BDaITA4w0vJujPqaoETVLo7CM2jsSkWrCw1w9nDVWcTbV66WurSXQJvukWw6JqoTQvBmrHtdByGoPWDKZ/U3hun84V8260INYW7JTKw62sQdgl9Xn9MSE15aEsuEBhe7YGwjOU5cbCDacic877mWMYzsWVZ9klrkHYTfRygc6+CgD2P/A0+SrqiRf3ijDNwoc8DAJVoNP5Ash7FxeXPMioJLRwcwc0vlhjd+dQAq346zpRyk229Z/ZZ3c0JYWz5jdsijmkD9UMNAfBaLki3k8giikjlK3XvU/46H7h/mhDMCAwEAAQ=="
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

