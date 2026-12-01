# Telnet vs SSH

> [!NOTE]
> مرجع سريع لإدارة أجهزة Cisco IOS/IOS XE عن بُعد، مع مقارنة Telnet وSSH وأوامر الإعداد والتحقق وإدارة الجلسات. تختلف بعض الأوامر حسب طراز الجهاز وإصدار النظام؛ راجع توثيق منصتك قبل تطبيقها.

## مقارنة سريعة

| الخاصية             | Telnet                                                        | SSH                                                         |
| ------------------- | ------------------------------------------------------------- | ----------------------------------------------------------- |
| المنفذ الافتراضي    | TCP/23                                                        | TCP/22                                                      |
| التشفير             | لا يشفّر الجلسة؛ بيانات الدخول والأوامر تمر دون حماية تشفيرية | يشفّر الاتصال ويحمي بيانات الدخول والأوامر أثناء النقل      |
| الاستخدام           | مختبر معزول أو أجهزة قديمة عند الضرورة                        | الخيار المعتاد للإدارة عن بُعد                              |
| إعداد Cisco المعتاد | VTY مع `login` أو `login local` والسماح بنقل Telnet           | اسم جهاز واسم نطاق ومفاتيح RSA، ثم مصادقة VTY والسماح بـSSH |

> [!WARNING] قاعدة عملية
> لا تستخدم Telnet على شبكة غير موثوقة. في الإعدادات الإدارية، اسمح بـSSH فقط على خطوط VTY، وقيّد مصادر الاتصال بقائمة تحكم وصول مناسبة عند الحاجة.

## مصطلحات Cisco IOS

- **User EXEC (`>`):** وضع المستخدم الأساسي.
- **Privileged EXEC (`#`):** وضع الأوامر الإدارية؛ ادخله بـ`enable`.
- **Global Configuration (`(config)#`):** إعداد الجهاز؛ ادخله بـ`configure terminal`.
- **VTY (Virtual Teletype):** خطوط جلسات الوصول البعيد. عدد الخطوط وأرقامها يختلف حسب الجهاز؛ `0 4` مثال شائع وليس قاعدة عامة.
- **`login`:** يطلب كلمة المرور المعرفة على خط VTY.
- **`login local`:** يستخدم حسابات `username` المحلية على الجهاز.

## Telnet على Cisco IOS — مختبر فقط

### إعداد كلمة مرور لخط VTY

```text
Router> enable
Router# configure terminal
Router(config)# line vty 0 4
Router(config-line)# password <كلمة-مرور-قوية>
Router(config-line)# login
Router(config-line)# transport input telnet
Router(config-line)# end
```

هذا مثال تعليمي قديم وبسيط. كلمة مرور VTY مشتركة بين الخطوط، وTelnet لا يحميها أثناء النقل؛ لا تستخدم هذا الإعداد على شبكة حقيقية غير معزولة.

### إعداد حساب محلي (ينطبق على Telnet أو SSH)

```text
Router(config)# username <اسم-المستخدم> privilege 15 secret <كلمة-مرور-قوية>
Router(config)# line vty 0 4
Router(config-line)# login local
```

`secret` هنا خاص بحساب المستخدم المحلي. لا تكتب `secret` بدل `password` داخل إعداد VTY؛ هذان أمران في سياقين مختلفين. استخدم كلمات مرور فريدة وقوية، ولا تضع كلمات مرور فعلية في ملاحظات أو مستودعات عامة. قيمة `privilege 15` تمنح الحساب أعلى مستوى صلاحية في IOS؛ استخدم صلاحيات أقل أو AAA وفق الحاجة في بيئة فعلية.

لتأمين وضع Privileged EXEC، استخدم `enable secret`:

```text
Router(config)# enable secret <كلمة-مرور-قوية>
```

### الاتصال عبر Telnet

من جهاز Cisco:

```text
Router# telnet <عنوان-IP>
```

من نظام تشغيل يدعم عميل Telnet:

```text
telnet <عنوان-IP>
```

## SSH على Cisco IOS/IOS XE

### المتطلبات

1. ضبط اسم الجهاز واسم النطاق.
2. إنشاء مفتاح RSA؛ الحجم المدعوم يعتمد على المنصة. استخدم 2048 بت على الأقل إذا كان مدعومًا، واتبع سياسة الجهاز إن كانت أشد.
3. إنشاء حساب محلي أو إعداد AAA.
4. تفعيل SSHv2 وتقييد خطوط VTY إلى SSH.

### مثال إعداد SSHv2 بحساب محلي

نفّذ من اتصال Console أو وصول إداري موثوق حتى تتأكد من نجاح SSH قبل إنهاء جلستك الحالية. استبدل القيم بين الأقواس بقيمك، ولا تحفظ كلمة المرور الحقيقية في المستودع.

```text
Router> enable
Router# configure terminal
Router(config)# hostname R2
R2(config)# ip domain name example.com
R2(config)# username <اسم-المستخدم> privilege 15 secret <كلمة-مرور-قوية>
R2(config)# crypto key generate rsa modulus 2048
R2(config)# ip ssh version 2
R2(config)# line vty 0 4
R2(config-line)# login local
R2(config-line)# transport input ssh
R2(config-line)# end
```

