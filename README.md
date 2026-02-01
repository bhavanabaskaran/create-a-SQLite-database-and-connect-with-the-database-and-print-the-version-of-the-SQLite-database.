# create-a-SQLite-database-and-connect-with-the-database-and-print-the-version-of-the-SQLite-database.
import sqlite3
try:
sqlite_Connection = sqlite3.connect(&#39;temp.db&#39;)
conn = sqlite_Connection.cursor()
print(&quot;\nDatabase created and connected to SQLite.&quot;)
sqlite_select_Query = &quot;select sqlite_version();&quot;

conn.execute(sqlite_select_Query)
record = conn.fetchall()
print(&quot;\nSQLite Database Version is: &quot;, record)
conn.close()
except sqlite3.Error as error:
print(&quot;\nError while connecting to sqlite&quot;, error)
finally:
if (sqlite_Connection):
sqlite_Connection.close()
print(&quot;\nThe SQLite connection is closed.&quot;)
