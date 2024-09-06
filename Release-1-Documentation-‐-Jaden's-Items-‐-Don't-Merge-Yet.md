## 1. 360 Perspectives of Users/Stakeholders on Wiki
* For Users, this app primarily targets students who routinely shop together for groceries and pay on one card. 
* Every user should have the capability to upload a receipt, add an unlimited number of users to split the receipt items across, and if possible connect their Venmo account to facilitate the process of sending the money that you owe. 
* Every user should have equal rights to select who paid for what or choose if an item is shareable.
* Every user should have the capability to modify the item name or item price in the situation the algorithm incorrectly calculates the price. 
* Stakeholders should be able to see # of receipts processed, total amount of money processed through the API, and current/new users accessing the app. If enough time, potentially a feature where users can report bugs or make suggestions in the app.

## 2. Risk identification and mitigation plans
* In the scenario the API reads in incorrect pricing information, all users should have the rights to manually edit the pricing, and the name of the item.
* If the API fails to read in the receipt data consistently, potentially integrating the confidence interval feature within the API where the algorithm produces a numeric representation of how accurate it believes it was when reading in certain values/text found in the receipt. Taking this idea a bit further, we could potentially incorporate a flag feature where if the API produced a low confidence interval score for a specific price we could flag that item/price to let the user know to double check the receipt since the API could've read it in incorrectly.
* If we were to connect Venmo, we would need some way to guarantee the name and price the app is intending to send during that stage of the app is correct. We might have to add like a Push verification feature where before a request is made saying X user owes Y money the user themselves can agree to it first via the push. 
