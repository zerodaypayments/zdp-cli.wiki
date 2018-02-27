## Welcome to the ZDP Command Line Interface (zdp-cli) wiki!

This is a set of commands available to the user to work with ZDP network using a native client (C++). We provide the binaries for Windows/Linux/MacOS. If you would like to compile it yourself or integrate the code to your application, please go to this GitHub repository: https://github.com/zerodaypayments/zdp-cl



***

### Get current network fee
```bash
zdp.exe fee
```
Response:

```json
{
    "date": 1519649749944,
    "fee": "0.001"
}
```


***

### Ping network
```bash
zdp.exe ping
```
Response:

```json
{
    "time": 1519650041693
}
```

***

### Create new account 
```bash
zdp.exe newaccount
```
Response:

```json
{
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