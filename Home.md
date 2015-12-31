Welcome to the song-player wiki!

The code allows users to connect to a common computer over same wifi (computer has a socket server running on it) and add songs to a pre-decided playlist by passing the youtube video ids. It also stores the video links and creation time in a mongo db for further analysis.

Things to be done to run the code : 

1. Run "pip install -r requirements.txt" to install Django and Celery related libs.

2. Start mongo db server to store urls. The server should listen by default on 27017 port. If not change the settings.py file in song_config folder to desired port.

3. Start the redis server to put the asynchronous queues. It should listen on 6379 port. If not change tasks.py file to desired IP and Port.

4. Run "celery -A tasks worker --loglevel=info" inside the main folder which will put the api to add url links to mongo db in a queue so that response can be sent asynchronously to user without waiting for the response of the api.

5. Run "python -m manage runserver" inside main folder to run the Django server. This server gives a post api to enter the song url in mongo db.

6. Run "python socket-server.py" inside main folder to open a socket connection for incoming messages. This opens a multi-threaded connection to accept simultaneous connections. I am closing the connection with the client as soon as I get the songs link to be played. I pass the link to the asynchronous celery function and close the connection.

7. Run "python socket-client.py" for the client to connect to the server. This will prompt you to enter the video id of the song to be played which when received by the server will be added to the database asynchronously using an api call. Also the song is added to the youtube playlist. 

8. Change "client_secret.json" file to include you google developers account client id and client secret to be used for accessing YouTube's API to add the song in the playlist.

9. Add the PlaylistId in the last line of youtube_player.py file.