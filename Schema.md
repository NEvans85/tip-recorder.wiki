* Schema

** users
|column name|data type|details|
|id|integer|not null, primary key|
|username|string|not null, unique|
|email|string|not null, unique|
|first_name|string|not null|
|last_name|string|not null|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|

\* The specifics of authorization data stored will be determined by the auth library used.

** jobs
|column name|data type|details|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, foreign key(users)|
|employer_name|string|not null|
|position|string|not null|
|hourly_rate|float|not null|

** shifts
|column name|data type|details|
|id|integer|not null, primary key|
|job_id|integer|not null, foreign key(jobs)|
|user_id|integer|not null, foreign key(users)|
|shift_date|datetime|not null|
|duration|float|not null|
|tips_earned|float|not null|
|tips_paid_out|float|not null, default = 0.00|
|tips_received|float|not null|