**Why specifically UUID v6?** v6 is 'modern' and database-friendly v1. v7 also include UNIX epoch timestamp part, but it doesn't guarantee alphabetical ordering. 

**Why store all the timestamp in UTC+0?** I prefer to store all my time-based data in UTC+0 then convert them as needed to the client timezone as needed, both for simplicity and centralization sake. 