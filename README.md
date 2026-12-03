# RabbitMQ Notifications with .NET

هدف این نمونه‌کار ساخت یک سیستم سادهٔ اعلان است:
یک API درخواست ساخت اعلان را به RabbitMQ می‌فرستد.
یک Worker پیام را از صف می‌گیرد و اعلان را در دیتابیس ذخیره می‌کند.

در نسخهٔ اول فقط از دادهٔ آزمایشی استفاده می‌کنیم و پیامک واقعی نمی‌فرستیم.
# RabbitMQ Notifications with .NET

The goal of this project is to build a simple notification system using .NET and RabbitMQ.

An API publishes a request to create a notification. A background worker reads the request from a RabbitMQ queue and saves the notification to a database.

The first version uses only test data and does not send real SMS messages.
