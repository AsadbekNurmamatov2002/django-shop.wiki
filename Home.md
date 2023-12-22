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


__3-qism | Koʻrishlar va URL manzillar__
Umumiy koʻrinish:

Keling, ushbu andozalarni ko'rsatishimiz uchun bir nechta "ko'rinishlar" va "url yo'llari" ni yarataylik.
__1-qadam | Ko'rishlar yaratish__

Ilovalaringizning views.py faylida 3 ta ko'rinish hosil qiling. Hozir biz yaratgan shablonlarni render qilmoqchimiz. Keling, hozircha bo'sh kontekstda yaratamiz va o'tamiz.
>       from django.shortcuts import render
>    
>       def dukon(request):
>          context = {}
>          return render(request, 'dukon/dukon.html', context)
>
>       def cart(request):
>          context = {}
> 	   return render(request, 'dukon/cart.html', context)
>
>       def checkout(request):
>          context = {}
>	   return render(request, 'dukon/checkout.html', context)
![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/63a08a40-ac86-4dbf-809b-2b806b4d92b2)

__2-bosqich | URL manzillari__
Endi biz ushbu ko'rinishlarni chaqirish uchun ba'zi "url yo'llari" ni yaratishimiz kerak.

Ilovangiz ichida "urls.py" nomli fayl yarating.

Ilova ichida "ko'rinishlar" bilan birga "yo'l" ni import qiling va urlpatterns ro'yxatini yarating. "urlpatterns" ichida har bir ko'rinish uchun bittadan 3 ta yo'l yaratiladi va ularga nom bering.
from django.urls import path

>      from . import views
>   
>      urlpatterns = [
>          path('', views.dukon, name="dukon"),
>	   path('cart/', views.cart, name="cart"),
> 	   path('checkout/', views.checkout, name="checkout"),
>      ]
![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/9f6256ac-dc78-4293-846a-fbc6dbd2e64e)
__3-qadam | Asosiy URL konfiguratsiyasi__


Yangi URL manzillarimizni ulash uchun loyiha  urls.py faylini ochishimiz va uni "qo'shishimiz" kerak. 

Avval "yo'l" dan keyin "inlcude" ni import qiling va biz "do'kon" ichida yaratgan yangi urls.py ga ishora qiluvchi yo'lni qo'shing.
>        from django.contrib import admin
>        from django.urls import path, include
>
>        urlpatterns = [
>           path('admin/', admin.site.urls),
>           path('', include('dukon.urls')),
         ]

![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/d9badc11-ceca-4f58-b6e3-ee2ba9887a31)


__Xulosa:__

Endi shablonlarimiz, ko'rinishlarimiz va URL manzillarimiz sozlangan bo'lsa, biz serverimizni ishga tushirishimiz va 8000 portida sahifalarimizni ko'rishimiz kerak.

///Buyruqning satri

python manage.py runserver
![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/44655582-1ed0-41bc-b5c6-8a9348d2904e)
Agar siz shablonlaringiz yuqoridagi rasmga o'xshashligini ko'rsangiz; siz keyingi bosqichga o'tishga tayyorsiz :)
## 4-qism | Statik fayllar
Umumiy koʻrinish:

Shablonlarimiz ustida ishlashni boshlashdan oldin, keling, tasvirlar, CSS va JS fayllari uchun statik fayllarni sozlaymiz.

__1-qadam | "Statik" papka__

Ildiz katalogingizda yani loyiha va app popkallari yonidan  "statik" deb nomlangan papka yarating.

Yangi "statik" jildida "CSS" va "Rasmlar" deb nomlangan boshqa papka yarataylik. Ushbu fayllar bizning barcha CSS va rasmlarimizni saqlaydi.
![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/69dfa8d6-deab-43eb-87b6-89e3403e03f4)
__2-bosqich | CSS fayli__

CSS papkasida main.css fayl chaqiruvini yarataylik. Keyinchalik bu fayl CDN bootstrap bilan birga har bir sahifa uchun uslubning asosiy manbai bo'ladi. 

“Main.css” ichida keling, effektlarni darhol ko‘rishimiz uchun korpusga uslub va fon rangini ko‘k rangga aylantiraylik.


>     body{
>        background-color:blue;
>     }
3-qadam | STATICFILES_DIRES
Endi bu effektni ko'rish uchun, keling, settings.py-da narsalarni sozlaymiz va keyin ushbu havolani shablonimizga qo'shamiz.

"Settings.py" da bizda allaqachon __"STATIC_URL"__ bo'lishi kerak. Endi biz faqat __"STATICFILES_DIRS"__ qo'shishimiz va uni asosiy katalogimizda yaratgan yangi statik jildga yo'naltirishimiz kerak.

>       STATICFILES_DIRS = [
>            os.path.join(BASE_DIR, 'static')
>       ]
![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/f014b65c-bc74-4ee1-b5fb-ba7fe6841ad7)
__4-qadam | Sahifaga statik fayllar qo'shing__

Settings.py da sozlangan narsalardan so'ng, shablonimizga uslublar jadvalini qo'shamiz. Hozircha uni “store.html” bosh sahifamizga qo'shamiz.

Avval shablonga statikni yuklashimiz va keyin dinamik yo'l bilan havolani qo'shishimiz kerak.
![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/41b1ac0f-275f-4a01-bd9e-b443b60f5eb2)
Bu bizga yomon ko'k fonni beradi. Bu hozir dahshatli ko'rinadi, lekin hech bo'lmaganda biz ishlayotganini bilamiz :)
![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/6638beb5-7d9c-493e-955c-7ba3999837cc)
__5-qism | Asosiy shablon__
Umumiy koʻrinish:

