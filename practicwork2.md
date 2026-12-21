# Практична робота № 2

**Дисципліна:** Основи побудови інформаційних систем та мереж (ОК-13)

**Тема:** Структура повідомлень прикладного протоколу HTTP. Формування запиту вручну

|Поле|Значення|
|-|-|
|Студент (прізвище, ім'я, по батькові)|Василіогло Микола Сергійович|
|Група|F5-2.01|
|Номер варіанта|4|
|Індивідуальний домен|torproject.org|
|«Чужий» домен для завдання A.3.1 (варіант ± 20)|sumdu.edu.ua|
|Середовище виконання|killercoda(ubuntu)|
|Дата виконання|07.10.26|

> Бланк заповнюють, не змінюючи структури розділів. Порожні заготовки блоків коду замінюють власними виводами. Позначки-підказки в кутових дужках вилучають.

\---

## Частина A. Збір експериментальних даних

### Завдання A.1. Формування запиту вручну

**Команда:**

```
nc -C torproject.org 80


```

**Набраний запит:**

```
GET / HTTP/1.1

Host: torproject.org

Connection: close


```

**Відповідь:**

```
HTTP/1.1 301 Moved Permanently

Date: Wed, 07 Oct 2026 05:26:10 GMT

Server: Apache

X-Content-Type-Options: nosniff

X-Frame-Options: sameorigin

X-Xss-Protection: 1

Referrer-Policy: no-referrer

Location: https://www.torproject.org/

Content-Length: 339

Connection: close

Content-Type: text/html; charset=iso-8859-1



<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">

<html><head>

<title>301 Moved Permanently</title>

</head><body>

<h1>Moved Permanently</h1>

<p>The document has moved <a href="https://www.torproject.org/">here</a>.</p>

<hr>

<address>Apache Server at torproject.org Port 80</address>

</body></html>


```

\---

### Завдання A.2. Запит без поля `Host` у версії 1.1

**Команда:**

```
printf 'GET / HTTP/1.1\\r\\nConnection: close\\r\\n\\r\\n' | nc torproject.org 80


```

**Вивід:**

```
HTTP/1.1 400 Bad Request

Date: Wed, 07 Oct 2026 05:27:21 GMT

Server: Apache

X-Content-Type-Options: nosniff

X-Frame-Options: sameorigin

X-Xss-Protection: 1

Referrer-Policy: no-referrer

Content-Length: 346

Connection: close

Content-Type: text/html; charset=iso-8859-1



<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">

<html><head>

<title>400 Bad Request</title>

</head><body>

<h1>Bad Request</h1>

<p>Your browser sent a request that this server could not understand.<br />

</p>

<hr>

<address>Apache Server at hetzner-hel1-03.torproject.org Port 80</address>

</body></html>


```

\---

### Завдання A.3. Вплив поля `Host` на відповідь сервера

#### A.3.1. Чуже доменне ім'я в полі `Host`

**Команда:**

```
printf 'GET / HTTP/1.1\\r\\nHost: sumdu.edu.ua\\r\\nConnection: close\\r\\n\\r\\n' | nc torproject.org 80
```

**Вивід:**

```
HTTP/1.1 200 OK

Date: Wed, 07 Oct 2026 05:31:22 GMT

Server: Apache

X-Content-Type-Options: nosniff

X-Frame-Options: sameorigin

X-Xss-Protection: 1

Referrer-Policy: no-referrer

Last-Modified: Tue, 02 Oct 2018 10:02:57 GMT

ETag: "20c-5773c06b2cb8b"

Accept-Ranges: bytes

Content-Length: 524

Vary: Accept-Encoding

Connection: close

Content-Type: text/html



<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 3.2//EN">

<HTML>

<HEAD>

&#x20;  <TITLE>Welcome to hetzner-hel1-03!</TITLE>

</HEAD>

<BODY>



<H1>Welcome to hetzner-hel1-03!</H1>



This is hetzner-hel1-03, a system run by and for the <a href="http://www.torproject.org/">Tor Project</a>.

She does stuff.

What kind of stuff and who our kind sponsors are you might learn on

<a href="http://db.torproject.org/machines.cgi?host=hetzner-hel1-03">db.torproject.org</a>.



<P>

<HR NOSHADE />

<FONT size="-1">torproject-admin</FONT>



</BODY>

</HTML>
```

#### A.3.2. Неіснуюче ім'я в полі `Host`

**Команда:**

```
printf 'GET / HTTP/1.1\\r\\nHost: opism-pr02.invalid\\r\\nConnection: close\\r\\n\\r\\n' | nc torproject.org 80
```

**Вивід:**

```
HTTP/1.1 200 OK

Date: Wed, 07 Oct 2026 05:34:03 GMT

Server: Apache

X-Content-Type-Options: nosniff

X-Frame-Options: sameorigin

X-Xss-Protection: 1

Referrer-Policy: no-referrer

Last-Modified: Thu, 12 Sep 2019 14:19:28 GMT

ETag: "1f8-5925bd3567efb"

Accept-Ranges: bytes

Content-Length: 504

Vary: Accept-Encoding

Connection: close

Content-Type: text/html



<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 3.2//EN">

<HTML>

<HEAD>

&#x20;  <TITLE>Welcome to web-fsn-02!</TITLE>

</HEAD>

<BODY>



<H1>Welcome to web-fsn-02!</H1>



This is web-fsn-02, a system run by and for the <a href="http://www.torproject.org/">Tor Project</a>.

She does stuff.

What kind of stuff and who our kind sponsors are you might learn on

<a href="http://db.torproject.org/machines.cgi?host=web-fsn-02">db.torproject.org</a>.



<P>

<HR NOSHADE />

<FONT size="-1">torproject-admin</FONT>



</BODY>

</HTML>```

#### A.3.3. Запит без поля `Host` у версії 1.0

**Команда:**

```
printf 'GET / HTTP/1.0\\r\\n\\r\\n' | nc torproject.org 80
```

**Вивід:**

```
HTTP/1.1 200 OK

Date: Wed, 07 Oct 2026 05:39:53 GMT

Server: Apache

X-Content-Type-Options: nosniff

X-Frame-Options: sameorigin

X-Xss-Protection: 1

Referrer-Policy: no-referrer

Last-Modified: Wed, 29 Mar 2023 17:13:26 GMT

ETag: "1f8-5f80d181d4682"

Accept-Ranges: bytes

Content-Length: 504

Vary: Accept-Encoding

Connection: close

Content-Type: text/html



<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 3.2//EN">

<HTML>

<HEAD>

&#x20;  <TITLE>Welcome to web-dal-07!</TITLE>

</HEAD>

<BODY>



<H1>Welcome to web-dal-07!</H1>



This is web-dal-07, a system run by and for the <a href="http://www.torproject.org/">Tor Project</a>.

She does stuff.

What kind of stuff and who our kind sponsors are you might learn on

<a href="http://db.torproject.org/machines.cgi?host=web-dal-07">db.torproject.org</a>.



<P>

<HR NOSHADE />

<FONT size="-1">torproject-admin</FONT>



</BODY>

</HTML>```

Зведення результатів наведено в **Додатку Д**.

\---

### Завдання A.4. Два запити в одному з'єднанні

**Команда:**

```
printf 'GET /opism-pr02-12345 HTTP/1.1\\r\\nHost: torproject.org\\r\\n\\r\\nGET / HTTP/1.1\\r\\nHost: torproject.org\\r\\nConnection: close\\r\\n\\r\\n' | nc -C torproject.org 80
```

**Вивід:**

```
HTTP/1.1 301 Moved Permanently

Date: Wed, 07 Oct 2026 05:35:53 GMT

Server: Apache

X-Content-Type-Options: nosniff

X-Frame-Options: sameorigin

X-Xss-Protection: 1

Referrer-Policy: no-referrer

Location: https://www.torproject.org/opism-pr02-12345

Content-Length: 355

Content-Type: text/html; charset=iso-8859-1



<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">

<html><head>

<title>301 Moved Permanently</title>

</head><body>

<h1>Moved Permanently</h1>

<p>The document has moved <a href="https://www.torproject.org/opism-pr02-12345">here</a>.</p>

<hr>

<address>Apache Server at torproject.org Port 80</address>

</body></html>

HTTP/1.1 301 Moved Permanently

Date: Wed, 07 Oct 2026 05:35:53 GMT

Server: Apache

X-Content-Type-Options: nosniff

X-Frame-Options: sameorigin

X-Xss-Protection: 1

Referrer-Policy: no-referrer

Location: https://www.torproject.org/

Content-Length: 339

Connection: close

Content-Type: text/html; charset=iso-8859-1



<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">

<html><head>

<title>301 Moved Permanently</title>

</head><body>

<h1>Moved Permanently</h1>

<p>The document has moved <a href="https://www.torproject.org/">here</a>.</p>

<hr>

<address>Apache Server at torproject.org Port 80</address>

</body></html>
```

**Кількість отриманих відповідей:**
2
**Коди стану отриманих відповідей:**
301 Moved Permanently
\---

### Завдання A.5. Запит за допомогою клієнтської програми

**Команда:**

```
curl -v --http1.1 http://torproject.org/ -o /dev/null
```

**Вивід:**

```
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current

&#x20;                                Dload  Upload   Total   Spent    Left  Speed

&#x20; 0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0\* Host torproject.org:80 was resolved.

\* IPv6: 2a01:4f9:c010:19eb::1, 2620:7:6002:0:466:39ff:fe7f:1826, 2a01:4f8:fff0:4f:266:37ff:feae:3bbc, 2a01:4f8:fff0:4f:266:37ff:fe2c:5d19, 2620:7:6002:0:466:39ff:fe32:e3dd

\* IPv4: 204.8.99.144, 204.8.99.146, 95.216.163.36, 116.202.120.165, 116.202.120.166

\*   Trying 204.8.99.144:80...

\* Connected to torproject.org (204.8.99.144) port 80

> GET / HTTP/1.1

> Host: torproject.org

> User-Agent: curl/8.5.0

> Accept: \*/\*

> 

< HTTP/1.1 301 Moved Permanently

< Date: Wed, 07 Oct 2026 05:37:06 GMT

< Server: Apache

< X-Content-Type-Options: nosniff

< X-Frame-Options: sameorigin

< X-Xss-Protection: 1

< Referrer-Policy: no-referrer

< Location: https://www.torproject.org/

< Content-Length: 339

< Content-Type: text/html; charset=iso-8859-1

< 

{ \[339 bytes data]

100   339  100   339    0     0   1139      0 --:--:-- --:--:-- --:--:--  1137

\* Connection #0 to host torproject.org left intact
```

\---

### Завдання A.6. Запит через захищене з'єднання

**Ресурс, на якому виконано завдання:** torproject.org

**Підстава для використання резервного ресурсу (заповнюють за потреби):**

**Команда:**

```
openssl s\_client -connect torproject.org:443 -servername torproject.org -crlf -quiet
```

**Набраний запит:**

```
GET / HTTP/1.1

Host: torproject.org

Connection: close
```

**Вивід:**

```
HTTP/1.1 301 Moved Permanently

Date: Wed, 07 Oct 2026 05:38:25 GMT

Server: Apache

X-Content-Type-Options: nosniff

X-Frame-Options: sameorigin

X-Xss-Protection: 1

Referrer-Policy: no-referrer

Strict-Transport-Security: max-age=15768000; preload

Location: https://www.torproject.org/

Content-Length: 340

Connection: close

Content-Type: text/html; charset=iso-8859-1



<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">

<html><head>

<title>301 Moved Permanently</title>

</head><body>

<h1>Moved Permanently</h1>

<p>The document has moved <a href="https://www.torproject.org/">here</a>.</p>

<hr>

<address>Apache Server at torproject.org Port 443</address>

</body></html>
```

\---

## Частина B. Розбір полів заголовка

Розбирається відповідь, отримана в завданні A.1.

**Загальна кількість полів заголовка у відповіді: 10**

|№|Поле заголовка|Значення|Призначення (власне формулювання)|Походження: сервер / проміжний вузол / не визначено|Обґрунтування|
|-|-|-|-|-|-|
|1|   Date|Wed, 07 Oct 2026 05:26:10 GMT|Фіксація дати й  часу генерації повідомлення відповіді за utc|сервер|час береться з внутрішнього системного годинника самого сервера в момент відправки   |
|2 |  Server|Apache|Ідентифікація пз вебсервера, що обслуговує запит|сервер|сам сервер Apache повідомляє про себе, це ж ім'я продубльовано внизу HTML-сторінки|
|3 | X-Content-Type-Options|nosniff|Заборона браузеру самовільно змінювати або вгадувати тип контенту всупереч полю Content-Type|сервер|це стандартне правило безпеки, яке адміністратори прописали безпосередньо в конфігурації Apache|
|4| X-Frame-Options|sameorigin|Захист користувача від атак типу Clickjacking через дозвіл показу сторінки у фреймах лише на тому самому домені|сервер|політика безпеки сайту, яка налаштована на самому вебсервері|
|5 |X-Xss-Protection|1|активація вбудованих фільтрів клієнтського браузера для блокування міжсайтового скриптингу|сервер|ще одне правило захисту, задане в конфігураційному файлі сервера|
|6 |Referrer-Policy|no-referrer|Повна заборона передачі url адреси джерела у заголовку Referer під час переходів за посиланнями|сервер|Налаштування приватності|
|7| Location|https://www.torproject.org/|Перенаправлення клієнта на нову цільову адресу ресурсу (з незахищеного HTTP на захищений HTTPS)|сервер|на сервері стоїть правило перекидати будь-який вхідний HTTP-трафік на захищений HTTPS|
|8 |Content-Length|339| точний розмір тіла відповіді (HTML-коду сторінки перенаправлення) у байтах|сервер|сервер створив текст сторінки редиректу і сам порахував кількість його байтів|
|9<br />| Connection|close|повідомлення що з'єднання буде розірвано одразу після відповіді|сервер|сервер виконав вимогу з запиту|
|10 |Content-Type|text/html; charset=iso-8859-1|визначає тип даних та таблиці кодування символів|сервер|сервер сам визначає тип файлу, який він віддав|

> Рядок наводять на кожне поле, яке реально надійшло. Зайві рядки вилучають, за потреби додають нові. Поле, походження якого встановити не вдалося, зазначають із позначкою «не визначено» та поясненням утруднення.

\---

## Частина D. Висновки

Обсяг — 150–300 слів. Висновки спираються на власні спостереження.

**D.1.** Що з поведінки сервера виявилося неочевидним або несподіваним. Конкретно, з посиланням на рядок виводу.

Найбільш неочевидною виявилася реакція сервера на передачу чужого та неіснуючого доменів у полі `Host`. Я очікував побачити стандартну помилку на кшталт `404 Not Found` або `400 Bad Request`, проте сервер повернув код успіху `HTTP/1.1 200 OK` і віддав HTML-код технічної сторінки з рядками `<TITLE>Welcome to hetzner-hel1-03!</TITLE>` (завдання A.3.1) та `<TITLE>Welcome to web-fsn-02!</TITLE>` (завдання A.3.2). Це свідчить про те, що за відсутності збігу з відомими сайтами Apache автоматично перемикається на обслуговування віртуального хоста за замовчуванням. Також було несподівано, що різні запити потрапляли на різні фізичні машини (`hetzner-hel1-03`, `web-fsn-02`, `web-dal-07`), хоча я звертався до одного домену `torproject.org`.

**D.2.** Яке з полів заголовка викликало найбільше утруднення при визначенні походження (частина B) та з якої причини.

Найбільше труднощів викликали заголовки безпеки `X-Content-Type-Options: nosniff`, `X-Frame-Options: sameorigin` та `X-Xss-Protection: 1`. На відміну від поля `Server: Apache` чи `Date`, походження яких очевидно пов'язане із самим вебсервером, ці три заголовки часто додаються не в конфігурації самого Apache, а на проміжному вузлі — наприклад, на зворотному проксі, балансувальнику навантаження або CDN. Без додаткової перевірки неможливо бути повністю впевненим, на якому саме рівні інфраструктури їх прописано.

**D.3.** Яке питання залишилося без відповіді після виконання роботи.

Чому під час звернення до того самого домену `torproject.org` через захищене з'єднання HTTPS (завдання A.6) сервер додає заголовок `Strict-Transport-Security: max-age=15768000; preload`, якого немає у відповіді на порту 80 (завдання A.1), і як саме відбувається балансування запитів між серверами `hetzner-hel1-03`, `web-fsn-02` та `web-dal-07`?

\---

## Контрольні питання

**1.** У завданні A.1 сервер не надсилав відповіді, доки не було введено порожній рядок. Чим це зумовлено?

за стандартом HTTP порожній рядок це сигнал що клієнт закінчтив друкувати і черга сервера обробляти запити



**2.** Порівняйте результати завдань A.1, A.2 та A.3.1–A.3.3 (таблиця Додатка Д). За яких значень поля `Host` і за якої версії протоколу сервер обслуговує запит, а за яких — ні? Яку задачу розв'язує поле `Host`? Відповідь має посилатися на конкретні рядки ваших виводів.

У завданні A.2, коли у версії `HTTP/1.1` поле `Host` було відсутнє, сервер відмовив в обслуговуванні та повернув помилку `HTTP/1.1 400 Bad Request`. У завданні A.1 зі своїм доменом (`Host: torproject.org`) він повернув перенаправлення `HTTP/1.1 301 Moved Permanently` на `https://www.torproject.org/`. У завданнях A.3.1 (`Host: sumdu.edu.ua`), A.3.2 (`Host: opism-pr02.invalid`) та A.3.3 (версія `HTTP/1.0` без поля `Host`) сервер усе одно обслужив запит із кодом `HTTP/1.1 200 OK` і показав вітальну сторінку хоста за замовчуванням (`Welcome to hetzner-hel1-03!`, `Welcome to web-fsn-02!`, `Welcome to web-dal-07!`).

Поле `Host` розв'язує задачу віртуального хостингу: воно дозволяє одному вебсерверу з єдиною IP-адресою розрізняти, до якого саме сайту звертається клієнт, і віддавати відповідний контент (або застосовувати правильне перенаправлення).



**3.** Скільки відповідей надійшло у завданні A.4 і з якими кодами стану? Чи залежить відповідь сервера на порту 80 від запитаного шляху — і що це говорить про роль цього сервера? Якщо надійшла одна відповідь, знайдіть у ній поле заголовка, яке це пояснює, або зазначте, що такого поля немає. Якщо надійшло дві — що це означає для клієнтської програми, яка завантажує сторінку з великою кількістю вкладених ресурсів?

Надійшло дві відповіді, і обидві з кодом 301 Moved Permanently

Серверу на 80 порту абсолютно байдуже, яку сторінку у нього просять: чи справжню головну, чи вигадану. він навіть не шукає цей файл на диску, а просто перекидає користувача на таку ж адресу в HTTPS. Це означає, що цей сервер працює як звичайний стрілочник.   Те, що прийшло дві відповіді підряд показує,що з'єднання не розривалося після першого разу. Для браузера це величезний плюс, він може за одне підключення завантажити всю сторінку, картинки й стилі, не витрачаючи час на відкриття зв'язку для кожного файлу окремо.



**4.** Які поля заголовка програма `curl` додала самостійно (завдання A.5)? Ці поля не є обов'язковими — сервер відповів і без них у завданні A.1. З якою метою їх додано?

User-Agent: curl/8.5.0 — програма представилася серверу, хто вона така і якої версії.

Accept: \*/\* — програма повідомила, що готова прийняти дані в будь-якому форматі



**5.** За якими ознаками у вашому виводі виявляється присутність проміжного вузла? Якщо таких ознак не виявлено, поясніть, що з цього випливає.

Ознак проміжних проксі  немає.

Але в кожному завданні сервер підписувався різними іменами комп'ютерів (hetzner-hel1-03, web-fsn-02, web-dal-07). Це показує, що запити йдуть напряму до цілої групи однакових серверів Tor Project, і спеціальний розподільник просто розкидає відвідувачів між різними вільними машинами.



**6.** Три рядки, про які не йшлося на лекції, наведено в **Додатку В**.

\---

## Додаток В. Відповіді на питання 6

|№|Рядок виводу|Джерело (номер завдання)|
|-|-|-|
|1|X-Content-Type-Options: nosniff|А.1|
|2|ETag: "20c-5773c06b2cb8b"|А.3.1|
|3|Strict-Transport-Security: max-age=15768000; preload|А.6|

\---

## Додаток Д. Зведення результатів завдання A.3

**Вузол, з яким установлювалося з'єднання (у всіх пробах однаковий):**

|Проба|Значення поля `Host`|Версія|Код стану|Обсяг тіла відповіді|Збігається з A.1 (так / ні)|
|-|-|-|-|-|-|
|A.1 (вихідна)|torproject.org|1.1|301 Moved Permanently|339|—|
|A.2|поле відсутнє|1.1|400 Bad Request|346|ні|
|A.3.1|sumdu.edu.ua|1.1|200 |524|ні|
|A.3.2|`opism-pr02.invalid`|1.1|200|504|ні|
|A.3.3|поле відсутнє|1.0|200|504|ні|

**Висновок за таблицею (2–4 речення):** що саме змінювалося у запиті від проби до проби і як на це реагував сервер.

змінювалася версія протоколу та значенння Хост. у 1.1 за відсутності хоста сервер відмовив помилкою 400, а у 1.0 успішно повернув код 200. при чужому або неіснуючому імені сервер не повертав помилку, а віддавав вітальну сторінку дефолтного віртуального хоста. 

\---

## Декларування використання технологій штучного інтелекту

Для цієї роботи встановлено **рівень Р3 — ШІ як співвиконавець**.

Виводи команд частини A не можуть бути згенеровані та мають бути отримані внаслідок фактичного виконання команд.

**Чи використовувалися технології ШІ під час виконання роботи:** Так 

Якщо так, заповнюють таблицю. Якщо ні, таблицю вилучають.

|№|Інструмент (назва, версія)|Етап роботи|Дослівний текст запиту (промпту)|Як використано результат|
|-|-|-|-|-|
|1|gemini|частина В|обьясни призначення и обгрунтуй походженя X-Content-Type-Options X-Frame-Options X-Xss-Protection|зрозумів та заповинв відповідні рядки у таблиці.|
|2|gemini|контрольні запитання|поясни 3 запитання|прочитав пояснення та самостійно відповів на питання|

**Підтвердження:** усі виводи команд, наведені в частині A, отримано внаслідок фактичного виконання команд на зазначеному індивідуальному домені.

\---

*ОПІСМ (ОК-13) · Практична робота № 2 · бланк звіту*

