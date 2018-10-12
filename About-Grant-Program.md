# Overview

Applications will be received via CiviGrants functionality. Administrators will have to set an assessment score which will decide the amount to be granted for each grant submitted by the applicant. Amount to be granted will be decided based on the remainder amount present in each grant program for that year and by an algorithm that does a trial, and ultimately do a final allocation. Grants which have been allocated and approved for payment can be selected and paid. Checks will be printed for paid grants and PDF/CSV reports will be generated for the same.

# WorkFlow

Here's how this extension offers the ability to allocate and approve grants based on remainder amount present in each grant program and by an algorithm which decide how the grant applications will be chosen for approval. Later such approved grants can be selected and paid. You can also print checks for paid grants PDF/CSV format. Let me cite an example of how this can be done via UI.

## Create a grant program
![](https://user-images.githubusercontent.com/3735621/46631204-6535e880-cb64-11e8-8fd4-695f88455f8c.png)
A grant program is created, with allocation amount $500 and 'Best To Worst, Fully Funded' algorithm is chosen. 

## Submit Grant Applications
You can submit GA (Grant Applications) via front end (see [Grant Application Extension](https://github.com/JMAConsulting/biz.jmaconsulting.grantapplications)) using Grant Application page or backend via 'New Grant' form. 

## Grant Allocation
In this example we considered 4 grant applications which will be allocated as per the grant program's allocation algorithm created in above step. Here each of the four 'Eligible' applications has $250, $200, $100 and $50 requested amount respectively. Screencast below will show how only three GA (with respective amount $250, $200 and $50) were chosen for allocation as per 'Best To Worst, Fully Funded' algorithm.
![screencast-after](https://user-images.githubusercontent.com/3735621/46653689-5da62c00-cbc4-11e8-84e8-4b2621fde584.gif)


## Grant payment
1. Go to ```Find Grants```.
2. Select those three approved Grants from search result.
3. Choose task 'Pay Grants'
4. Fill the payment details and submit.
5. Upon submission, user is redirected to 'Grant Payment' activity page where a zip file is attached, which contain printed CSV and PDF payment receipt. Here's the [zip](https://github.com/JMAConsulting/biz.jmaconsulting.grantprograms/files/2459530/GrantPayment_20181009042046.zip) file created in this case.

Check the screencast below for demo:
![screencast-after](https://user-images.githubusercontent.com/3735621/46656630-20459c80-cbcc-11e8-9c8d-875b6ee7e524.gif)

## Reprint Grant payments
Suppose the printed grants payments is not valid or got incorrect details. In this scenario if the staff decide to update the payment details and wants to print check receipts again then this can be achieved as follows:
![screencast-reprint](https://user-images.githubusercontent.com/3735621/46876036-e5a56380-ce5a-11e8-8ce3-a0c44d5a701c.gif)
Here's the [zip](https://github.com/JMAConsulting/biz.jmaconsulting.grantprograms/files/2473513/GrantPayment_20181012103853.zip) that contain the reprinted checks.

## Cancel Grant payments
A staff can cancel grant payment(s) from 'Find Grant Payments' search form using task action 'Cancel Payments'.

 
 


  