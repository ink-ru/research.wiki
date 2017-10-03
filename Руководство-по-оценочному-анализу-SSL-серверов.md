#### <span title="Version 2009o (8 May 2017)">Версия 2009o (8.03.2017)</span>
<span title="The Secure Sockets Layer (SSL) protocol is a standard for encrypted network communication.">Протокол SSL  (сокращение от англ. Secure Sockets Layer) является стандартом шифрования данных для передачи по каналам связи.</span> <span title="We feel that there is surprisingly little attention paid to how SSL is configured, given its widespread usage.">Мы считаем, что удивительно мало внимания уделяется тому, как настраивается протокол SSL, учитывая его широкое использование.</span> <span title="SSL is relatively easy to use, but it does have its traps.">SSL относительно прост, но в процессе его использования можно наткнуться на "подводные камни".</span> <span title="This guide aims to establish a straightforward assessment methodology, allowing administrators to assess SSL server configuration confidently without the need to become SSL experts.">Это руководство направлено на создание простой методологии оценки, позволяющей администраторам уверенно оценивать качество конфигурирования SSL сервера без необходимости быть экспертами SSL.</span>

## Методология
<span title="Our approach consists of four steps:">Наш подход заключается в выполнении следующих шагов:</span>

* <span title="We first look at a certificate to verify that it is valid and trusted.">Сначала проверяется сертификат, чтобы убедиться, что он действителен и имеет необходимый уровень доверия.</span>
* <span title="We inspect server configuration in three categories:">Мы проверяем три параметра конфигурации сервера:</span>
   + <span title="Protocol support">Поддержка протокола</span>
   + <span title="Key exchange support">Поддержка обмена ключами</span>
   + <span title="Cipher support">Поддержка шифрования</span>
* <span title="We combine the category scores into an overall score (expressed as a number between 0 and 100).">Мы объединяем оценки параметров сервера в общий балл (выраженный числом от 0 до 100).</span> <span title="A zero in any category will push the overall score to zero.">Ноль в любой категории дает нулевой общий балл.</span> <span title="Then, a letter grade is calculated, using the table below.">Затем вычисляется литеральная оценка, с использованием таблицы ниже.</span>
* <span title="We then apply a series of rules (documented in the Changes section) to handle some aspects of server configuration that cannot be expressed via numerical scoring.">Затем мы применяем ряд правил (описанных в разделе «Изменения») для обработки некоторых аспектов конфигурации сервера, которые не могут быть выражены в численном виде.</span> <span title="Most rules will reduce the grade (to A-, B, C, D, E, or F) if they encounter an unwanted feature.">Большинство правил уменьшают оценку на один пункт (до A-, B, C, D, E или F), если они выявляют негативное свойство.</span> <span title="Some rules will increase the grade (to A+), to reward exceptional configurations.">Некоторые правила могут повысить оценку на один пункт (например до A+), чтобы отметить экстраординарные конфигурации.</span>
* <span title="In certain situations we avoid the standard A-F grades if we think we've encountered a situation that's out of scope.">В определенных случаях мы избегаем стандартных оценок A-F, если мы думаем, что мы столкнулись с необычной ситуацией.</span> <span title="That's the case with the M grade (certificate name mismatch) and the T grade (site certificate is not trusted).">К таким таким случаям можно отнести оценку "M" (несоответствие имени сертификата) и оценку "T" (сертификат сайта не доверен).</span> <span title="When there is no certificate trust, the actual security grade doesn't matter because active network attackers can subvert connection security.">Когда нет доверия к сертификату, фактический уровень безопасности не имеет значения, так как хакеры могут взломать защиту такого соединения.</span>

#### <span title="Table 1. Letter grade translation">Таблица 1. Соответствие литеральных оценок</span>
| <span title="Numerical Score">Численный результат</span> | <span title="Grade">Грейд</span>  |
|---|---|
|оценка >= 80	|A|
|оценка >= 65	|B|
|оценка >= 50	|C|
|оценка >= 35	|D|
|оценка >= 20	|E|
|оценка < 20	|F|

