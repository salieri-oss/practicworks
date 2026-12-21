# Практична робота № 1

**Дисципліна:** Основи побудови інформаційних систем та мереж

**Тема:** Спостереження за процесом звернення до вебресурсу. Побудова власної моделі рівнів взаємодії

|||
|-|-|
|**Прізвище, ім'я**|Василіогло Микола|
|**Група**|F5-2.01|
|**Номер варіанта**|4|
|**Домен варіанта**|iana.org|
|**Середовище виконання**|*Windows*|
|**Версія curl**|*curl 8.21.0 (Windows) libcurl/8.21.0 Schannel zlib/1.3.2 WinIDN WinLDAP*|
|**Дата виконання**|09.09.2026|

\---

## Частина A. Збір експериментальних даних

### A.1. Запит із діагностичним виводом

**Команда:**

```
curl -v https://iana.org
```

**Вивід:**

```
\* Host iana.org:443 was resolved.

\* IPv6: (none)

\* IPv4: 192.0.43.8

\*   Trying 192.0.43.8:443...

\* schannel: disabled automatic use of client certificate

\* ALPN: curl offers http/1.1

\* ALPN: server did not agree on a protocol. Uses default.

\* Established connection to iana.org (192.0.43.8 port 443) from 192.168.0.103 port 49310

\* using HTTP/1.x

> GET / HTTP/1.1

> Host: iana.org

> User-Agent: curl/8.21.0

> Accept: \*/\*

>

\* Request completely sent off

< HTTP/1.1 301 Moved Permanently

< Date: Wed, 09 Sep 2026 05:45:32 GMT

< Server: Apache

< Location: https://www.iana.org/

< Cache-Control: max-age=345600

< Expires: Sun, 13 Sep 2026 05:45:32 GMT

< Content-Length: 229

< Content-Type: text/html; charset=iso-8859-1

<

<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">

<html><head>

<title>301 Moved Permanently</title>

</head><body>

<h1>Moved Permanently</h1>

<p>The document has moved <a href="https://www.iana.org/">here</a>.</p>

</body></html>

\* Connection #0 to host iana.org:443 left intact```

\---

### A.2. Запит без захисту з'єднання

**Команда:**

```
curl -v http://neverssl.com
```

**Вивід:**

```
\* Host neverssl.com:80 was resolved.

\* IPv6: (none)

\* IPv4: 34.223.124.45

\*   Trying 34.223.124.45:80...

\* connect to 34.223.124.45 port 80 from 0.0.0.0 port 55227 failed: Timed out

\* Failed to connect to neverssl.com:80 after 21198 ms: Could not connect to server

\* closing connection #0

curl: (28) Failed to connect to neverssl.com:80 after 21198 ms: Could not connect to server
```

\---

### A.3. Запит до служби доменних імен

*Windows: `Resolve-DnsName iana.org`*

**Команда (перше виконання):**



**Вивід:**

```
Name                                           Type   TTL   Section    IPAddress

\----                                           ----   ---   -------    ---------

iana.org                                       AAAA   2904  Answer     2001:500:88:200::8

iana.org                                       A      2773  Answer     192.0.43.8
```

**Команда (повторне виконання через 5–7 хвилин):**


```

**Вивід:**

```
Name                                           Type   TTL   Section    IPAddress

\----                                           ----   ---   -------    ---------

iana.org                                       AAAA   2375  Answer     2001:500:88:200::8

iana.org                                       A      2244  Answer     192.0.43.8
```

**Зафіксовані значення:**

|Параметр|Перше виконання|Повторне виконання|
|-|-|-|
|Час виконання (год:хв)|8:53|8:59|
|IP-адреса|192.0.43.8|192.0.43.8|
|Значення TTL|2773|2244|

> Якщо друге значення TTL виявилося більшим за перше — це нормально: кеш резолвера встиг оновитися. Зафіксуйте як є.

\---

### A.4. Контрольний ресурс

**Команда:**

```
curl -v https://google.com
```

**Вивід:**

```
\* Host google.com:443 was resolved.

\* IPv6: (none)

\* IPv4: 142.250.130.138, 142.250.130.102, 142.250.130.113, 142.250.130.100, 142.250.130.101, 142.250.130.139

\*   Trying 142.250.130.138:443...

