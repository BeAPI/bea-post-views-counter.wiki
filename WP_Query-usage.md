For order results by a counter, you must adapt your WP_Query request for :

`
$my_query = new WP_Query('orderby' => 'views', 'views_interval' => 'total');
`

Interval availables :
* day
* previous_day 
* yesterday 
* week 
* previous_week
* month 
* previous_month 
* year 
* previous_year 
* total 