<span title="Our methodology was initially designed to be simple and straightforward, but has, unfortunately, gotten more complicated over time.">Первоначально наша методология была простой и лаконичной, но, к сожалению, со временем усложнилась.</span> <span title="This document has not been fully updated to reflect the changes.">Этот документ не был полностью обновлен, чтобы отразить изменения.</span> <span title="In the next major version, we will start afresh, aiming to go back to the original simplicity.">В следующем релизе мы начнем разработку с нуля, чтобы вернуться к первоначальной простоте.</span>

### <span title="What This Guide Does Not Cover">Чего нет в  этом руководстве</span>

<!--
<span title="">Our immediate goal is to focus on those configuration problems whose presence can be determined remotely and without manual assessment.</span> <span title="">It is only a fully automated approach that makes it possible to perform a large-scale assessment of SSL configuration practices.</span> <span title="">Our aim is to scan all SSL servers on the public Internet.</span> <span title="">In focusing on automation, we have decided not to look for certain problems.</span> <span title="">We will list those problems in this guide, and hopefully find ways to enhance our automation to include them in a future version of this guide.</span> <span title="">Some of those problems are listed here:</span>
-->
Наша основная цель - сосредоточиться на тех проблемах безопасности, присутствие которых можно определить удаленно и без ручной оценки. Это полностью автоматизированный подход, позволяющий проводить крупномасштабную оценку конфигураций SSL. Наша цель - произвести сканирование всех SSL-серверов в общедоступном Интернете. Сфокусировавшись на автоматизации, мы решили не тратить силы на второстепенные проблемы. Мы перечислим эти проблемы в этом руководстве и, надеюсь, найдем способы улучшить нашу автоматизацию, чтобы включить их в будущую версию этого руководства. Некоторые из этих проблем перечислены здесь:

<!--
<span title="">**Certificate quality**</span> <span title="">Three certificate types are currently in use: domain-validated, organization-validated and extended-validation (EV) certificates.</span> <span title="">This guide requires a certificate to be correct, but does not go beyond this basic requirement.</span> <span title="">The domain-validated and organization-validated certificates are generally treated in the same way by the current generation of browser software, and thus offer similar assurance to users.</span> <span title="">EV certificates are treated significantly better and, generally, they are recommended for high-value web sites.</span> <span title="">Without a reliable way to determine the purpose of a web site, however, there is little that this guide can do to assess whether a certificate used on an arbitrary site is suitable for the purpose of the site.</span>
-->
**Качество сертификатов** В настоящее время используются три типа сертификатов: сертификаты, подтвержденные доменом, сертификаты с подтверждением организации и повышенной надежности (EV). Это руководство требует, чтобы сертификат был правильным, но не выходит за рамки этого основного требования. Сертификаты для домена и сертификаты для организации, обычно обрабатываются одинаково текущим поколением браузера и, таким образом, обеспечивают аналогичную гарантию для пользователей. Сертификаты EV обрабатываются значительно лучше, и, как правило, они рекомендуются для серьезных веб-сайтов. Однако, без надежного способа определения цели веб-сайта мало что может сделать это руководство для оценки соответствия сертификата, используемого на конкретном сайте, для его целей.

<!--
<span title="">**Session hijacking issues in web applications**</span> <span title="">There are several ways in which web applications can subvert SSL and make it less effective.</span> <span title="">For example, session cookies that are not marked as secure can be retrieved by a determined attacker, leading to session hijacking and thus application compromise.</span> <span title="">Such problems are not the fault of SSL, but they do affect its practical applications nevertheless.</span> <span title="">Detecting web application–specific problems is non-trivial to perform in an automated fashion, and this version of the guide does not attempt to do it.</span> <span title="">We leave this problem for the consideration in the future.</span> <span title="">In the meantime, to remove any doubt that might exist about the seriousness of the above-mentioned issues, we will state that any application that incorrectly implements session token propagation should be awarded a zero score.</span>
-->
**Проблемы с захватом сессии в веб-приложениях** Существует несколько способов, которыми веб-приложения могут дискредитировать SSL и сделать его менее эффективным. Например, cookie файлы сессий, которые не помечены как защищенные, могут быть получены определенным злоумышленником, что приведет к захвату сессии и, следовательно, к компрометации приложения. Такие проблемы не являются ошибкой SSL, но тем не менее они влияют на ее практическое применение. Обнаружение проблем, связанных с веб-приложениями, является нетривиальным для автоматического выполнения, и в этой версии мы не пытаемся это сделать. Мы оставляем эту проблему для рассмотрения в будущем. Тем временем, чтобы устранить любые сомнения, которые могут возникнуть в отношении серьезности вышеупомянутых проблем, мы укажем, что любому приложению, которое неправильно реализует распространение токена сессии, должен быть присвоен нулевой балл.

