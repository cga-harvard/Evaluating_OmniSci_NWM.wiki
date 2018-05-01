**Geospatial features:**

* Point 
* Lines
* Polygon

**Geospatial functions**

* Contains
* More to be confirmed by Randy on email

**Instance Features:**

* Azure Full Enterprise instance
* Resources exclusive to CGA
* 4 GPU 
* 1 TB disk space (expandable if needed)
* Connection to back end possible by ssh or by connection string using pymapd

* Randy to add you public key to Azure instance to get us ssh

**MapD Features:**

* mapdql
* Thrift Api
* Vega? (to be confirmed by Randy on email)

**Additional Notes:**

* MapD has feature called rowing table to keep most recent and delete the oldest to keep a certain number of rows in database always which we could use to keep running data. Randy to send documentation about this  on email.

* Time functionality to be implemented/tested in Vega by Randy on our dataset. 

* Ben to add Randy to our slack channel.

**Running data in MapD table**

https://www.mapd.com/docs/latest/mapd-core-guide/tables/

under the 'WITH Clause <property>' section, it references the `max_rows` parameter
so if you can do a quick calculation of how many rows represents the amount of days you want to keep, then you can set `max_rows` to that in your table definition
and this will roll-off rows automatically as more rows are inserted

using sharding (the section below the WITH Clause section) might be useful as well, as 4 GPUs are allocated to our VM