\* schannel: disabled automatic use of client certificate

\* ALPN: curl offers http/1.1

\* ALPN: server accepted http/1.1

\* Established connection to google.com (142.250.130.138 port 443) from 192.168.0.103 port 51094

\* using HTTP/1.x

> GET / HTTP/1.1

> Host: google.com

> User-Agent: curl/8.21.0

> Accept: \*/\*

>

\* Request completely sent off

\* schannel: remote party requests renegotiation

\* schannel: renegotiating SSL/TLS connection

\* schannel: SSL/TLS connection renegotiated

< HTTP/1.1 301 Moved Permanently

< Location: https://www.google.com/

< Content-Type: text/html; charset=UTF-8

< Content-Security-Policy-Report-Only: object-src 'none';base-uri 'self';script-src 'nonce-xU8YlD2ySYIngxOB\_hcWeQ' 'strict-dynamic' 'report-sample' 'unsafe-eval' 'unsafe-inline' https: http:;report-uri https://csp.withgoogle.com/csp/gws/other-hp

< Date: Wed, 09 Sep 2026 05:55:09 GMT

< Expires: Fri, 09 Oct 2026 05:55:09 GMT

< Cache-Control: public, max-age=2592000

< Server: gws

< Content-Length: 220

< X-XSS-Protection: 0

< X-Frame-Options: SAMEORIGIN

< Alt-Svc: h3=":443"; ma=2592000,h3-29=":443"; ma=2592000

<

<HTML><HEAD><meta http-equiv="content-type" content="text/html;charset=utf-8">

<TITLE>301 Moved</TITLE></HEAD><BODY>

<H1>301 Moved</H1>

The document has moved

<A HREF="https://www.google.com/">here</A>.

</BODY></HTML>

\* Connection #0 to host google.com:443 left intact
```

\---

### A.5. Ресурси з некоректною конфігурацією сертифіката

**Випадок 1**

```
curl -v https://expired.badssl.com
```

```
\* Host expired.badssl.com:443 was resolved.

\* IPv6: (none)

\* IPv4: 104.154.89.105

\*   Trying 104.154.89.105:443...

\* schannel: disabled automatic use of client certificate

\* ALPN: curl offers http/1.1

\* schannel: next InitializeSecurityContext failed: SEC\_E\_CERT\_EXPIRED (0x80090328) - Получен сертификат с истекшим сроком действия.

\* closing connection #0

curl: (35) schannel: next InitializeSecurityContext failed: SEC\_E\_CERT\_EXPIRED (0x80090328) - Получен сертификат с истекшим сроком действия.
```

**Випадок 2**

```
curl -v https://wrong.host.badssl.com
```

```
\* Host wrong.host.badssl.com:443 was resolved.

\* IPv6: (none)

\* IPv4: 104.154.89.105

\*   Trying 104.154.89.105:443...

\* schannel: disabled automatic use of client certificate

\* ALPN: curl offers http/1.1

\* schannel: SNI or certificate check failed: SEC\_E\_WRONG\_PRINCIPAL (0x80090322) - Главное конечное имя неверно.

\* closing connection #0

curl: (60) schannel: SNI or certificate check failed: SEC\_E\_WRONG\_PRINCIPAL (0x80090322) - Главное конечное имя неверно.

More details here: https://curl.se/docs/sslcerts.html



curl failed to verify the legitimacy of the server and therefore could not

establish a secure connection to it. To learn more about this situation and

how to fix it, please visit the webpage mentioned above.
```

**Випадок 3**

```
curl -v https://self-signed.badssl.com
```

```
\*   Trying 104.154.89.105:443...

\* Host self-signed.badssl.com:443 was resolved.

\* IPv6: (none)

\* IPv4: 104.154.89.105

\* schannel: disabled automatic use of client certificate

\* ALPN: curl offers http/1.1

\* schannel: SEC\_E\_UNTRUSTED\_ROOT (0x80090325) - Цепочка сертификатов выпущена центром сертификации, не имеющим доверия.

\* closing connection #0

curl: (60) schannel: SEC\_E\_UNTRUSTED\_ROOT (0x80090325) - Цепочка сертификатов выпущена центром сертификации, не имеющим доверия.

More details here: https://curl.se/docs/sslcerts.html