### <span title="What Should My Score Be?">Какой должна быть оценка?</span>

<!--
<span title="">We don’t know. In order to tell you whether you’ve configured your SSL server correctly, we would need to know what your site does.</span> <span title="">Because different web sites have different needs, it is not possible for us to choose any one configuration and say that it works for everyone.</span> <span title="">But we can do two things.</span> <span title="">First, we can give you some general configuration advice and tell you what you should never do.</span> <span title="">Second, we can give you some general guidance using examples of what other web sites do.</span> <span title="">If that’s what you are interested in, skip to the end of this document for more information.</span>
-->
Мы не знаем. Чтобы узнать, правильно ли настроен сервер SSL, нам нужно знать, что делает ваш сайт. Поскольку разные веб-сайты имеют разные потребности, мы не можем выбрать какую-либо одну конфигурацию и сказать, что она работает для всех. Но мы можем сделать две вещи. Во-первых, мы можем дать вам общий совет по настройке и рассказать вам, чего вы никогда не должны делать. Во-вторых, мы можем дать вам общее руководство, используя примеры того, что делают другие веб-сайты. Если это вас интересует, перейдите к концу этого документа для получения дополнительной информации.

### <span title="Is SSL Enough?">Достаточно ли SSL?</span>

<!--
<span title="">No.</span> <span title="">A non-trivial web site cannot be secure if it does not implement SSL, but SSL is not enough.</span> <span title="">SSL deals with only one aspect of security, and that is the security of the communication channel between a web site and its users.</span> <span title="">SSL does not and cannot address a number of possible security issues that may exist on a web site.</span> <span title="">View SSL as a foundation on which to build, but the foundation alone is not enough.</span>
-->
Нет. Нетривиальный веб-сайт не может быть защищен, если он не реализует SSL, но одного SSL недостаточно. SSL имеет только один аспект безопасности, и это безопасность канала связи между веб-сайтом и его пользователями. SSL не позволяет и не может решить ряд возможных проблем безопасности, которые могут существовать на веб-сайте. Рассматривайте SSL в качестве фундамента, но только одного фундамента недостаточно.

### <span title="">Слова благодарности</span>

<!--
<span title="">The first version of this guide was written by Ivan Ristic, and subsequently enhanced by the contributions from the following individuals, listed in alphabetical order: Christian Bockermann, Christian Folini, Robert Hansen, Ofer Shezaf and Colin Watson.</span>
-->
Первая версия этого руководства была написана Иваном Ристиком и впоследствии дополнена вкладами следующих лиц, перечисленных в алфавитном порядке: Кристиан Бокерманн, Кристиан Фолини, Роберт Хансен, Офер Шезаф и Колин Уотсон.

## <span title="Certificate Inspection">Проверка сертификатов</span>

<!--
<span title="">Server certificate is often the weakest point of an SSL server configuration.</span> <span title="">A certificate that is not trusted (i.e., is not ultimately signed by a well-known certificate authority) fails to prevent man-in-the-middle (MITM) attacks and renders SSL effectively useless.</span> <span title="">A certificate that is incorrect in some other way (e.g., a certificate that has expired) erodes trust and, in the long term, jeopardizes the security of the Internet as a whole.</span>
-->
Сертификат сервера часто является самой слабой точкой конфигурации SSL сервера. Сертификат, который не является доверенным (то есть, в конечном счете не подписан известным центром сертификации), не позволяет предотвратить атаки типа «человек-в-середине» (MITM) и делает SSL бесполезным. Сертификат, который стал некорректным каким-либо другим причинам (например, с истекшим сроком), подрывает доверие и в долгосрочной перспективе ставит под угрозу безопасность всего Интернета.

