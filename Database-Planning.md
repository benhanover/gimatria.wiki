1. requirements of the database

The purpose of gimatira project is to quickly show additional phrases with the same gimatria value.

The purpose of the gimataria database is to quickly find and deliver additional same-value phrases.

each gimatria entry should track:
    1. string value
    2. gimatria value
    3. value / order - (entries with higer value will be presented earlier)
    4. update date

Access/Read/Write operations on the databse:

1. accessing gimatria entries by order. This will be done frequently and should be as quick as possible.

2. Inserting new phrases. 

3. Updating order of existing entries.


Solution 1

A single mongoDB collection
For each hebrew string there will be a mongo db, with 'gval' field (gimatria value), and 'score' (score will be unique for each group of phrases with the same gimatria)
Create indexes for gval and score if needed.

