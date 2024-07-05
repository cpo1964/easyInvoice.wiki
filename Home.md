Start EasyInvoice and change settings at start mask as demanded:

**adapt taxes, billing year & language**

![image](https://github.com/cpo1964/easyInvoice/assets/12582955/f700a6bc-b7b1-42a4-bd03-90415fa61fda)

**Select tab Customers and create your first customer**

activate the checkbox "Sender" for Customers who are the sender of an invoice
fill field "Name" with "Joe"
fill field "Last Name" with "Sender"
fill field "UID" with "AT123321"
press button "Add"
-> a new customer was created (and saved to database) and is now visible in the list of available customers

![image](https://github.com/cpo1964/easyInvoice/assets/12582955/ec658756-60c0-457a-90a5-b55772ed87a7)


**Now it's time to update the new customer with new adress, telephone and bank**

select the new customer from the list of available customers
right of the field "Adress" press the button "Modify" (the button is active if the customer is selected)
fill adress fields with data of your customer's adress
press button "Add"
-> a new adress was created (and saved to database) and is now visible in the list of available adresses
-> this list of adresses is ONLY available for the selected customer (each customer can have a unique list of adresses)

![image](https://github.com/cpo1964/easyInvoice/assets/12582955/77d65eb3-0d84-486d-8f93-21868e3269e6)

After pressing the button "Assign" the new created adress (or a selected one) will be the adress visible at the invoice.

The same procedure should be done for the Telephone and the Bank.

**Select tab Articles and create your first article**

fill field "Unit" with "hours"
fill field "Description" with "my great service #1"
fill field "Price" with "99"
fill field "Tax" with "20"
press button "Add"
-> a new article was created (and saved to database) and is now visible in the list of available articles

![image](https://github.com/cpo1964/easyInvoice/assets/12582955/5f938b72-9eca-4423-9970-e70aef2bc213)

**Select tab Invoices and create your first invoice**

After preparing customers and their adresses, banks and telephones it's really time to create the first invoice!

fill the field "Invoice-Nr." with a valid pattern eg B16.001
-> a capital letter followed by 2 digits followed by a dot followed by 3 digits (last digit not 0)
fill the fields "Date" and "Pay Until" with valid dates
select a customer from the combo box "Sender"
select a customer from the combo box "Receiver"
press the button "Add"
-> a new invoice was created (and saved to database) and is now visible in the list of available invoices

![image](https://github.com/cpo1964/easyInvoice/assets/12582955/5e0dbd00-7a2a-4ced-9b6b-10233d91d093)

For adding invoice positions to the selected new invoice press the button "Add" at the area "Invoice Positions".

**The tab Invoice-Position is selected and now create your first invoice position**

select an article from the combo box "Article"
fill the field "Quantity" with the value "160"
press the key "Tab" at your keyboard
-> the field "Amount" is now filled with a calculated value
Price of article x Quantity

![image](https://github.com/cpo1964/easyInvoice/assets/12582955/39b09ad3-9f66-4a22-b29e-9101a104caa4)

press button "Save"

![image](https://github.com/cpo1964/easyInvoice/assets/12582955/15cec8d1-6098-40bb-9d53-8e2564493c2c)

For adding text blocks to the selected new invoice press the button "Add" at the area "Textblocks".

**The tab Textblocks is selected and now create your first text block**

fill the field "Description" with the value "time range"
fill the field "Quantity" with the value "time range: 2016-09-01 to 2016-09-30"

![image](https://github.com/cpo1964/easyInvoice/assets/12582955/2d01a67e-4955-4b13-a86f-a88b289aaaa1)

press button "Save"

![image](https://github.com/cpo1964/easyInvoice/assets/12582955/3a0b3d5b-9adc-44cf-8eda-e4c4f4da7192)

Last but not least we can print or save the final invoice:

press button "Print"

![image](https://github.com/cpo1964/easyInvoice/assets/12582955/80e20c49-fcc6-4408-b6d7-cb4bc7f4350c)