Shablonni loyihalashga kirishishdan oldin, bizda mavjud bo'lgan ko'k fon va tasvirni olib tashlaymiz.

Sizning CSS faylingiz hozir bo'sh bo'lishi kerak va store.html faylingiz faqat {% load static %} va <h3>store</h3> dan iborat bo'lishi kerak.
__1-qadam | main.html ga HTML Boilerplate qo'shing__

main.html ni oching va “Ecom” sarlavhali standart HTML tartibini yarating.
![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/311c405d-e807-46f8-a4ff-7920c41c1240)

__2-qadam | Bootstrap qo'shish__

Biz Bootstrap-dan ko'plab uslublarimiz va asosiy tartib uchun foydalanamiz. Keling,  __https://getbootstrap.com/__ saytiga o'tamiz  va kerakli CSS havolasini va JavaScript havolalarini joylashtiramiz.


![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/fba2cc90-f009-4c70-a453-9c5efc6e1e92)

CSS havolasini <head> tegiga va javascript havolalarini yopilish tanasi tegining ustiga qo'shing.
![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/bde0149e-70dd-4603-887f-7f8e29e43773)
__3-qadam | Konteyner/Navbar joy ushlagichi__

Navbarni qo'shishdan oldin, shablonga to'ldiruvchi qo'shamiz va barcha sahifalar asosiy shablondan meros bo'lib qolganligiga ishonch hosil qilamiz.

<body> tegi ichida barcha tarkibni boshqa shablonlarda markazlashtirish uchun avvalo "konteyner" klassi bilan div yarataylik.

Div ichida keling, sahifalar uchun blok tegini yarataylik, bu erda barcha boshqa sahifalar uchun kontent o'rnatiladi. Men sahifaning mazmuni va yuqori qismi o'rtasida biroz bo'linish yaratish uchun <br> tegini qo'shdim.

Hozircha navbar to'ldiruvchisi uchun <h3> tegini qo'shamiz. Keyingi bosqichda biz haqiqiy navbarga o'tamiz.

![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/15d5d46f-62dc-456d-881c-ae1f7606ddf9)
![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/2e0cf3bb-2d02-4474-8ee4-5ddcb5f249cd)

__5-qadam | Meros olish__

Endi biz boshqa barcha sahifalarni (store.html, cart.html, checkout.html) main.html dan meros qilib olishini xohlaymiz. Keling, har bir shablonga quyidagi kodni qo'shamiz, lekin kontent bloklari ichidagi matn hali ham noyob bo'lishiga ishonch hosil qiling.
![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/c8e67b97-95c6-46a3-8850-57663c2d222e)
__Xulosa:_-

Endi har bir sahifada o'z nomi bilan birga navbat paneli bo'lishi kerak.
![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/47720fac-0d86-43bf-bf17-3b252d0e92a5)


__6-qism | Navbar__
Umumiy koʻrinish:

Navbarimiz uchun biz  [getbootstrap.com](https://getbootstrap.com/docs/4.0/components/navbar/#supported-content) saytidan foydalanamiz  va uni o'rnatganimizdan so'ng unga moslashtiramiz. Taqdim etilgan havolaga o'ting va quyidagiga o'xshash navbarni toping va kodni nusxa oling.

Keyingi bosqichda men taqdim etgan manba kodidan ham foydalanishingiz mumkin.

### __1-qadam | Bootstrap Navbar__

Barcha kodlarni navigatsiya paneliga nusxalang va uni "main.html" dagi ochilish asosiy tegi ostiga qo'ying va bizda mavjud bo'lgan to'ldiruvchi navbardan xalos bo'ling.
![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/e9e2fef0-a73c-4532-bb1e-d3ef4f37277b)
templates file dan yange file oshing __add__ va uni ichidan __navbar.html__ oching va bootsrab dan olgan navbar codni quying
![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/5016f1de-8650-4bda-9618-909750cf6ecc)

![image](https://github.com/AsadbekNurmamatov2002/django-shop/assets/144318530/f8800778-925c-407e-8cb3-7f97821183a6)
__2-bosqich | Qorong'i mavzu__
[00:23:38](https://youtu.be/_ELCMngbM0E?t=1418)
Navbar paneli rangini o'zgartirish uchun: "navbar-light" sinfini "navbar-dark" ga va bg-light ni bg-dark ga o'zgartiring.

Oldin:

>       <nav class="navbar navbar-expand-lg navbar-light bg-light">
Keyin:

>     <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
Bularning barchasi hali ham main.html da



__3-qadam | Navbarni moslashtiring__
Biz qo'shgan Bootstrap navbar panelini ehtiyojlarimizga moslashtirmoqchimiz. Quyida biz yangilanayotgan maydonlarni ajratib ko'rsatgan holda asl Bootstrap kodini joylashtiraman. Qizil rang bilan belgilangan har qanday narsani olib tashlash kerak , yashil esa biz qo'shamiz .

  1  - Sarlavhani "Navbar" dan "Ecom" ga o'zgartiring va urlni bosh sahifamizga o'rnating  

  2    -Qo'shimcha havolalarniolib tashlang

  3    - Shakl o'raminiolib tashlang

  4    -class="form-inline my-2 my-lg-0" klassi bilan divyaratingUshbu o'ram asl shaklning joylashishini ushlab turishi kerak, ammo endi xarid qilish savatimiz havolasini va kirish tugmachasini ushlab turing

  5    -Kirish tugmasiyaratishKirish sahifasini yaratmagunimizcha, havolani hozircha bo'sh qoldiramiz

  6    - Savat sahifasiga havolayarating

  7    - Savat ichidagi havola,xarid qilish savatchasi tasviriniqo'shing

  8    - "Savat jami" identifikatori bilan paragraf yorlig'iga jami savatniqo'shing


