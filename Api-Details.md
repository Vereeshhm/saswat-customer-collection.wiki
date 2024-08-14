Welcome to the saswat-customer-collection wiki!


Repository: https://github.com/Vereeshhm/saswat-customer-collection.git


Below are the REST API end point

1.
End Point URL : http://localhost:8081/collect/v1/payment/initiate
Request Type: POST

Request Body:
amount:1.0
productinfo:test
firstname:vereeesh
phone:9880418761
email:hm@gmail.com
city:JP nagar
state:Karnataka
country:India
zipcode:583273
show_payment_mode:NB,DC,CC,MW,UPI,OM,EMI,CBT,BT
split_payments:{ "Easebuzztest 1": 11.0, "Easebuzztest 2": 1.0 }
sub_merchant_id:78737ab
payment_category:true
account_no:0389738742
ifsc:SBI123

Response Body:

{
    "status": 1,
    "data": "114e574f3d63ca3a88f5f2c470869f926b147faa8a41c63f6381254ab28d26a9"
}


2.
End Point URL : http://localhost:8081/collect/v1/payment/transaction/retrieve
Request Type: POST
Request Body:

txnid:yox29q09

Response Body:

{
    "status": true,
    "msg": [
        {
            "txnid": "2024071110",
            "firstname": "John",
            "email": "john@gmail.in",
            "phone": "5241526393",
            "key": "ZXXXXXXXXL",
            "mode": "UPI",
            "unmappedstatus": "NA",
            "cardCategory": "NA",
            "addedon": "2024-07-11 11:33:53",
            "payment_source": "Easebuzz",
            "PG_TYPE": "NA",
            "bank_ref_num": "4193707629052",
            "bankcode": "NA",
            "error": "APPROVED OR COMPLETED SUCCESSFULLY",
            "error_Message": "APPROVED OR COMPLETED SUCCESSFULLY",
            "name_on_card": "NA",
            "upi_va": "8745210904-2@ybl",
            "cardnum": "NA",
            "issuing_bank": "NA",
            "easepayid": "E240711WVE30I8",
            "amount": "2.0",
            "net_amount_debit": "2.0",
            "cash_back_percentage": "50.0",
            "deduction_percentage": "0.0",
            "merchant_logo": "NA",
            "surl": "http://localhost/php-kit-update/response.php",
            "furl": "http://localhost/php-kit-update/response.php",
            "productinfo": "Fees collection",
            "udf10": "",
            "udf9": "",
            "udf8": "",
            "udf7": "",
            "udf6": "",
            "udf5": "",
            "udf4": "",
            "udf3": "",
            "udf2": "",
            "udf1": "",
            "card_type": "UPI",
            "hash": "f5bb6091b87350a4b23c0f0e7f26da0dda5958426a942f123b53a1ba83e68d1439c0192110b00bd53c93764a7bca55d9a77f871ab20915fc71b28de47fda6e3e",
            "status": "success",
            "bank_name": "NA",
            "auth_code": "",
            "response_code": "00",
            "error_code": "NA"
        }
    ]
}


3.
End Point URL : http://localhost:8081/collect/v1/payment/refund
Request Type: POST
Request Body:

{
    
    "refund_amount": 1,
    "phone": "9880418761",
    "email": "hm@gmail.com",
    "amount": 2.5
}


Response Body:


{
    "status": true,
    "refund_amount": 1,
    "reason": "Refund initiated, Your Request Id:RU0EBGAKA9",
    "easebuzz_id": "T3W4E9GPRZ",
    "refund_id": "RU0EBGAKA9"
}



4.

End Point URL :http://localhost:8081/collect/v1/payment/refund/status
Request Type: POST
Request Body:

{
    "easebuzz_id": "E22092XXXX"
}

Response Body:

{
    "status": true,
    "easebuzz_id": "T3W4E9GPRZ",
    "amount": "5.0",
    "txnid": "10003",
    "net_amount_debit": "5.0",
    "refunds": [
        {
            "refund_status": "refunded",
            "merchant_refund_date": "2020-01-18",
            "refund_settled_date": "2020-01-19",
            "auto_refund": "NO",
            "refund_amount": "2.0",
            "arn_number": "12345678",
            "refund_id": "RU0ASGKAA2",
            "udf1": null,
            "udf2": null,
            "udf3": null,
            "udf4": null,
            "udf5": null,
            "udf6": null,
            "udf7": null,
            "chargeback_description": null
        }
    ]
}
