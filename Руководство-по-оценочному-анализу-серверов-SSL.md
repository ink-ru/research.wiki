# Введение
<span title="The Secure Sockets Layer (SSL) protocol is a standard for encrypted network communication.">Протокол SSL  (сокращение от англ. Secure Sockets Layer) является стандартом шифрования данных для передачи по каналам связи.</span> <span title="We feel that there is surprisingly little attention paid to how SSL is configured, given its widespread usage.">Мы считаем, что удивительно мало внимания уделяется тому, как настраивается протокол SSL, учитывая его широкое использование.</span> <span title="SSL is relatively easy to use, but it does have its traps.">SSL относительно прост, но в процессе его использования можно наткнуться на "подводные камни".</span> <span title="This guide aims to establish a straightforward assessment methodology, allowing administrators to assess SSL server configuration confidently without the need to become SSL experts.">Это руководство направлено на создание простой методологии оценки, позволяющей администраторам уверенно оценивать качество конфигурирования SSL сервера без необходимости быть экспертами SSL.</span>

# Методология
<span title="Our approach consists of four steps:">Наш подход заключается в выполнении следующих шагов:</span>

* <span title="">We first look at a certificate to verify that it is valid and trusted.</span>
* <span title="">We inspect server configuration in three categories:</span>
** <span title="">Protocol support</span>
** <span title="">Key exchange support</span>
** <span title="">Cipher support</span>
* <span title="">We combine the category scores into an overall score (expressed as a number between 0 and 100). A zero in any category will push the overall score to zero. Then, a letter grade is calculated, using the table below.</span>
* <span title="">We then apply a series of rules (documented in the Changes section) to handle some aspects of server configuration that cannot be expressed via numerical scoring. Most rules will reduce the grade (to A-, B, C, D, E, or F) if they encounter an unwanted feature. Some rules will increase the grade (to A+), to reward exceptional configurations.</span>
* <span title="">In certain situations we avoid the standard A-F grades if we think we've encountered a situation that's out of scope. That's the case with the M grade (certificate name mismatch) and the T grade (site certificate is not trusted). When there is no certificate trust, the actual security grade doesn't matter because active network attackers can subvert connection security.</span>

#### <span title="">Table 1. Letter grade translation</span>
| <span title="">Numerical Score</span> | <span title="">Grade</span>  |
|---|---|
|score >= 80	|A|
|score >= 65	|B|
|score >= 50	|C|
|score >= 35	|D|
|score >= 20	|E|
|score < 20	|F|

<span title="">Our methodology was initially designed to be simple and straightforward, but has, unfortunately, gotten more complicated over time. This document has not been fully updated to reflect the changes. In the next major version, we will start afresh, aiming to go back to the original simplicity.</span>


***
***



# См. также
* [[Рекомендации по внедрению SSL и TLS]]

# Источники
Оригинал этой статьи на английском языке можно найти [тут](https://github.com/ssllabs/research/wiki/SSL-Server-Rating-Guide)
***
