## 1. "Me siento con suerte" - Mostrar un código aleatorio

view: [details in code](https://github.com/Cardealerz/blitzcard/blob/master/resources/views/code/details.blade.php)
controller: [CodeTemplateController (line 131)](https://github.com/Cardealerz/blitzcard/blob/master/app/Http/Controllers/CodeTemplateController.php)

## 2. Barra de búsqueda - encontrar códigos por plataforma y tipo

view: [list in code](https://github.com/Cardealerz/blitzcard/blob/master/resources/views/code/list.blade.php), [search bar in layouts/app.blade.php](https://github.com/Cardealerz/blitzcard/blob/master/resources/views/layouts/app.blade.php)
controller: [CodeTemplateController - function search (line 13)](https://github.com/Cardealerz/blitzcard/blob/master/app/Http/Controllers/CodeTemplateController.php)

## 3. Emails - Enviar notificaciones por Email al ejecutar transacciones

View: [payment_review](https://github.com/Cardealerz/blitzcard/blob/master/resources/views/mails/payment_review.blade.php)
Model: [PaymentMail in Mail](https://github.com/Cardealerz/blitzcard/blob/master/app/Mail/PaymentMail.php)
Controller: [ShoppingController - function buy (line 163 and 167)](https://github.com/Cardealerz/blitzcard/blob/master/app/Http/Controllers/ShoppingController.php)

## 4. PDF - Generar un PDF de un pago

View: [pdfview in payHistory](https://github.com/Cardealerz/blitzcard/blob/master/resources/views/payHistory/pdfview.blade.php)
Controller: [PayHistoryController - function createPDF (line 160)](https://github.com/Cardealerz/blitzcard/blob/master/app/Http/Controllers/PayHistoryController.php)