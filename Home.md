# Welcome to the Simple-Bank-Application wiki!
### A.	Requirement Details:

Design and build a Simple Banking Application using Java Spring Integrated with the Database.
The Application should have the following functionality incorporated.
1.	Allow banker to create savings bank account for customer with a minimum balance of 1000 INR.
2.	Allow banker to view transaction history of a customer for the date range along with the opening and closing.
3.	Allow banker to perform credit & debit transaction on a customer account.
4.	Allow banker to search for customers by multiple optional parameters like Name, Account No, Location and other metrics.
5.	Allow banker to update and delete Customer Details.

### B. ER Diagram
![](https://github.com/I355960/Simple-Bank-Application/blob/84aadb868547f123f0afb7e47918a2480ee5ee0e/Simple_Bank_Application_image.JPG)

### C. DATABASE
**Tables:**
* _BANK [Key: Bank_Code]_
* _BRANCH [Key: Ifsc_Code]_
* _ACCOUNT [Key: Account_Number]_
* _TRANSCATION [Key: Transcation_ID]_

### D. API
**i. To Add Customer:**
 POST: url/bank
```yaml
Example: post:localhost:8080/bank
{
    "bankCode": "SBI",
    "bankName": "State Bank Of India",
    "address": "Mumbai",
    "pinCode": 123,
    "branch": [
        {
            "ifscCode": "SBI01",
            "branchName": "SBI BLR",
            "address": "BLR",
            "pinCode": 1234,
            "account": [
                {
                    "accountType": "SAVING",
                    "customerName": "SKundu",
                    "panCard": "PAN100L",
                    "customerAddress": "BLR",
                    "pinCode": "123",
                    "transcation": [
                        {
                            "creditBalance": 1000.0,
                            "debitBalance": 0.0,
                            "remarks": ""
                        }
                    ]
                }
            ]
        }
    ]
}
```
**ii. To View Customer:**
GET: url/bank
```yml
Example: localhost:8080/bank
[
    {
        "bankCode": "SBI",
        "bankName": "State Bank Of India",
        "address": "Mumbai",
        "pinCode": 123,
        "branch": [
            {
                "ifscCode": "SBI01",
                "branchName": "SBI BLR",
                "address": "BLR",
                "pinCode": 1234,
                "account": [
                    {
                        "accountNo": "1A757465-380A-43B4-BF8A-DCF897F06E96",
                        "date": "2021-07-12",
                        "accountType": "SAVING",
                        "customerName": "SKundu",
                        "panCard": "PAN100L",
                        "customerAddress": "BLR",
                        "pinCode": "123",
                        "contactNumber": null,
                        "balance": 1000.0,
                        "transcation": [
                            {
                                "transId": "165504ba-e39b-4ded-afd6-d0c6f7a4948d",
                                "transDate": "2021-07-12",
                                "transTime": "11:20:55",
                                "creditBalance": 1000.0,
                                "debitBalance": 0.0,
                                "remarks": ""
                            }
                        ]
                    }
                ]
            }
        ]
    }
]

```
**iii. To Update Customer:**
PATCH: url/update/{accountNumber}

```yml
Example:localhost:8080/update/1A757465-380A-43B4-BF8A-DCF897F06E96
{
    "customerName": "SK",
    "panCard": "PAN123L",
    "customerAddress": "Kolkata",
    "pinCode": "123"
}

```

**iv. To Delete Customer:**
PATCH: url/del/{accountNumber}
```yml
Example: localhost:8080/del/1A757465-380A-43B4-BF8A-DCF897F06E96
```

**v. Search Customer:**
* GET: url/search/{accountnumber} [Search customer By Account Number]
* GET: url/name/{name} [Search customer by Name]
* GET: url/pincode/{pincode} [Search customer by Area]
* GET: url/id/{id}/{startDate}/{endDate} [Transaction history of a customer in a given date]
_Example: localhost:8080/id/36C697A7-722E-45F7-B408-0CDE35CD3456/2021-07-11/2021-07-13_

**vi. Debit amount from customer account:**
POST:url/debit/{accountnumber}
```yml
Example: url:localhost:8080/debit/36C697A7-722E-45F7-B408-0CDE35CD3456
{
    "creditBalance": 0.0,
    "debitBalance": 5000.0,
    "remarks": "debitBalance"
}
```
**vii. Credit amount in customer account:**
POST:url/credit/{accountnumber}
```yml
Example: url:localhost:8080/credit/36C697A7-722E-45F7-B408-0CDE35CD3456
{
    "creditBalance": 5000,
    "debitBalance": 0.0,
    "remarks": "creditBalance"
}
```
**viii. Fund transfer from one customer account to another customer account:**
POST:url/transfer
```yml
Example: url:localhost:8080/transfer
{
    {
    "senderBankID": "SBI",
    "senderBankIfsc": "SBI01",
    "senderAccountId": "36C697A7-722E-45F7-B408-0CDE35CD3456",
    "receiverBankID": "SBI",
    "receiverBankIfsc": "SBI01",
    "receiverAccountId": "22A1F4A2-12AB-4A1F-80FF-82FCB50007142",
    "amount": 1000,
    "remarks": "NEFT "
}
}
```