<span title="For these reasons, any of the following certificate issues immediately result in a zero score:">По этим причинам любая из следующих проблем немедленно приводит к нулевой оценке:</span>
<!--
* <span title="">Domain name mismatch</span>
* <span title="">Certificate not yet valid</span>
* <span title="">Certificate expired</span>
* <span title="">Use of a self-signed certificate</span>
* <span title="">Use of a certificate that is not trusted (unknown CA or some other validation error)</span>
* <span title="">Use of a revoked certificate</span>
* <span title="">Insecure certificate signature (MD2 or MD5)</span>
* <span title="">Insecure key</span> -->
* Несоответствие доменных имен
* Сертификат еще не действителен
* Истек срок действия сертификата
* Использование самоподписанного сертификата
* Использование сертификата, которому не доверяют (неизвестный CA или другая ошибка проверки)
* Использование отозванного сертификата
* Небезопасная подпись (метод шифрования) сертификата (MD2 или MD5)
* Небезопасный ключ

<!--
> <span title="Note">**Замечание**</span>
>
> <span title="">Some organizations create their own (private) CA certificates, a practice that is entirely legitimate, provided such CA certificates are distributed, in a safe manner (e.g., through the use of customized browsers) to all those who need it.</span> <span title="">Without the access to such certificates we may not be able to verify that a site we are inspecting has a trusted certificate, but we believe that such sites will be relatively rare.</span> <span title="">Such issues can be considered on a case-by-case basis.</span>
-->
> <span title="Note">**Замечание**</span>
>
> Некоторые организации создают свои собственные (частные) сертификаты CA, что является полностью законным, если такие сертификаты CA распространяются безопасным образом (например, с помощью настройки браузеров) всем тем, кто в этом нуждается. Без доступа к таким сертификатам мы не сможем проверить, что сайт, который мы проверяем, имеет доверенный сертификат, но мы думаем, что такие сайты будут относительно редкими. Такие случаи можно рассматривать индивидуально.

## <span title="Scoring">Оценивание</span>

<!--
<span title="">SSL is a complex hybrid protocol with support for many features across several phases of operation.</span> <span title="">To account for the complexity, we rate the configuration of an SSL server in three categories, as displayed in.</span> <span title="">We calculate the final score as a combination of the scores in the individual categories, as described in the “Methodology Overview” section.</span>
-->
SSL - это сложный гибридный протокол с поддержкой многих функций на нескольких этапах обработки. Чтобы учесть все аспекты, мы оцениваем конфигурацию SSL-сервера в трех категориях, как показано ниже. Мы вычисляем итоговый результат как комбинацию показателей в отдельных категориях, как описано выше в разделе «Методология».

#### <span title="Table 2. Criteria categories">Категории критериев оценивания</span>

|<span title="Category">Категория</span>	|<span title="Score">Оценка</span>	|
|---|---|
|<span title="Protocol support">Поддержка протокола</span>	|30%|
|<span title="Key exchange">Обмен ключами</span>	|30%|
|<span title="Cipher strength">Криптостойкость шифра</span>	|40%|

<span title="The sections that follow explain the rating system for each of the categories.">В следующих разделах объясняется система оценивания для каждой из категорий.</span>

### <span title="Protocol Support">Поддержка протоколов</span>

<!--
<span title="">First, we look at the protocols supported by an SSL server.</span> <span title="">For example, both SSL 2.0 and SSL 3.0 have known weaknesses.</span> <span title="">Because a server can support several protocols, we use the following algorithm to arrive to the final score:</span> -->
Сначала мы рассмотрим протоколы, поддерживаемые сервером SSL. Например, оба протокола SSL 2.0 и SSL 3.0 имеют известные слабые стороны. Поскольку сервер может поддерживать несколько протоколов, мы используем следующий алгоритм для получения окончательного результата:

1. <span title="Start with the score of the best protocol.">Начинаем с оценивания лучшего протокола</span>
2. <span title="Add the score of the worst protocol.">Производим оценку худшего протокола</span>
3. <span title="Divide the total by 2.">Получаем среднее арифметическое оценок</span>

#### <span title="Table 3. Protocol support rating guide">Оценка по используемым протоколам</span>

|<span title="Protocol">Протокол</span>	|<span title="Score">Оценка</span>|
|---|---|
|SSL 2.0	|0%|
|SSL 3.0	|80%|
|TLS 1.0	|90%|
|TLS 1.1	|95%|
|TLS 1.2	|100%|