قد يختلف شكل أمر إنشاء المفتاح أو يُطلب حجم المفتاح تفاعليًا حسب إصدار IOS/IOS XE. إذا رفض الجهاز صيغة الأمر، استخدم الصيغة المحددة في دليل الطراز والإصدار. اضبط جميع خطوط VTY الموجودة على جهازك؛ قد تكون مثلًا `0 15` بدلًا من `0 4`.

### الاتصال عبر SSH

من جهاز Cisco:

```text
R1# ssh -l <اسم-المستخدم> <عنوان-IP>
```

من Linux أو macOS أو Windows مع OpenSSH:

```text
ssh <اسم-المستخدم>@<عنوان-IP>
```

### التحقق من الإعداد

```text
Router# show ip ssh
Router# show crypto key mypubkey rsa
Router# show running-config | section line vty
Router# show users
```

تحقق من أن SSH يعمل بإصدار 2، وأن إعداد VTY يسمح بـSSH فقط، ثم اختبر الدخول من جهاز الإدارة قبل إغلاق جلسة الـConsole. توفر الأوامر وخياراتها قد تختلف باختلاف المنصة.

## إدارة الجلسات

### الجلسات الصادرة من جهازي (العميل)

- `show sessions` — يعرض اتصالات Telnet/SSH الصادرة المفتوحة من الجهاز الحالي.
- `Ctrl+Shift+6` ثم `x` — يعلّق بعض جلسات IOS مؤقتًا ويعيدك إلى موجه الجهاز المحلي؛ قد تحتاج إلى إرسال تسلسل الهروب بحسب برنامج الطرفية.
- `resume <رقم-الجلسة>` — يستأنف جلسة معلّقة. اعرف رقمها أولًا من `show sessions`.
- `disconnect <رقم-الجلسة>` — ينهي اتصالًا صادرًا من الجهاز الحالي. يمكن أن تختلف الصيغة المتاحة حسب الإصدار.

### الجلسات الواردة إلى الجهاز (المضيف)

- `show users` — يعرض المستخدمين والخطوط المتصلين بالجهاز.
- `clear line <رقم-الخط>` — ينهي الاتصال على خط محدد؛ استخدم رقم الخط الظاهر في مخرجات الجهاز، وتأكد من أنك لا تقطع وصولك الإداري.
- `exit` — ينهي الجلسة من داخل الجهاز البعيد.

> [!NOTE] لا تخلط بين الأمرين
> `show sessions` يعرض عادةً الاتصالات التي بدأها جهازك إلى أجهزة أخرى. أما `show users` فيعرض الجلسات الداخلة إلى الجهاز الذي تنفّذ الأمر عليه.

## نقاط يجب الانتباه لها

- `password` على VTY و`secret` لحساب `username` ليسا صيغة واحدة؛ استخدم كل أمر في موضعه كما في الأمثلة.
- `enable secret <كلمة-مرور>` هو الخيار المعتاد لتأمين دخول Privileged EXEC. لا تخلطه بكلمة مرور VTY أو كلمة مرور المستخدم.
- الأمر `enable password` أقدم وأضعف من `enable secret`؛ تجنبه في إعداد جديد.
- اسم النطاق لا يُشتق منه المفتاح الخاص والعام حرفيًا. يهيئ IOS هوية المفتاح، ثم تُنشأ مفاتيح RSA محليًا؛ لا تشارك المفتاح الخاص.
- `line vty 0 4` و`line vty 0 15` أمثلة لنطاقات تختلف باختلاف الجهاز. افحص إعدادات الجهاز الفعلية.
- لا تعتمد على `service password-encryption` لحماية كلمات المرور على الشبكة؛ فهو ليس بديلًا عن تشفير اتصال الإدارة باستخدام SSH.

## قائمة مراجعة سريعة

- [ ] أستخدم SSHv2 بدل Telnet.
- [ ] خطوط VTY تسمح بـSSH فقط: `transport input ssh`.
- [ ] أستخدم حسابًا محليًا بـ`secret` أو AAA.
- [ ] أتحقق من عدد خطوط VTY وأطبق الإعداد عليها كلها.
- [ ] أقيّد الوصول الإداري إلى عناوين/شبكة الإدارة عند الحاجة.
- [ ] أختبر SSH قبل إنهاء جلسة Console أو الجلسة الحالية.
- [ ] لا أرفع كلمات مرور أو مفاتيح خاصة أو بيانات اعتماد إلى GitHub.

## مصادر رسمية

- [Cisco: Configure SSH on Routers](https://www.cisco.com/c/en/us/support/docs/security-vpn/secure-shell-ssh/4145-ssh.html)
- [Cisco IOS XE: Using the CLI — SSH and Telnet](https://www.cisco.com/c/en/us/td/docs/routers/secure-routers/sec-8200-series/software-config-guide/secure-8200-series-scg/using_cli.pdf)
- [Cisco: Configure Telnet Password on a Router](https://www.cisco.com/c/en/us/support/docs/ios-nx-os-software/ios-software-releases-121-mainline/46960-config-telnet.html)
- [Cisco: Harden IOS Devices](https://www.cisco.com/c/en/us/support/docs/ip/access-lists/13608-21.html)


