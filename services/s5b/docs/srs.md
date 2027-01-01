---
team: S5B      # filled in by the course staff
doc: srs
version: "1.0"      # 1.0 is the Phase 3 document; every later change raises it (section 11)
---

# Software Requirements Specification — S5B Reviews, Media & Trust

<!--
How to fill in this file
- Each section names the part of the Phase 3 document that moves into it. Move that content together with the fixes your coach asked for.
- Keep every Phase 3 ID unchanged: US-01, FR-01.2, NFR-01.1, AS-01, DE-01, OQ-01. To point to another team's item, put its team code first: S4:FR-01.2, S2:N-03.
- Keep the numbered section headings (##) and the table header rows exactly as they are; `python scripts/se.py check` and CI check them. The content can be in Persian or English.
- The Phase 3 member list, meeting reports, contribution table and AI statement do not go into this file.
- Writing rules for IDs, tables and diagrams: docs/guides/writing.md.
- Comments like this one are not shown on GitHub. You can keep them or delete them.
-->

## 1. Introduction

### 1.1 Purpose

This service is responsible for storing multimedia, storing ratings and reviews, viewing ratings and reviews, receiving damage reports from end-users,
notifying the corresponding services when damage reports arrive, reporting average ratings to some services, displaying reviews and ratings, and verifying reviews.

### 1.2 Service boundary


| Part | Items |
| --- | --- |
| We own | [View details](#we-own) |
| We do not own (with the owning service) | [View details](#we-do-not-own) |
| We provide to others | [View details](#we-provide-to-others) |

#### We own

| Row | Data | Description |
| --- | --- | --- |
| 1 | Uploaded media | Photo, audio, and panorama files that users upload in various services. |
| 2 | Media processing and storage | Secure upload of files, their storage, generation of different versions of media, and management of the background processing workflow. |
| 3 | Media processing status | Recording the processing status of files, retrying failed jobs, and moving repeatedly failed jobs to a separate queue. |
| 4 | Media privacy information | Extracting the time and location of photo capture and removing this information from the public version of the file before publication. |
| 5 | Media duplicate information | Identifying duplicate photos uploaded to the system. |
| 6 | User comments | Recording and maintaining user comments about places, routes, and experiences they have attended. |
| 7 | Comment verification status | Identifying comments with attendance credibility and displaying verified comments separately from other comments. |
| 8 | Place ratings | Calculating and maintaining place ratings in a fair manner, especially for places with few comments. |
| 9 | Trust and fraud detection information | Identifying suspicious patterns such as sudden surges of comments and suspicious account activity. |
| 10 | Content moderation | Applying automated moderation rules, managing suspicious cases, referring to a human arbitration queue, and determining the display or hiding status of content. |
| 11 | Organizers | Evaluating and maintaining credibility information of event organizers for provision to the events service. |
| 12 | Verified place features | Information that users record and verify about place features, such as wheelchair accessibility. |
| 13 | User damage reports | Receiving and managing user reports about damage to historical monuments and sending them to the monument owner service. |

#### We do not own

| Row | Data or capability | Owning service |
| --- | --- | --- |
| 1 | Core place information, unique place identifiers, and their geographic information | Facilities and Transportation (base service) |
| 2 | Information on roads, accommodations, and travel time between places | Facilities and Transportation (base service) |
| 3 | Information on trips, itinerary stops, and confirmation of travelers' presence at stops | S2 — Group Trip Planner |
| 4 | Information on events, programs, participant registration, and confirmation of their attendance | S3 — Events and Experiences |
| 5 | Identity information and verified role of event organizers | S3 — Events and Experiences |
| 6 | Information on traversed routes, GPX files, and user traversal records | S4 — Nature Tourism, Status, and Safety |
| 7 | Information on safety programs, status announcements, and warnings for routes and places | S4 — Nature Tourism, Status, and Safety |
| 8 | Core information on historical monuments, monument records, and their official status | S7 — Heritage and History |
| 9 | Information on historical names, historical periods, and their relationship to places | S7 — Heritage and History |
| 10 | Information on historical documents, including source, date, and usage rights status of historical documents and images | S7 — Heritage and History |
| 11 | Content of travelogues, role-based narratives, and user memories | S8 — Narratives and Virtual Tours |
| 12 | Structure of virtual tour scenes, relationships between scenes, and conversion of panoramas into multilevel tiles specifically for tour display | S8 — Narratives and Virtual Tours |

#### We provide to others

| Row | Provided data or capability | Receiving service |
| --- | --- | --- |
| 1 | Capability for secure upload, processing, and storage of users' photos, audio files, and panoramas, and access to processed media | All services in the system |
| 2 | Calculated place ratings based on user comments | S1 — Atlas and Search |
| 3 | Calculated place ratings for use in trip planning | S2 — Group Trip Planner |
| 4 | Organizer credibility information for reviewing and evaluating programs | S3 — Events and Experiences |
| 5 | User reports about damage to historical monuments, for reviewing and updating the status of monuments | S7 — Heritage and History |

### 1.3 Out of scope

<!-- From Phase 3: the out-of-scope (Won't) list. What your team deliberately does not build this term, one item per line, with the reason. -->

- …

### 1.4 Glossary



| اصطلاح | تعریف | مالک تعریف |
| ---: | ---: | ---: |
| رسانه (Media) | فایل‌های تصویری، صوتی و پانوراما که کاربران در سرویس‌های مختلف بارگذاری می‌کنند. | S5 |
| نظر (Review) | دیدگاه و تجربه‌ای که کاربر درباره یک مکان، مسیر یا برنامه پس از حضور واقعی در آن ثبت می‌کند. | S5 |
| مجوز نظر (Review Permit) | مجوزی امضاشده و یک‌بارمصرف که پس از تأیید حضور کاربر توسط سرویس مربوط صادر می‌شود و برای ثبت نظر ضروری است. | S2، S3، S4، S5 |
| اثبات حضور (Proof of Presence) | فرایند تأیید حضور واقعی کاربر در یک مکان، مسیر یا برنامه از طریق سرویس مالک اطلاعات حضور. | S2، S3، S4 |
| رسانه تکراری (Duplicate Media) | فایلی که محتوای آن با رسانه‌ای که قبلاً بارگذاری شده است یکسان یا تکراری تشخیص داده می‌شود. | S5 |
| امتیاز مکان (Place Rating) | امتیازی که بر اساس نظرهای تأییدشده کاربران برای یک مکان محاسبه می‌شود. | S5 |
| پالایش محتوا (Content Moderation) | فرایند شناسایی و مدیریت نظرها و رسانه‌های نامناسب، شامل بررسی خودکار و داوری انسانی. | S5 |
| داوری انسانی (Human Review) | بررسی موارد مشکوک توسط بازبین محتوا و تصمیم‌گیری درباره انتشار یا پنهان‌سازی آن‌ها. | S5 |
| نشانی امضاشده (Presigned URL) | نشانی موقتی و امن برای بارگذاری مستقیم فایل در فضای ذخیره‌سازی رسانه. | S5 |
| فراداده (Metadata) | اطلاعات مانند زمان ذخیره که داخل یک فایل می‌تواند پنهان شود | S5 |

### 1.5 References

<!-- The documents this specification relies on: the Phase 2 service description, the specifications of the services you depend on, and any other source you cite. -->

- …

## 2. Overall description

### 2.1 Background and need

<!-- From Phase 3: scenario, "background and need". The place of the service in the whole system, the problem it solves and who benefits from it. -->

### 2.2 Problem domain

<!-- From Phase 3: scenario, "problem domain". The roles that use the service, including other services that call it, followed by the main data, processes and limits. User stories use only the roles listed here. -->

| Role | Description |
| --- | --- |

### 2.3 Operational scenario

<!-- From Phase 3: scenario, "operational scenario". One real situation told as a short narrative: who the user is, what they want, what they do and what the result is. It shows at least one moment where the service gets data from, or gives data to, another service. Every important step appears in at least one user story. -->

### 2.4 Requirement sources

<!-- From Phase 3: information gathering. One row for the Phase 2 description, each case study and each interview. Name interviewees only as "User 1", "User 2". The Source field of each user story refers to a row of this table. -->

| Source | Type | Summary | Needs found |
| --- | --- | --- | --- |

## 3. User stories

| بخش | US-01: بارگذاری رسانه در سرویس‌های مختلف |
| ---: | ---: |
| **بازیگر** | کاربر عادی سامانه که می‌خواهد در یکی از سرویس‌های سامانه عکس، صدا یا تصویر پانوراما بارگذاری کند. |
| **هدف** | به‌عنوان یک کاربر، می‌خواهم رسانه مورد نظرم را از طریق سرویس‌های مختلف سامانه بارگذاری کنم تا بتوانم تجربه‌ها و اطلاعات خود را با دیگر کاربران به اشتراک بگذارم. |
| **سناریوی تعامل** | 1 - کاربر در یکی از سرویس‌های S4، S7 یا S8 گزینه بارگذاری رسانه را انتخاب می‌کند.<br>2 - سرویس مربوطه درخواست بارگذاری را به S5 ارسال می‌کند.<br>3 - S5 یک نشانی بارگذاری امن و امضاشده (Presigned URL) ایجاد می‌کند.<br>4 - نشانی در اختیار کاربر قرار می‌گیرد.<br>5 - کاربر فایل رسانه را مستقیماً در فضای ذخیره‌سازی بارگذاری می‌کند.<br>6 - S5 درخواست تکمیل بارگذاری را دریافت و پردازش رسانه را آغاز می‌کند.<br>3-الف. اگر ایجاد نشانی امن با خطا مواجه شود، S5 درخواست را ناموفق اعلام می‌کند.<br>5-الف. اگر بارگذاری فایل ناقص باشد یا فایل به فضای ذخیره‌سازی نرسد، رسانه به‌عنوان بارگذاری‌شده ثبت نمی‌شود. |
| **معیارهای پذیرش** | 1 - با فرض معتبر بودن درخواست بارگذاری، وقتی کاربر درخواست دریافت نشانی امن می‌دهد، آنگاه S5 باید نشانی معتبر و محدود به همان فایل را در اختیار او قرار دهد.<br>2 - با فرض در دسترس نبودن فضای ذخیره‌سازی، وقتی کاربر تلاش می‌کند فایل را بارگذاری کند، آنگاه سیستم باید خطای بارگذاری را گزارش کند و رسانه را به‌عنوان فایل کامل ثبت نکند. |
| **اولویت** | ضروری |
| **وابستگی‌ها** | S4، S7، S8 و فضای ذخیره‌سازی رسانه |
| **منبع** | مطالعه‌ی موردی اول : Google Maps ؛ گفت و گو با کاربر اول (گردشگر) : مورد سوم محور های گفت و گو |

| بخش | US-02: حذف اطلاعات حساس از تصاویر |
| ---: | ---: |
| **بازیگر** | کاربری که تصویر خود را در سامانه بارگذاری می‌کند. |
| **هدف** | به‌عنوان یک کاربر، می‌خواهم اطلاعات حساس مربوط به زمان و مکان ثبت تصویر پیش از انتشار از آن حذف شود تا حریم خصوصی من حفظ شود. |
| **سناریوی تعامل** | 1 - کاربر یک تصویر را بارگذاری می‌کند.<br>2 - S5 اطلاعات فراداده تصویر (Metadata) را استخراج می‌کند.<br>3 - اطلاعات مربوط به زمان و مکان ثبت تصویر شناسایی می‌شود.<br>4 - اطلاعات حساس از نسخه عمومی تصویر حذف می‌شود.<br>5 - تصویر پاک‌سازی‌شده برای انتشار آماده می‌شود.<br>3-الف. اگر اطلاعات فراداده قابل خواندن نباشد، سیستم نباید وجود اطلاعات حساس را تأییدشده فرض کند.<br>4-الف. اگر حذف اطلاعات حساس با خطا مواجه شود، نسخه پردازش‌نشده نباید به‌عنوان نسخه عمومی منتشر شود. |
| **معیارهای پذیرش** | 1 - با فرض بارگذاری تصویری دارای اطلاعات زمان و مکان، وقتی پردازش آن کامل می‌شود، آنگاه نسخه عمومی نباید حاوی این اطلاعات باشد.<br>2 - با فرض شکست عملیات پاک‌سازی، وقتی سیستم نتواند اطلاعات حساس را حذف کند، آنگاه تصویر نباید در وضعیت آماده انتشار قرار گیرد. |
| **اولویت** | ضروری |
| **وابستگی‌ها** | امکان بارگذاری تصویر (US-01) |
| **منبع** | مطالعه‌ی موردی اول : Google Maps ؛ گفت و گو با کاربر اول (گردشگر) : مورد چهارم محور های گفت و گو |

| بخش | US-03: شناسایی رسانه‌های تکراری |
| ---: | ---: |
| **بازیگر** | کاربر مشاهده‌کننده‌ی رسانه |
| **هدف** | به‌عنوان یک کاربر، می‌خواهم رسانه‌های تکراری شناسایی شوند تا از ذخیره و انتشار نسخه‌های تکراری غیرضروری جلوگیری شود. |
| **سناریوی تعامل** | 1 - کاربر یک رسانه جدید بارگذاری می‌کند.<br>2 - S5 مشخصات رسانه را بررسی می‌کند.<br>3 - رسانه با رسانه‌های قبلی مقایسه می‌شود.<br>4 - در صورت شناسایی تکراری بودن، نتیجه به سیستم اعلام می‌شود.<br>5 - در صورت جدید بودن، رسانه به روند پردازش ادامه می‌دهد.<br>3-الف. اگر عملیات بررسی تکراری بودن به دلیل خطای داخلی انجام نشود، سیستم باید وضعیت بررسی را ناموفق ثبت کند.<br>4-الف. اگر دو فایل مشابه باشند اما تکراری بودن آن‌ها قطعی نباشد، سیستم نباید بدون اطمینان کافی یکی را حذف کند. |
| **معیارهای پذیرش** | 1 - با فرض وجود رسانه‌ای با محتوای تکراری در سامانه، وقتی کاربر همان رسانه را بارگذاری می‌کند، آنگاه S5 باید تکراری بودن آن را شناسایی کند.<br>2 - با فرض ناموفق بودن فرایند تشخیص تکراری بودن، وقتی بررسی کامل نمی‌شود، آنگاه سیستم نباید رسانه جدید را به‌اشتباه به‌عنوان تکراری حذف کند. |
| **اولویت** | مهم |
| **وابستگی‌ها** | US-01 و مخزن رسانه‌ها |
| **منبع** | شرح پردازش رسانه در فاز دوم پروژه، نیازمند اعتبارسنجی فنی |

| بخش | US-04: دریافت مجوز معتبر برای ثبت نظر |
| ---: | ---: |
| **بازیگر** | سرویس‌های S2، S3 و S4 |
| **هدف** | به‌عنوان یکی از سرویس‌های تأییدکننده حضور کاربر، می‌خواهم پس از تأیید حضور او یک مجوز نظر امضاشده و یک‌بارمصرف صادر کنم تا فقط افراد دارای حضور تأییدشده بتوانند نظر ثبت کنند. |
| **سناریوی تعامل** | 1 - کاربر در یک مکان، مسیر یا برنامه حضور پیدا می‌کند.<br>2 - سرویس مربوطه حضور کاربر را تأیید می‌کند.<br>3 - سرویس مربوطه یک مجوز نظر امضاشده و یک‌بارمصرف صادر می‌کند.<br>4 - مجوز برای ثبت نظر در اختیار کاربر قرار می‌گیرد.<br>5 - کاربر مجوز را همراه درخواست ثبت نظر به S5 ارسال می‌کند.<br>6 - S5 اعتبار مجوز را بررسی می‌کند.<br>3-الف. اگر سرویس تأییدکننده نتواند حضور کاربر را تأیید کند، نباید مجوز نظر صادر شود.<br>6-الف. اگر مجوز نامعتبر، منقضی یا قبلاً استفاده‌شده باشد، S5 باید درخواست را رد کند. |
| **معیارهای پذیرش** | 1 - با فرض تأیید حضور کاربر توسط یکی از سرویس‌های S2، S3 یا S4، وقتی آن سرویس مجوز نظر صادر می‌کند، آنگاه مجوز باید امضاشده و یک‌بارمصرف باشد.<br>2 - با فرض نامعتبر یا استفاده‌شده بودن مجوز، وقتی کاربر درخواست ثبت نظر را ارسال می‌کند، آنگاه S5 باید درخواست را رد کند. |
| **اولویت** | ضروری |
| **وابستگی‌ها** | S2، S3 و S4 |
| **منبع** | مقایسه‌ی مطالعه‌ی موردی اول و دوم ؛ گفت و گو با طبیعت گرد : مورد سوم محورهای گفت و گو |

| بخش | US-05: ثبت و تأیید ویژگی‌های یک مکان |
| ---: | ---: |
| **بازیگر** | مسافر یا بازدیدکننده یک مکان |
| **هدف** | به‌عنوان بازدیدکننده یک مکان، می‌خواهم بتوانم ویژگی‌هایی مانند دسترسی با ویلچر را ثبت و تأیید کنم تا افراد دیگر بتوانند با اطلاعات دقیق‌تری برای بازدید تصمیم بگیرند. |
| **سناریوی تعامل** | 1 - کاربر صفحه یک مکان را باز می‌کند.<br>2 - ویژگی موردنظر را انتخاب می‌کند.<br>3 - اطلاعات ویژگی را ثبت می‌کند.<br>4 - در صورت نیاز، رسانه یا توضیح تکمیلی ارسال می‌کند.<br>5 - S5 اطلاعات را برای بررسی و تأیید ثبت می‌کند.<br>6 - ویژگی تأییدشده در اطلاعات مربوط به مکان قابل نمایش می‌شود.<br>3-الف. اگر ویژگی واردشده نامعتبر یا ناقص باشد، سیستم باید از ثبت آن جلوگیری کند.<br>5-الف. اگر اطلاعات نیازمند بررسی بیشتر باشد، نباید به‌عنوان ویژگی تأییدشده نمایش داده شود. |
| **معیارهای پذیرش** | 1 - با فرض وارد کردن اطلاعات معتبر درباره یک ویژگی، وقتی کاربر آن را ثبت می‌کند، آنگاه سیستم باید اطلاعات را برای بررسی و تأیید ذخیره کند.<br>2 - با فرض ناقص بودن اطلاعات، وقتی کاربر درخواست ثبت را ارسال می‌کند، آنگاه سیستم باید خطای مربوط را نمایش دهد و اطلاعات ناقص را تأییدشده تلقی نکند. |
| **اولویت** | مهم |
| **وابستگی‌ها** | S1 و در صورت بارگذاری رسانه: US-01 |
| **منبع** | بخش اثبات حضور در فاز دوم پروژه ، نیازمند بررسی با تیم‌های سرویس های صادر کننده مجوز |

| بخش | US-06: مشاهده امتیاز منصفانه مکان‌ها |
| ---: | ---: |
| **بازیگر** | مسافر یا گردشگر |
| **هدف** | به‌عنوان یک مسافر، می‌خواهم امتیاز مکان‌ها بر اساس نظرهای ثبت‌شده به‌صورت منصفانه محاسبه شود تا بتوانم برای انتخاب مقصد از اطلاعات قابل‌اعتماد استفاده کنم. |
| **سناریوی تعامل** | 1 - کاربران نظرهای خود را درباره مکان‌ها ثبت می‌کنند.<br>2 - S5 نظرهای معتبر را جمع‌آوری می‌کند.<br>3 - امتیاز مکان با در نظر گرفتن تعداد و کیفیت داده‌های موجود محاسبه می‌شود.<br>4 - S5 امتیاز به‌روز مکان را در اختیار S1 و S2 قرار می‌دهد.<br>5 - کاربران امتیاز مکان را در سرویس‌های مربوط مشاهده می‌کنند.<br>3-الف. اگر تعداد نظرهای یک مکان کم باشد، سیستم باید از روش محاسبه منصفانه‌ای مانند میانگین بیزی استفاده کند.<br>4-الف. اگر ارسال امتیاز به سرویس مقصد با خطا مواجه شود، نتیجه محاسبه نباید از بین برود و ارسال باید قابل تکرار باشد. |
| **معیارهای پذیرش** | 1 - با فرض وجود نظرهای معتبر برای یک مکان، وقتی امتیاز آن محاسبه می‌شود، آنگاه نتیجه باید در اختیار S1 و S2 قرار گیرد.<br>2 - با فرض کم بودن تعداد نظرهای یک مکان، وقتی امتیاز آن محاسبه می‌شود، آنگاه سیستم باید از روش محاسبه منصفانه استفاده کند و صرفاً میانگین ساده را مبنا قرار ندهد. |
| **اولویت** | ضروری |
| **وابستگی‌ها** | US-06، S1 و S2 |
| **منبع** | گفت و گو با گردشگر : مورد اول محور های گفت و گو |

| بخش | US-07: شناسایی الگوهای مشکوک در نظرها |
| ---: | ---: |
| **بازیگر** | مدیر سامانه |
| **هدف** | به‌عنوان مدیر سامانه، می‌خواهم الگوهای مشکوک مانند افزایش ناگهانی تعداد نظرها یا فعالیت غیرعادی حساب‌های تازه‌ساخته‌شده شناسایی شوند تا از کاهش اعتماد کاربران به اطلاعات سامانه جلوگیری کنم. |
| **سناریوی تعامل** | 1 - کاربران نظرهای خود را در سامانه ثبت می‌کنند.<br>2 - S5 الگوی ثبت نظرها را بررسی می‌کند.<br>3 - قواعد تشخیص رفتار مشکوک روی اطلاعات اعمال می‌شوند.<br>4 - موارد مشکوک شناسایی و علامت‌گذاری می‌شوند.<br>5 - موارد مشکوک برای بررسی بیشتر به صف داوری انسانی منتقل می‌شوند.<br>3-الف. اگر داده کافی برای تشخیص الگوی مشکوک وجود نداشته باشد، سیستم نباید بدون دلیل نظر را متقلبانه تشخیص دهد.<br>5-الف. اگر صف داوری انسانی در دسترس نباشد، موارد مشکوک باید برای بررسی بعدی نگهداری شوند. |
| **معیارهای پذیرش** | 1 - با فرض وجود افزایش غیرعادی و ناگهانی نظرها، وقتی قواعد تشخیص تقلب اجرا می‌شوند، آنگاه سیستم باید الگوی مشکوک را شناسایی و علامت‌گذاری کند.<br>2 - با فرض ناکافی بودن داده‌ها برای تشخیص تقلب، وقتی بررسی انجام می‌شود، آنگاه سیستم نباید صرفاً بر اساس داده ناکافی، نظر را متقلبانه اعلام کند. |
| **اولویت** | ضروری |
| **وابستگی‌ها** |  |
| **منبع** | مطالعه‌ی موردی دوم : Tripadvisor |

| بخش | US-08: حذف محتوای پنهان‌شده از سرویس‌های وابسته |
| ---: | ---: |
| **بازیگر** | سرویس‌های S1، S2، S3، S4، S7 و S8 که محتوای S5 را نمایش می‌دهند یا نمایه می‌کنند. |
| **هدف** | به‌عنوان یک سرویس نمایش‌دهنده محتوا، می‌خواهم هنگام پنهان شدن یک نظر یا رسانه از S5 مطلع شوم تا بتوانم آن محتوا را از بخش‌های مربوط حذف کنم و اطلاعات نامناسب همچنان در سامانه نمایش داده نشود. |
| **سناریوی تعامل** | 1 - یک نظر یا رسانه توسط S5 پنهان می‌شود.<br>2 - S5 سرویس‌هایی را که محتوا را نمایش داده یا نمایه کرده‌اند مشخص می‌کند.<br>3 - پیام تغییر وضعیت محتوا برای سرویس‌های وابسته ارسال می‌شود.<br>4 - سرویس‌های دریافت‌کننده، محتوای مربوط را از نمایش یا نمایه خود حذف می‌کنند.<br>5 - نتیجه عملیات به S5 گزارش می‌شود.<br>3-الف. اگر یکی از سرویس‌های وابسته در دسترس نباشد، S5 باید امکان ارسال مجدد پیام را فراهم کند.<br>4-الف. اگر حذف محتوا در یکی از سرویس‌های وابسته انجام نشود، آن سرویس باید برای پیگیری مجدد مشخص شود. |
| **معیارهای پذیرش** | 1 - با فرض پنهان شدن یک رسانه یا نظر، وقتی S5 پیام تغییر وضعیت را ارسال می‌کند، آنگاه سرویس‌های وابسته باید محتوای مربوط را از نمایش یا نمایه خود حذف کنند.<br>2 - با فرض در دسترس نبودن یکی از سرویس‌های وابسته، وقتی ارسال پیام ناموفق می‌شود، آنگاه S5 باید پیام را برای ارسال مجدد نگهداری کند. |
| **اولویت** | ضروری |
| **وابستگی‌ها** | US-10 |
| **منبع** | تعامل بین‌سرویسی و بخش پالایش محتوا در فاز دوم پروژه؛ نیازمند توافق با تیم‌های سرویس‌های وابسته. |

| بخش | US-09: ثبت و ارسال گزارش آسیب به آثار تاریخی |
| ---: | ---: |
| **بازیگر** | کاربری که هنگام بازدید از یک اثر تاریخی، آسیب یا خرابی‌ای را در آن مشاهده کرده است. |
| **هدف** | به‌عنوان یک بازدیدکننده، می‌خواهم بتوانم آسیب مشاهده‌شده به یک اثر تاریخی را گزارش کنم تا وضعیت آن اثر در سامانه به‌روزرسانی شود و اطلاعات آن برای سایر کاربران دقیق‌تر باشد. |
| **سناریوی تعامل** | 1 - کاربر صفحه مربوط به اثر تاریخی موردنظر را باز می‌کند.<br>2 - گزینه ثبت گزارش آسیب را انتخاب می‌کند.<br>3 - کاربر توضیحی درباره آسیب مشاهده‌شده وارد می‌کند.<br>4 - کاربر گزارش را ثبت می‌کند.<br>5 - سرویس S5 گزارش را دریافت و اطلاعات مربوط به اثر تاریخی را مشخص می‌کند.<br>6 - سرویس S5 گزارش آسیب را برای سرویس S7 ارسال می‌کند.<br>7 - سرویس S7 گزارش را دریافت می‌کند تا وضعیت اثر تاریخی را به‌روزرسانی کند.<br>4-الف. اگر اطلاعات ضروری گزارش وارد نشده باشد، S5 از ثبت گزارش جلوگیری می‌کند و از کاربر می‌خواهد اطلاعات ناقص را تکمیل کند.<br>6-الف. اگر سرویس S7 در دسترس نباشد، S5 گزارش را در صف ارسال مجدد نگه می‌دارد و پس از برقراری ارتباط، دوباره برای S7 ارسال می‌کند. تا پیش از دریافت تأیید ارسال، گزارش نباید به‌عنوان ارسال‌شده به S7 نمایش داده شود. |
| **معیارهای پذیرش** | 1 - گزارش کار پس از ثبت شدن به سرویس S7 ارسال می‌شود تا وضعیت اثر تاریخی به‌روزرسانی شود<br>2 - در صورتی که سرویس S7 در دسترس نبود، گزارش در صف ارسال مجدد قرار بگیرد و زمانی که سرویس S7 در دسترس بود گزارش مجدداً به این سرویس ارسال شود. |
| **اولویت** | مهم |
| **وابستگی‌ها** | سرویس S7: برای دریافت گزارش آسیب و به‌روزرسانی وضعیت اثر تاریخی.<br>سرویس S5: برای ثبت و مدیریت گزارش و ارسال آن به سرویس مقصد. |
| **منبع** | شرح سرویس S5 در فاز ۲، «تعامل با سرویس‌های دیگر» |

## 4. State model

<!-- From Phase 3: the state model. Name the main entity of the service, then list every transition. The list of states is closed: every outcome, including failure and cancellation, has a name, and every state can be reached. Every row is covered by at least one functional requirement. A Mermaid state diagram may follow the table (docs/guides/writing.md). -->

Main entity: …

| Current state | Trigger | Next state | Requirement |
| --- | --- | --- | --- |

## 5. Functional requirements

<!--
From Phase 3: functional requirements. Copy the block below for each requirement and number it after the story it comes from: FR-01.1 and FR-01.2 come from US-01.
- Description: one sentence with SHALL or SHALL NOT, in one of the four EARS patterns: "The service SHALL …", "WHEN …, the service SHALL …", "WHILE …, the service SHALL …", "IF …, THEN the service SHALL …".
- One behavior per requirement. Words such as fast, appropriate or user-friendly cannot be tested; do not use them.
- Verification: Test, Demonstration, Inspection or Analysis.
-->

### FR-01.1: Title

| Field | Value |
| --- | --- |
| Description | |
| Trigger | |
| Preconditions | |
| Postconditions | |
| Inputs | |
| Outputs | |
| Priority | |
| Verification | |
| Related story | |

## 6. Non-functional requirements

<!--
From Phase 3: non-functional requirements, including constraints. Copy the block below for each requirement.
- Type: a quality characteristic such as Performance, Reliability, Security or Usability, or Constraint.
- Fit criterion: the condition that shows the requirement is met. For a quality it is usually a number, chosen for the real size of this course's system.
- The set includes at least: the behavior when a service you depend on is slow or unavailable, who may access which data and actions, how long personal data is kept (if the service keeps any), and the R&D question of the service as a measurable requirement.
-->

### NFR-01.1: Title

| Field | Value |
| --- | --- |
| Type | |
| Description | |
| Fit criterion | |
| Verification | |
| Rationale | |
| Priority | |
| Related story or source | |

## 7. Cross-service needs

| سرویس فراهم‌کننده | داده یا قابلیت | زمان نیاز | مرتبط با | در نبود آن | در شرح فاز 2 |
| ---: | ---: | ---: | ---: | ---: | ---: |
| S4، S7، S8 | دریافت عکس‌ها و سایر رسانه‌های ثبت‌شده توسط کاربران | هنگام بارگذاری رسانه توسط کاربران | US-01 | بارگذاری رسانه تا زمان برقراری ارتباط مجدداً تلاش شود؛ رسانه نباید به‌عنوان محتوای دریافت‌شده و آماده انتشار در نظر گرفته شود. | آمده است |
| S2 | مجوز نظر امضاشده و یک‌بار مصرف برای کاربری که حضور او در سفر یا مکان مربوط تأیید شده است | هنگام ثبت نظر مربوط به سفر یا مکان | US-04 | ثبت نظر متوقف شود و پیام مناسب به کاربر نمایش داده شود؛ بدون مجوز معتبر، نظر پذیرفته نشود. | آمده است |
| S3 | مجوز نظر امضاشده و یک‌بار مصرف برای شرکت‌کننده‌ای که حضورش در تجربه یا رویداد تأیید شده است | هنگام ثبت نظر درباره تجربه یا رویداد | US-04 | ثبت نظر متوقف شود و کاربر از در دسترس نبودن تأیید حضور مطلع شود؛ نظر بدون مجوز پذیرفته نشود. | آمده است |
| S4 | مجوز نظر امضاشده و یک‌بار مصرف برای کاربری که مسیر را پیموده است | هنگام ثبت نظر درباره مسیر پیموده‌شده | US-04 | ثبت نظر متوقف شود؛ تا دریافت مجوز معتبر، نظر نباید ثبت یا تأیید شود. | آمده است |
| S7 | گزارش آسیب واردشده به یک اثر تاریخی برای به‌روزرسانی وضعیت آن اثر | پس از ثبت گزارش آسیب | US-09 | گزارش در صف ارسال باقی بماند و تا زمان برقراری ارتباط مجدداً ارسال شود. | آمده است |


## 8. Traceability matrix

<!-- From Phase 3: the traceability matrix, one row per user story. A requirement that reaches no story or source, a story with no requirement and a story with no source must be reviewed or removed. The last column lists IDs from section 7. -->

| Story | Source | Functional requirements | Non-functional requirements | Cross-service needs |
| --- | --- | --- | --- | --- |

## 9. Validation

<!-- From Phase 3: validation results, one row for each problem found. Check is one of: validity, consistency, completeness, realism, verifiability, belongs to this service, single behavior. -->

| Check | Item | Problem found | Fix |
| --- | --- | --- | --- |

## 10. Assumptions, decisions and open questions

<!-- From Phase 3: the AS, DE and OQ table. Follow-up holds how an assumption will be confirmed, the reason for a decision, or who answers an open question and its status. A requirement that relies on one of these rows names its ID. -->

| ID | Type | Description | Related to | Follow-up |
| --- | --- | --- | --- | --- |

## 11. Change history

<!-- One row per version. After 1.0, every change raises the version in the front matter and names the IDs it changed, so dependent teams can see it. A removed requirement keeps its ID and block and is marked as removed. -->

| Version | Change | Reason |
| --- | --- | --- |
| 1.0 | Baseline from the Phase 3 document | — |