curl failed to verify the legitimacy of the server and therefore could not

establish a secure connection to it. To learn more about this situation and

how to fix it, please visit the webpage mentioned above.
```

> Якщо використано альтернативний спосіб із параметром `--resolve` — зазначити це та навести фактичну команду.

\---

## Частина B. Власна модель рівнів

**Кількість виділених груп:** \_\_\_

|№|Назва групи (власне формулювання)|Рядки виводу, віднесені до групи|Обґрунтування|
|-|-|-|-|
|1|Візуалізація та вміст сторінки|<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN"><br /><html><head><br /><title>301 Moved Permanently</title><br /></head><body><br /><h1>Moved Permanently</h1><br /><p>The document has moved <a href="https://www.iana.org/">here</a>.</p><br /></body></html>|Користувач отримує кінцевий результат, зміст сторінки, а саме html код.|
|2|Передача між клієнтом та сервером|> GET / HTTP/1.1<br />> Host: iana.org<br />> User-Agent: curl/8.21.0<br />> Accept: \*/\*<br />><br />\* Request completely sent off<br />< HTTP/1.1 301 Moved Permanently<br />< Date: Wed, 09 Sep 2026 05:45:32 GMT<br />< Server: Apache<br />< Location: https://www.iana.org/<br />< Cache-Control: max-age=345600<br />< Expires: Sun, 13 Sep 2026 05:45:32 GMT<br />< Content-Length: 229<br />< Content-Type: text/html; charset=iso-8859-1|Тут визначається що просить клієнт та що відповідає сервер|
|3|Безпека та шифрування|\* schannel: disabled automatic use of client certificate<br />\* ALPN: curl offers http/1.1<br />\* ALPN: server did not agree on a protocol. Uses default.|Перевіряється безпека з'єднання та домовляються за протокол|
|4|Підключення|\*Trying 192.0.43.8:443...<br />\* Established connection to iana.org (192.0.43.8 port 443) from 192.168.0.103 port 49310<br /><br />\* Connection #0 to host iana.org:443 left intact|На цьому етапі встановлюється безпосередній зв'язок між клієнтом та сервером|
|5|пошук адреси сайту|\* Host iana.org:443 was resolved.<br /><br />\* IPv6: (none)<br />\* IPv4: 192.0.43.8|На цьому етапі ім'я домену переводиться в IP-адресу|
|6||||
|7||||

*Групи впорядковано від найближчої до користувача (№ 1) до найближчої до апаратного забезпечення. Зайві рядки вилучити, за потреби — додати.*

**Рядки, які не вдалося віднести до жодної групи:**

|Рядок виводу|Причина утруднення|
|-|-|
|\* using HTTP/1.x|Це повідомлення curl про вибір протоколу. Воно відноситься до двох груп одночасно: передачі даних та узгодження зв'язку.|
|||
|||

\---

## Контрольні питання

**1. Скільки рядків діагностичного виводу передує отриманню даних сторінки (завдання A.1)?**

> Передує 16 рядків діагностичного виводу

**2. Які рядки наявні у виводі A.1 і відсутні у виводі A.2? Чим це зумовлено?**

> У виводі A.1 наявні рядки, що стосуються успішного шифрування та передачі даних: усі рядки з тегом schannel:, ALPN:, рядки самого HTTP-запиту/відповіді (>, <) та вміст HTML-сторінки. Це через те, що  у а1 запит шов на https, а у А2 через незахищений http. Та у а2 взагалі не відбулося підключення через тайм аут

**3. Звідки у виводі з'явилося значення `443`, якщо його не було вказано в адресі?**

> За замовчуванням для хттпс закріплено порт 443

**4. Як змінилося значення TTL між двома запитами (A.3)? Що означає це число?**

> Зменшилося с 2773 до 2244. Воно означає час у секундах, протягом якого запит збергітамитеься в кеші до наступного запиту до сервера.

**5. Чим відрізняються між собою три причини помилок із завдання A.5? Сформулювати кожну однією фразою.**

|Випадок|Причина недовіри|
|-|-|
|`expired`|прострочений сертифікат|
|`wrong.host`|справжній сертифікат але він для іншого домену|
|`self-signed`|сертифікат підписаний самим сервером, а не довіреним центром|

**6. Три рядки з власних виводів, про які не йшлося на лекції 1:**

**6. Три рядки з власних виводів, про які не йшлося на лекції 1:**

|№|Рядок виводу|Джерело (номер завдання)|
|-|-|-|
|1|`* ALPN: server did not agree on a protocol. Uses default.`|A.1|
|2|`< Cache-Control: max-age=345600`|A.1|
|3|`< Alt-Svc: h3=":443"; ma=2592000,h3-29=":443"; ma=2592000`|A.4|

*Пояснення до цих рядків не потрібне.*

\---

## Висновки

*150–300 слів. Спиратися на власні спостереження, а не на матеріал лекції.*

**D.1. Що виявилося неочевидним або несподіваним**

*Назвати конкретно, з посиланням на рядок виводу.*

> У цілому все працює дуже очікувано та гарно. Але було цікавим, що curl спеціально залишає канал після завантаження сторінки, щоб потім зекономити час на повторне підключення.(\* Connection #0 to host iana.org:443 left intact) Також цікаво було спостерігати за ТТЛ.

**D.2. Чому саме така кількість груп у частині B**

*На якій підставі ухвалено рішення. Що змусило б його змінити.*

> Сам процес логічно ділиться на 5 етапів. Якщо було б менше груп, то в одній группі об'єдналися різні за логікою речі, а більша кількість груп призвела б до зайвого подрібнення.

**D.3. Питання, яке залишилося без відповіді**

> Чому під час запиту до `http://neverssl.com` (завдання A.2) сервер не відповів на порт 80 і з'єднання завершилося помилкою `Timed out` через 21 секунду, хоча DNS успішно повернув його IP-адресу `34.223.124.45`? А також чому `google.com` (завдання A.4) повернув одразу 6 IPv4-адрес, і як саме `curl` вирішив обрати першу з них (`142.250.130.138`)?

