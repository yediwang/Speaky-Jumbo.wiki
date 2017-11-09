### In this week, we mainly focus on build the database

we try to use the SQLite in Android Studio and import the library by
_import android.database.sqlite.SQLiteDatabase;_ And then create the SQLite database and use the MySQLiteOpenHelper to help open the database when it needs to read or write from the database. After open the database, we can use _database.execSQL()_ to execute the SQL statement to insert, update, search or delete the data from database. 

We use username as the key for each user in our database, and each user have five attributes: password, lrn_language, nat_language, gender, contact.  

### Test 

1. Open the app and click signup button
2. Fill the username and password to signup as a new user. In this part, we add more conditional statements to find if the the inputs by user are correct, if not, we will toast a prompt message to user. 
![](https://github.com/yediwang/Speaky-Jumbo/blob/master/pics/toast1.png.ico)
<img src="https://github.com/yediwang/Speaky-Jumbo/blob/master/pics/toast1.png" width="200">

![](https://github.com/yediwang/Speaky-Jumbo/blob/master/pics/toast2.png.ico)
<img src="https://github.com/yediwang/Speaky-Jumbo/blob/master/pics/toast2.png" width="200">

3. Use _intent.putExtra()_ and _intent.getStringExtra()_ to transfer the user's username to next view when click the button.

### Problems

1. Using SQLite to build our database is hard to see our database table intuitive which means hard to debug.
2. Our database is on our local computer binding on the app package, so we still need a webserver.




