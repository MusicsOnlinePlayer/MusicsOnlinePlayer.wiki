The setup of the server with quite simple. First you will have to launch the server and just close it afterward. The server will automatically create 3 configuration files :
* `Musics.xml` to store the musics metadata such as the number of likes
* `users.xml` to store all the infos of the users :  Playlists, liked musics and User ID.
* `TrackerIP.xml` to store the IP of trackers

Once that's done, you could edit the location of your music folder in `Musics.xml`. By default the path is `<Path>C:\AllMusics</Path>`
You could launch once again the server and you could finally connect to a tracker by typing -connect -"IP of the Tracker"

Note: For the moment the app doesn't support domain name.

The server will now accept connection of new clients.