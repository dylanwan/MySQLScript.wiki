You need to enter the datetime format.

Here is the command working for me.
```
load data local infile '/logging_event.csv' 
ignore into table logging_event 
fields terminated by ',' optionally enclosed by '"' 
lines terminated by '\n' ignore 1 lines 
(event_id, col1, col2, @dt ,@ignore) 
set col3 = STR_TO_DATE(@dt, "%Y-%m-%d %H:%i:%s");
```