### <span title="Key Exchange">Обмен ключами</span>

<!--
<span title="">The key exchange phase serves two functions.</span> <span title="">One is to perform authentication, allowing at least one party to verify the identity of the other party.</span> <span title="">The other is to ensure the safe generation and exchange of the secret keys that will be used during the remainder of the session.</span> <span title="">The weaknesses in the key exchange phase affect the session in two ways:</span>
-->
Фаза обмена ключами выполняет две функции. Одна из них - выполнить аутентификацию, позволяющую хотя бы одной стороне проверить личность другой стороны. Другая цель - обеспечить безопасное генерирование и обмен секретными ключами, которые будут использоваться в течение оставшейся части сеанса. Уязвимости на этапе обмена ключами влияют на сессию двумя способами:

<!--
* <span title="">Key exchange without authentication allows an active attacker to perform a MITM attack, gaining access to the complete communication channel.</span>
* <span title="">Most servers also rely on public cryptography for the key exchange.</span> <span title="">Thus, the stronger the server’s private key, the more difficult it is to break the key exchange phase.</span> <span title="">A weak key, or an exchange procedure that uses only a part of the key (the so-called exportable key exchanges), can result in a weak key exchange phase that makes the per-session secret keys easier to compromise.</span> <span title="">Some servers use key exchange mechanisms that do not depend on the private key (the key is still used for authentication).</span> <span title="">Two popular algorithms are the ephemeral Diffie-Hellman key exchange (DHE) and its Elliptic Crypto variation ECDHE.</span> <span title="">If a separate key exchange mechanism is used, the overall strength will depend on its strength and the strength of the private key.</span>
-->
* Обмен ключами без аутентификации позволяет активному злоумышленнику выполнить атаку MITM, получая доступ к полному каналу связи.
* Большинство серверов также полагаются на общедоступную криптографию для обмена ключами. Поэтому, чем сильнее секретный ключ сервера, тем труднее взломать соединение в фазе обмена ключами. Слабый ключ или процедура обмена, которая использует только часть ключа (так называемые экспортные обмены ключами), может привести к ослаблению защиты на этапе обмена ключами, что облегчит компрометацию секретных ключей сессии. На некоторых серверах используются механизмы обмена ключами, которые не зависят от частного ключа (ключ все еще используется для аутентификации). Двумя популярными алгоритмами являются эфемерный алгоритм обмена ключами Диффи-Хеллмана (DHE) и его эллиптическая криптографическая вариация ECDHE. Если используется отдельный механизм обмена ключами, общая стойкость будет зависеть от его стойкости механизма и самого закрытого ключа.

#### <span title="Table 4. Key exchange rating guide">Таблица 4. Оценивание безопасности процесса обмена ключами</span>

<!--
|<span title="Key exchange aspect">Аспект обмена ключами</span>	|<span title="Score">Оценка</span>|
|---|---|
|<span title="">Weak key (Debian OpenSSL flaw)</span>	|0%|
|<span title="">Anonymous key exchange (no authentication)</span>	|0%|
|<span title="">Key or DH parameter strength < 512 bits</span>	|20%|
|<span title="">Exportable key exchange (limited to 512 bits)</span>	|40%|
|<span title="">Key or DH parameter strength < 1024 bits (e.g., 512)</span>	|40%|
|<span title="">Key or DH parameter strength < 2048 bits (e.g., 1024)</span>	|80%|
|<span title="">Key or DH parameter strength < 4096 bits (e.g., 2048)</span>	|90%|
|<span title="">Key or DH parameter strength >= 4096 bits (e.g., 4096)</span>	|100%|-->

|<span title="Key exchange aspect">Аспект обмена ключами</span>	|<span title="Score">Оценка</span>|
|---|---|
|Слабый ключ (уязвимый Debian OpenSSL)	|0%|
|Анонимный обмен ключами (без аутентификации)	|0%|
|Сила ключа или DH параметра <512 бит	|20%|
|Экспортируемый обмен ключами (ограниченный до 512 бит)	|40%|
|Сила ключа или DH параметра <1024 бит (например, 512)	|40%|
|Сила ключа или DH параметра <2048 бит (например, 1024)	|80%|
|Сила ключа или DH параметра <4096 бит (например, 2048)	|90%|
|Сила ключа или DH параметра > = 4096 бит (например, 4096)	|100%|

