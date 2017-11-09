### In this week, we rebuild our database by firebase

The Firebase Realtime Database is a cloud-hosted NoSQL database that helps to store and sync data between users in realtime. We believe it will be really convenient for us since we only need to store the user information and chat history. This database is very simple to operate and we can view all the data directly without building a web server by ourselves. After setting up the environment, we just need to run the code like below, then we can write or read date by myRef.

` FirebaseDatabase database = FirebaseDatabase.getInstance();`

` DatabaseReference myRef = database.getReference("user");`

Difference between Firebase and SQLite is obvious, Firebase does not use table to store all the data but a structure very similar to tree.

![](https://github.com/yediwang/Speaky-Jumbo/blob/master/pics/database.png?raw=true)

Even though Firebase is very easy to do the operation, but we still have problems like we didn't figure out how to use Firebase to store the picture, so all the users' avatars are all the same right now.