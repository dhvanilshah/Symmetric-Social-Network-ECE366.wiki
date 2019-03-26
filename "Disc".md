
***
Welcome to the Symmetric-Social-Network-ECE366 wiki!

The song-sharing symmetric SNS platform, ### Disc, have the following functionalities:
●	Users can create accounts and log in and out of the website 
●	Users can edit their publicly displayed profile (at least 3 fields)
●	Users can send requests to connect with other users
●	Users can confirm others’ requests to connect 
●	Connected users can post on each other’s profiles 
●	Users can view all the posts on their friends’ profiles

Some reach goals are:
●	Properly encrypted login
●	Messaging across users

Tech Stack
●	ReactJS (easier web design and state management)
●	Apollo - Spotify(com.spotify.apollo) (server framework)
●	Nginx server (load-balancing)
●	MongoDB (document-oriented data storage)![Database ER Diagram]

Database
(https://www.dropbox.com/s/t67rcaimhttj2r7/Database%20ER%20Diagram.png?dl=0)

Current Status:
●	Front-End: authentic login page, initial homepage (for user/non-user)
●	Back-end: Apollo connecting to the cloud database and routing with response by the type of data requested