<!--
> <span title="Note">**Замечание**</span>
>
><span title="">For suites that rely on DHE or ECDHE key exchange, the strength of DH parameters is taken into account when determining the strength of the handshake as a whole.</span> <span title="">Many servers that support DHE use DH parameters that provide 1024 bits of security.</span> <span title="">On such servers, the strength of the key exchange will never go above 1024 bits, even if the private key is stronger (usually 2048 bits).</span> -->
> <span title="Note">**Замечание**</span>
>
> Для конфигураций, которые полагаются на обмен ключами DHE или ECDHE, сила DH параметров учитывается при определении защищенности фазы рукопожатия в целом. Многие серверы, поддерживающие DHE, используют параметры DH с 1024 битным ключом шифрования. На таких серверах защищенность фазы обмена ключами никогда не будет превышать 1024 бит, даже если закрытый ключ сильнее (обычно 2048 бит).

### <span title="Cipher Strength">Криптостойкость шифра</span>

<!--
<span title="">To break a communication session, an attacker can attempt to break the symmetric cipher used for the bulk of the communication.</span> <span title="">A stronger cipher allows for stronger encryption and thus increases the effort needed to break it.</span> <span title="">Because a server can support ciphers of varying strengths, we arrived at a scoring system that penalizes the use of weak ciphers.</span> <span title="">To calculate the score for this category, we follow this algorithm:</span>
-->
Чтобы взломать сеанс связи, злоумышленник может попытаться взломать симметричный шифр, используемый для большей части сообщения. Более стойкий шифр обеспечивает более защищенное шифрование и, следовательно, увеличивает необходимый для его взлома объем усилий. Поскольку сервер может поддерживать шифры различной стойкости, мы пришли к системе оценивания, которая снижает общую оценку за использование слабых шифров. Чтобы вычислить оценку для этой категории, мы следуем этому алгоритму:

1. <span title="Start with the score of the strongest cipher.">Сначала оцениваем самый стойкий шифр</span>
2. <span title="Add the score of the weakest cipher.">Добавляем оценку самого слабого шифра</span>
3. <span title="Divide the total by 2.">Получаем среднее арифметическое</span>

#### <span title="Table 5. Cipher strength rating guide">Таблица 5. Оценивание стойкости шифров</span>

|<span title="Cipher strength">Криптостойкость шифра</span>	|<span title="Score">Оценка</span>|
|---|---|
|0 бит (без шифрования)	|0%|
|< 128 бит (например, 40, 56)	|20%|
|< 256 бит (например, 128, 168)	|80%|
|>= 256 бит (например, 256)	|100%|

## <span title="SSL Configuration Advice">Совет по настройке SSL</span>
<!--
<span title="">The configuration advice from the original document has been superseded by a standalone document with comprehensive coverage of this topic.</span> <span title="">You can download the SSL/TLS Deployment Best Practices document from the SSL Labs web site.</span>
-->
Совет по конфигурации из оригинального документа был заменен отдельным документом с полным охватом этой темы. Вы можете загрузить документ "SSL/TLS Deployment Best Practices" с веб-сайта SSL Labs.

<!-- ## Changes

We are planning to release a completely new version of the rating guide in Q1 2017, building on what we have learned from the current version. In the meantime, we are making small revisions in order to react to the threats as they come and go.

### Changes in 2009c (7 February 2013)

Changes to the grading criteria:

* SSL 2.0 is not allowed (F).
* Insecure renegotiation is not allowed (F).
* Vulnerability to the BEAST attack caps the grade at B.
* Vulnerability to the CRIME attack caps the grade at B.
* The test results no longer show the numerical score (0-100) because we have realized that the letter grade (A-F) is more useful. In addition, we've taken the opportunity to remove the old configuration advice, directing the readers to our SSL/TLS Deployment Best Practices document instead.

### Changes in 2009d (9 September 2013)

* No longer require server-side mitigation for the BEAST attack.

### Changes in 2009e (21 January 2014)

