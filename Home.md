### 1-bob  
## __Loyihani sozlash va shablonlar__
***

## __1-qism__-Ilovani sozlash
Umumiy koʻrinish:

Ushbu bo'limda biz loyihamizni sozlash haqida g'amxo'rlik qilamiz. Biz shablonlarimizni o'rnatadigan 2-qismga o'tishdan oldin avval Django-ni o'rnatamiz va asosiy konfiguratsiyani bajaramiz.

![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/3715931a-a049-40e7-82d1-328162313caa)

__1-qadam | Django-ni o'rnating__
Agar sizda Python o'rnatilgan bo'lsa, buyruq satrini oching va **pip install Django** -ni o'rnatmagan bo'lsangiz.

>        1 -- pip install Django
__2-qadam | Loyihani boshlash__
Endi bizda Django o'rnatilgan bo'lsa, keling, loyihamizni yarataylik. Loyiha fayllaringiz kerak bo'lgan joyga CD ni joylashtirsangiz, meniki ish stolida bo'ladi. Biz django-admin startproject “loyiha nomi” dan foydalanamiz  .

Loyihangizni yaratganingizdan so'ng, keyingi bosqichdan oldin uni CD-ga qo'yganingizga ishonch hosil qiling.
>        1 -- django-admin startproject myproject
>        2 -- cd C:\users\dennis\desktop\myproject
__3-qadam | Ilova yaratish__

Python manage.py startapp “appname” yordamida birinchi ilova fayllarini yarating.
>        1 -- python manage.py startapp dukon
__4-qadam | Ilovani settings.py ga qo'shing__


Loyihangizni ochganingizda, loyihangiz papkasida biz yaratgan ilovani ko'rishingiz kerak. Yangi ilovani settings.py orqali INSTALLED_APPS ilovasiga qo‘shganingizga ishonch hosil qiling
![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/c5b8ad7a-f1a9-4d6a-80f9-1ecd749ec00b)

__Xulosa:__

Buyruqlar qatorida "python manage.py runnserver" ni ishga tushiring va  [127.0.0.1:8000](http://127.0.0.1:8000/) portini oching . Agar hamma narsa to'g'ri bajarilgan bo'lsa, siz quyidagi rasmdagi kabi standart Django ochilish sahifasini ko'rishingiz kerak.
![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/368f7bdd-8e8b-4fc6-8401-3adbf8374d79)

## 2-qism | Shablonlar
Umumiy koʻrinish:

Endi bizning ilovamiz (do'kon) loyihamiz bilan sozlangan bo'lsa, shablonlarimizni saqlash uchun papka yarataylik. Bizning html fayllarimiz ilovamiz ichida "shablonlar" deb nomlangan papkada saqlanadi.

__1-qadam | Shablonlar papkasini yaratish__

Yangi ilova (do'kon) ichida __"templates"__ deb nomlangan papka yarating, andozalar jildida ilova bilan bir xil nomdagi boshqa papka yarating. Bunday holda, agar siz men kabi ilovangizni "do'kon" deb nomlagan bo'lsangiz, bu jildning nomi bo'lishi kerak.

Bu ortiqcha ko'rinadi, lekin fayl tuzilishi ushbu ilova nomi (dukon) --> tempaltes --> ilova nomi (dukon) kabi ko'rinishi kerak.
![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/0b40182e-1f16-49db-943e-aa35816f1d39)
__2-qadam | Shablonlar yaratish__
[00:06:26](https://youtu.be/_ELCMngbM0E?t=386)
Biz "do'kon" deb atagan papkaning ichida (Shablonlar papkasida) biz html fayllarimizni saqlaymiz. 

Hozir, keling, bizga kerak bo'ladigan barcha shablonlarni va boshqa barcha shablonlar meros oladigan bitta asosiy shablonni yarataylik.

  *  Main.html  → Hammasi meros oladigan shablon
  * Store.html  → Bosh sahifa/do‘kon old tomoni barcha mahsulotlar bilan
  * Cart.html  → Foydalanuvchilar savatchasi
  * Checkout.html  → Chiqish sahifasi
  * Hozircha har bir sahifa nomini h3 teglarida qo'shing, shunda biz ularni sinab ko'ramiz
![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/4dc8b0fc-d2fb-432c-83aa-dd0a6f3a9b18)
To'g'ri papkada html fayllarni yaratayotganingizga ishonch hosil qilish uchun yuqoridagi rasmga qarang.
![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/6eb2bfc3-d38b-4ab9-92d2-07cbd67b2cec)

__Xulosa:__
***
Keyingi qismda biz "ko'rishlar" va "url yo'llari" yaratish orqali ularni ko'rsatish haqida g'amxo'rlik qilamiz.



