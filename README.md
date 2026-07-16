# Out of Office Prettifier

A simple webpage to link from your Teams/Slack profile, to provide information about your out-of-office status during office closures. 

Page is responsive for mobile too, so it'll switch to text-only when it reaches a mobile breakpoint.

Content can be controlled via the following URL parameters:

| Parameter  | Second Header | Description |
| ------------- | ------------- | ----------- |
| `yourName`  | `y`  | the name to sign-off with at the bottom |
| `contact`  | `c`  | the person to contact in your absence |
| `safe` | `s` | do you want to display the safeguarding paragraph (Y/N) |
| `myReturnDate` | `r` | if you're off for longer than just the summer break, you can specify the date you're actually coming back and it will append that |

### Sample URL

https://neilstudd.github.io/ooo/?yourName=Neil&contact=Makers%20Makerson&myReturnDate=Monday%203rd%20August

### To consider for future

* Parameterise the break type, so it works for winter break and other closures too
