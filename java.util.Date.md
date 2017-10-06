Using java.util.Date
- Using the Date from java.util it gives more information about date and time than java.sql.Date.
- If we use sql Date we only have Date provided but not the Time
- Depending on our application if we only need the Date without the time of the day, we would use sql Date
- But for everything else, where we need more detailed information we would use util Date
- Now there are more choices than sql or util
- For example the common choice now is to use Joda-Time which gives more detailed and easier information about Date and Time
- I didn't use that yet, but when I would need more flexible information about Date and Time I would give it a try
- I used java.util.Date because I am most familiar with it