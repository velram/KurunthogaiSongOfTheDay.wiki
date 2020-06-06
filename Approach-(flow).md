## Approach / steps : (High-level)

1. Using web scraping API (Beautiful soup) fetch the poems from the Wikisource 
2. Store the scraped poems in the DB.
3. The above DB loader activity is one-time activity. 
4. Fetch the poem from DB 
5. Tweet the poem
6. Using scheduler, invoke the tweeting logic daily. 