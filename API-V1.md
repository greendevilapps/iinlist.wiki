This is a simple api service and only works with one right currently.

__Note__: This is just a hobby of mine so the server does go into sleep mode as I don't have the funds to keep the server up and running 24 hours a day. If you experience slow response times, this may be the cause.


## Request info about an IIN/BIN number

Send an ajax request to: `iinlist.greendevilapps.com/api/v1/{bin}` (where `{bin}` is the IIN/BIN you are looking up)

For example:

Ajax: `http://iinlist.greendevilapps.com/api/v1/431940`

You will receive a response with the following params:

```json
{
  "success": true,
  "query": "431940",
  "scheme": "VISA",
  "number": {
    "length": "",
    "prefix": "431940"
  },
  "type": "DEBIT",
  "brand": "",
  "prepaid": false,
  "bank": {
    "name": "BANK OF IRELAND",
    "logo": "",
    "url": "www.bankofireland.com",
    "city": "Dublin",
    "phone": "www.bankofireland.com"
  },
  "country": {
    "alpha2": "IE",
    "name": "Ireland",
    "numeric": "372",
    "latitude": "53",
    "longitude": "-8"
  }
}
```