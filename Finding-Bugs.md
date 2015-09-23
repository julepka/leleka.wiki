### <a name="paypaltransactionsformatandapi"></a>PayPal Transactions Format and API

The main problem of filtering is that it relies on text format of incoming transactions. Of course, PayPal can change the format and some functions will need to be rewritten. This problem may occur in the following functions:
- clean (transaction, currency) in main.js
- all functions in rules.js

The other problem is that application uses PayPal Classic API that has well-done functionality, while recently PayPal introduced REST API that doesn't have functionality needed for this application at this time.

### <a name="flaginoutputfile"></a>"flag" in Output File

This situation may occur when application tries to filter list of transaction where at least one currency conversion transaction has less that 2 conversion transactions that are connected to it. So changing time interval a little bit will solve this problem. This  situation is extremely rare if your account has automated currency conversion because automated conversion takes less than a millisecond.

[< Go Back](https://github.com/julepka/leleka/wiki)