* Support for TLS 1.2 is now required to get the A grade. Without, the grade is capped a B.
* If vulnerable to the Heartbleed attack, it will be given F.
* If vulnerable to the OpenSSL CVE-2014-0224 vulnerability, it will be given F.
* Keys below 2048 bits (e.g., 1024) are now considered weak, and the grade capped at B.
* Keys under 1024 bits are now considered insecure (F).
* This version introduces warnings as part of rating criteria. In most cases, warnings are about issues that do not yet affect the grade, but likely will in the future. Server administrators are advised to correct the warnings as soon as possible.
* Warning: RC4 is used with TLS 1.1 or newer protocol. Because RC4 is weak, the only reason to use it is to mitigate the BEAST attack. For some, BEAST is still a threat. Because TLS 1.1 and newer are not vulnerable to BEAST, there is no reason to use RC4 with them.
* Warning: No support for Forward Security.
* Warning: Secure renegotiation is not supported.
* New grade A- is introduced for servers with generally good configuration that have one or more warnings.
* New grade A+ is introduced for servers with exceptional configurations. At the moment, this grade is awarded to servers with good configuration, no warnings, and HTTP Strict Transport Security support with a max-age of at least 6 months.
* MD5 certificate signatures are now considered insecure (F).
* Clarified that insecure certificate signatures affect the certificate score. This has always been the case for MD2.
* Clarified that the strength of DHE and ECDHE parameters affects key exchange scoring. This has always been the case, but previous revisions of the text were not clear about it.

### Changes in 2009f (4 September 2014)

* Don’t award A+ to servers that use SHA1 certificates.

### Changes in 2009g (15 October 2014)

* Cap to C if vulnerable to POODLE.
* Note: POODLE TLS is treated as a patchable and exploitable vulnerability, which means it gets an F.

### Changes in 2009h (30 October 2014)

* Don’t award A+ to servers that don’t support TLS_FALLBACK_SCSV.
* Cap to B if SSL 3 is supported.

### Changes in 2009i (8 December 2014)

* Cap to B if RC4 is supported.
* Cap to B if the chain is incomplete.
* Fail servers that have SSL3 as their best protocol.
* If using insecure DH parameters (less than 1024 bits) grade will be set to F.
* If using export suites grade will be set to F.

### Changes in 2009j (20 May 2015)

* Cap to B if using weak DH parameters (less than 2048 bits).
* Increase CRIME penalty to C (was B).
* Cap to C if RC4 is used with TLS 1.1+.
* Cap to C if not supporting TLS 1.2.

### Changes in 2009k (14 October 2015)

* Fail servers that support only RC4 suites.

### Changes in 2009l (4 March 2016)

* Detect when RSA exponent 1 is used. This is insecure and gets an F.
* Hosts that have HPKP issues can't have A+.
* Added DROWN testing. Vulnerable servers get an F.

### Changes in 2009m (6 June 2016)

* If vulnerable to CVE-2016-2107 (Padding oracle in AES-NI CBC MAC check) it will be given F.

### Changes in 2009n (19 January 2017 - 3 April 2017)

* With this revision we introduced an early warning system about grade changes. We list two dates; one when we started warning about the new grade and (to be added later), when the new grading becomes effective.
* Introduce a penalty (C) for using 3DES (and other ciphers with block sizes of 64 bits) with TLS 1.1+. (Note: For a period of time this document incorrectly stated that the penalty applies only to TLS 1.2. Sorry.)
* SHA1 certificates are now longer trusted (T).
* Introduce an explicit penalty for using cipher suites weaker than 112 bits. This was necessary to address a flaw in the algorithm that didn't sufficiently penalize these weak suites.
* Moved this document to the SSL Labs wiki on GitHub.

### Changes in 2009o (8 May 2017)

* If vulnerable to the Ticketbleed (CVE-2016-9244), it will be given F.
* WoSign/StartCom certificates distrusted, will get 'T' grade.
-->

## <span title="About SSL">О SSL</span>

<!--
<span title="">The Secure Sockets Layer (SSL) protocol is a standard for encrypted network communication.</span> <span title="">It was conceived at Netscape in 1994; version 2.0 was the first public release.</span> <span title="">SSL was later upgraded to 3.0, and, with further minor improvements, standardized under the name TLS (Transport Layer Security).</span> <span title="">TLS v1.2, the most recent version, is defined by RFC 5246.</span>
-->
Протокол Secure Sockets Layer (SSL) является стандартом для шифрованной сетевой связи. Он был придуман в Netscape в 1994 году; Версия 2.0 была первой публичной версией. SSL позднее был обновлен до версии 3.0 и с последующими незначительными улучшениями был стандартизирован под именем TLS (Transport Layer Security). TLS v1.2, самая последняя версия, определяется спецификацией RFC 5246.

