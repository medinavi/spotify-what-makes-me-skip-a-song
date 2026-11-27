# What Makes Me Skip a Song?

**A ten-year case study of my own Spotify listening**

A skip is one of the clearest signals a listener can send, because it means a song was offered and rejected. Spotify has studied skips at scale, releasing about 160 million anonymized listening sessions for a skip prediction challenge (Brost, Mehrotra and Jehan, 2019), but those sessions are short and cannot be followed over time. My data are the opposite, a single listener with ten continuous years of history (May 2016 to September 2026, about 112,000 music plays), which let me check whether Spotify's findings hold for one person and ask something session data cannot answer, namely whether I get tired of a song over months.

This was my final project for **DABN19 Data Visualization** at Lund University School of Economics and Management (LUSEM), written in R Markdown with the tidyverse and ggplot2.

📄 [Read the full report (PDF)](report/What_Makes_Me_Skip_a_Song.pdf)

## What I found

The strongest predictor of a skip is what happened just before the song started. Songs I choose myself are almost never skipped, while a skip is very often followed by another one within a couple of seconds as I browse for something to play (66% of skips come right after another skip). Context matters too, since I skip more on my phone, with shuffle on, and in the early morning and early evening, and over the years my skip rate on the phone fell from about a third of all songs to between a fifth and a quarter.

I do get tired of songs, though not in the way I expected. Comparing songs with each other hides the effect, because my favorites are both played often and rarely skipped. Following each song over its own life shows the skip rate more than doubling from its first plays to its last, and songs that come back within an hour of their last play are skipped more often as well.

Compared with Spotify's session data, my history confirms that skips cluster together and that long sessions contain more skips. The main difference is that my sessions begin with a song I rarely skip, because I usually pick it myself.

## How it is built

- A **skip** is a play that ended because I pressed "next" (`reason_end == "fwdbtn"`). Spotify's own `skipped` flag only exists from 2022, while this definition works for all ten years.
- Timestamps are converted from UTC to local time using the country of each play.
- **Sessions** follow the definition in Brost et al. (2019), where a new session starts when more than 60 seconds pass between the end of one song and the start of the next. This gives 14,659 sessions with a median of four songs.
- The report uses eight figures, including a weekday × hour heatmap, dot plots with 95% confidence intervals, 100% stacked bars, density curves on a log scale and line charts of skip rate by session position and by a song's play count.

## Running it yourself

The data are not included in this repository because they are my personal listening history. You can knit the report on your own history instead.

1. Request your **Extended streaming history** from Spotify (Account → Privacy settings → Download your data). It arrives by email as a set of JSON files.
2. Combine the files into one `spotify_streaming_history.csv` next to the `.Rmd`, with one row per play and these columns.

   `ts, country, ms_played, content, artist, track, album, podcast, device, reason_start, reason_end, shuffle, skipped, offline`

   Most of them map directly to fields in the raw export (`conn_country`, `master_metadata_album_artist_name`, `master_metadata_track_name`, `master_metadata_album_album_name`, `episode_show_name` and so on). `content` is `music` or `podcast`, and `device` groups Spotify's raw platform strings into `phone`, `computer`, `smart speaker` or `unknown`. I dropped identifying fields such as the IP address and left out private sessions.
3. Install the packages and knit.

   ```r
   install.packages(c("tidyverse", "lubridate", "rmarkdown"))
   rmarkdown::render("What_Makes_Me_Skip_a_Song.Rmd")
   ```

   Rendering to PDF needs a LaTeX distribution, for example `tinytex::install_tinytex()`.

## References

Brost, B., Mehrotra, R. and Jehan, T. (2019). The Music Streaming Sessions Dataset. In *Proceedings of The Web Conference 2019 (WWW '19)*. https://arxiv.org/abs/1901.09851

## Related project

[Ten Years in My Ears](https://github.com/medinavi/spotify-ten-years-in-my-ears) uses the same history in plain Python to trace my musical eras and how Swedish entered my listening before I moved to Sweden.

---

Vivian Medina · MSc in Data Analytics and Business Economics, Lund University
