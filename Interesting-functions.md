## 1. "I'm feeling lucky" - Display one random item from shop

view: [details in code](https://github.com/Cardealerz/blitzcard/blob/master/resources/views/code/details.blade.php)
controller: [CodeTemplateController (line 131)](https://github.com/Cardealerz/blitzcard/blob/master/app/Http/Controllers/CodeTemplateController.php)

## 2. Search bar - find codes by searching through platforms and types

view: [list in code](https://github.com/Cardealerz/blitzcard/blob/master/resources/views/code/list.blade.php), [search bar in layouts/app.blade.php](https://github.com/Cardealerz/blitzcard/blob/master/resources/views/layouts/app.blade.php)
controller: [CodeTemplateController - function search (line 13)](https://github.com/Cardealerz/blitzcard/blob/master/app/Http/Controllers/CodeTemplateController.php)

## 3. Emails - Send purchase notification emails when a transaction is made

View: [payment_review](https://github.com/Cardealerz/blitzcard/blob/master/resources/views/mails/payment_review.blade.php)
Model: [PaymentMail in Mail](https://github.com/Cardealerz/blitzcard/blob/master/app/Mail/PaymentMail.php)
Controller: [ShoppingController - function buy (line 163 and 167)](https://github.com/Cardealerz/blitzcard/blob/master/app/Http/Controllers/ShoppingController.php)

## 4. PDF - Generate a payment invoice PDF

View: [pdfview in payHistory](https://github.com/Cardealerz/blitzcard/blob/master/resources/views/payHistory/pdfview.blade.php)
Controller: [PayHistoryController - function createPDF (line 160)](https://github.com/Cardealerz/blitzcard/blob/master/app/Http/Controllers/PayHistoryController.php)