## Welcome to the skins-metrixconfluencexp-atv wiki!

In the end I will do another update ..
So don't rush, many skinners hopefully will use this system and put in the simplest place, I'm not a skinnerman. 
I play with codes and nothing else

I thought :
-a apikey of tmdb and omdb is already inserted in the renderers, but the limit exceeds the daily one, therefore,

if each of you registers on tmdb or omdb, you can insert in the skin folder through an Ftp software, a file with your own key

Therefore
* register on [tmdb](https://www.themoviedb.org/documentation/api) and create an apikey file (without extension)
* register on [omdb](https://www.omdbapi.com/apikey.aspx) and create an omdbkey file (without extension)

Now insert your registered key in the dedicated file, and send it to the skin folder


***


if the files are present, the skin will read your key, so you will not get the "not autorized" message, you will not see any posters or info.

![](https://i.ibb.co/YNm5bh9/Immagine.png)


And result is.:

![](https://i.ibb.co/yf23bWv/1-0-19-BBE-3-A2-110-EEEE0000-0-0-0-20220626211331.jpg)


***

I can decide what to insert in the infos events, from the renderer file, (I can also differently, but as simple as that)
This is the code I use for the output
`self.text = "Anno: %s\nNazione: %s\nGenere: %s\nRegista: %s\nAttori: %s" % (str(Year),str(Country),str(Genre),str(Director),str(Actors))`

but I can enter a lot of other information for eg. the title Movie ->>> **CSI Miami**:

* "Title": "CSI: Miami",
* "Year": "2002–2012",
* "Rated": "TV-14",
* "Released": "23 Sep 2002",
* "Runtime": "43 min",
* "Genre": "Action, Crime, Drama",
* "Director": "N/A",
* "Writer": "Ann Donahue, Carol Mendelsohn, Anthony E. Zuiker",
* "Actors": "David Caruso, Emily Procter, Adam Rodriguez",
* "Plot": "The cases of the Miami-Dade, Florida police department's Crime Scene Investigations unit.",
* "Language": "English, Spanish, Greek",
* "Country": "United States",
* "Awards": "Won 2 Primetime Emmys. 28 wins & 44 nominations total",
* "Poster": "hzzps://m.media-amazon.com/images/M/MV5BOTU3ZTI5ZGEtYjhiMy00ODU4LTgyM2UtNDhlYjBhMjc4MjIwXkEyXkFqcGdeQXVyMTYzMDM0NTU@._V1_SX300.jpg",
* "Ratings": [{"Source": "Internet Movie Database","Value": "6.4/10"}],
* "Metascore": "N/A",
* "imdbRating": "6.4",
* "imdbVotes": "56,990",
* "imdbID": "tt0313043",
* "Type": "series",
* "totalSeasons": "10",
* "Response": "True"

for those who want to try
-insert in folder skin file with the 2 apikey (tmdb and omdb)
- activate the Infobar On Meteo

Update at 26.06.2022 h.22:45

***
* -- Original author of this skin is iMaxxx
* -- mod by Adrenalinnrw
* -- mod by @Dragon@ 
* -- mod by @Lululla 