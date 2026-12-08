<img width="568" height="420" alt="schemaforcsc436proj" src="https://github.com/user-attachments/assets/f58b1401-ad4d-4c6e-8f5c-6a76299d80f2" />

<img width="907" height="577" alt="Screenshot 2026-12-08 125350" src="https://github.com/user-attachments/assets/31ea77ab-ea3e-4ccb-a71f-d7d2e3fba576" />

# Definitions

### user

- uid(int): unique identifier for each user within the database
- name(varchar): the name of the user
- number_of_ratings(int): the total number of ratings the user has done
- spotify_account(varchar): information from the user's Spotify account
- spotify_account_id(varchar): the unique Spotify account identifier

### ratings

- rating_id(int): uniquely identifier each rating
- val(int): the rating the user gave
- rating_comment(varchar): the comment if the user gave one
- posted_user(int): the user who gave the rating
- song_id(int): the song being rated

### artist

- artist_id(int): uniquely identifier each artist
- artist_name(varchar): the name of the artist
- founded_date(date): stores the date the artist was made on
- founded_city(varchar): the city the artist originated from

### album

- album_id(int): unique identifier for each album
- album_name(varchar): title of album
- spotify_album_id(varchar): the album's unique Spotify identifier
- artist_id(int): identifies the artist associated with the album
- song_count(int): total number of songs within an album
- year_produced(year): the year which the album was released
- producer(varchar): the name of the producer associated with the album

### song

- song_id(int): unique identifier for each song
- song_name(varchar): the title of the song
- spotify_track_id(varchar): the song's unique Spotify identifier 
- album_id(int): the album containing the song
- artist_id(int): the artist associated with the song
- duration_seconds(int): the duration of the song in seconds

### playlist

- playlist_id(int): unique identifier for each playlist
- playlist_name(varchar): the name of the playlist
- spotify_playlist_id(varchar): the Spotify identifier for the playlist
- imported_by(int): identifies the user who imported the playlist

### playlist_songs

- playlist_id(int): identifies the playlist containing the song
- song_id(int): identifies the song within a playlist