> 

\---

## Використання штучного інтелекту

*Розділ обов'язковий. Заповнюється незалежно від того, чи використовувався ШІ. Детальні вимоги — у документі «Політика використання технологій штучного інтелекту».*

**Факт використання:** використано

**Установлений рівень для цієї роботи:** Р3 — ШІ як співвиконавець

**Фактичний рівень використання:** Р3

### Використані системи

|Система|Версія або модель|Період використання|
|-|-|-|
|Google AI|Gemini 1.5 Pro|09.09.2026,|

### Промпти

*Наводити дослівно, у тому вигляді, у якому запит було надано системі. Переказ не приймається.*

|№|Розділ роботи|Текст промпта|
|-|-|-|
|1|Частина B. Власна модель рівнів|допоможи на основі логу curl побудувати власну модель рівнів від користувача до апаратури і поясни простішими словами|
|2|Контрольні питання|**2. Які рядки наявні у виводі A.1 і відсутні у виводі A.2? Чим це зумовлено?**|
|3|Висновки|допоможи сформулювати висновки D.1, D.2, D.3 на основі виконаної роботи|

### Дії з отриманим результатом

|№ промпта|Що перевірено|Що змінено|Що відхилено і чому|
|-|-|-|-|
|1|Перевірено логіку розподілу рядків за 5 групами.|Скорочено тексти обґрунтувань для більшої лаконічності|Відхилено пропозицію винести деякі рядки в окрему 6-ту групу, щоб не ускладнювати модель.|
|2|Перевірено правильність відповіді|Тексти відповідей адаптовано під фактичні дані мого логу.|Нічого не відхилено, відповіді повністю підійшли.|
|3|Перевірено відповідність висновків вимогам методички та обсягу.|Змінені формулювання висновків, додавши конкретний рядок з виводу смд.|Відхилені загальні фрази про моделі, оскільки висновки мають базуватися на власних спостереженнях|

### Підтвердження

Підтверджую, що всі наведені в цьому звіті виводи команд отримано мною особисто внаслідок фактичного виконання відповідних дій, а відомості цього розділу є повними та достовірними.

> Виводи `curl`, `dig` та інші артефакти не можуть бути згенеровані. Це стосується будь-якого рівня використання ШІ.

\---

## Примітки виконавця

*(необов'язковий розділ: що не спрацювало, які команди довелося змінити, які виникли труднощі)*

> 