## <span title="About SSL Labs">О SSL Labs</span>

<!--
<span title="">SSL Labs is Qualys’s research effort to understand SSL/TLS and PKI as well as to provide tools and documentation to assist with assessment and configuration.</span> <span title="">Since 2009, when SSL Labs was launched, hundreds of thousands of assessments have been performed using the free online assessment tool.</span> <span title="">Other projects run by SSL Labs include periodic Internet-wide surveys of SSL configuration and SSL Pulse, a monthly scan of about 170,000 most popular SSL-enabled web sites in the world.</span> -->
SSL Labs - это исследовательское направление компании Qualys целью которого является изучение SSL/TLS и PKI, а также разработка инструментов и документации для их оценки и настройки. С 2009 года, когда была запущен SSL Labs, сотни тысяч оценок были выполнены с использованием бесплатного онлайн-инструмента. Другие проекты, выполняемые SSL Labs, включают периодические интернет-опросы  по тематике SSL и SSL Pulse, ежемесячное сканирование около 170 000 наиболее популярных в мире сайтов с поддержкой SSL.

## <span title="About Qualys">О компании Qualys</span>

<!--
<span title="">Qualys, Inc. (NASDAQ: QLYS) is a pioneer and leading provider of cloud-based security and compliance solutions with over 9,300 customers in more than 100 countries, including a majority of each of the Forbes Global 100 and Fortune 100.</span> <span title="">The Qualys Cloud Platform and integrated suite of solutions help organizations simplify security operations and lower the cost of compliance by delivering critical security intelligence on demand and automating the full spectrum of auditing, compliance and protection for IT systems and web applications.</span> <span title="">Founded in 1999, Qualys has established strategic partnerships with leading managed service providers and consulting organizations including Accenture, BT, Cognizant Technology Solutions, Deutsche Telekom, Fujitsu, HCL, HP Enterprise, IBM, Infosys, NTT, Optiv, SecureWorks, Tata Communications, Verizon and Wipro.</span> <span title="">The company is also a founding member of the Cloud Security Alliance (CSA).</span> <span title="">For more information, please visit [www.qualys.com](http://www.qualys.com/).</span> -->
Qualys, Inc. (NASDAQ: QLYS) является пионером и ведущим поставщиком решений для обеспечения безопасности на основе облачных вычислений с более чем 9300 клиентами в более чем 100 странах, включая большую часть компаний из Forbes Global 100 и Fortune 100. Платформа Qualys Cloud и интегрированный пакет решений помогают организациям упростить операции безопасности и снизить затраты на соблюдение требований, предоставляя критически важную информацию по безопасности по запросу и автоматизируя полный спектр аудита, соответствия и защиты IT-систем и веб-приложений. Компания Qualys, основанная в 1999 году, установила стратегические партнерские отношения с ведущими поставщиками услуг и консалтинговыми организациями, включая Accenture, BT, Cognizant Technology Solutions, Deutsche Telekom, Fujitsu, HCL, HP Enterprise, IBM, Infosys, NTT, Optiv, SecureWorks, Tata Communications, Verizon и Wipro. Компания также является одним из основателей Cloud Security Alliance (CSA). Для получения дополнительной информации посетите сайт [www.qualys.com](http://www.qualys.com/).

<span title="Qualys, the Qualys logo and QualysGuard are proprietary trademarks of Qualys, Inc.">Qualys, логотип Qualys и QualysGuard являются торговыми марками Qualys, Inc.</span> <span title="All other products or names may be trademarks of their respective companies.">Все остальные продукты или названия могут быть товарными знаками соответствующих компаний.</span>

## См. также
* [[Рекомендации по внедрению SSL и TLS]]

## Источники
Оригинал этой статьи на английском языке можно найти [тут](https://github.com/ssllabs/research/wiki/SSL-Server-Rating-Guide)
***
