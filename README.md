# What's On

**Live guide:** https://bantzio.github.io/whatson/

A single-file electronic programme guide for UK television and radio. No build step, no backend.

- Today starts at the current time and shows the next 12 hours; six further days are available.
- Whatever is on now gets a wider block, so its title stays readable.
- Search lists every upcoming showing in the data (up to 10 days; the default feed has 7).
- Channels follow Freeview numbering for England (London region).
- Times are shown in your browser's timezone.
- Listings are fetched on each visit from [dp247/Freeview-EPG](https://github.com/dp247/Freeview-EPG). You can also upload an XMLTV file.

To run it, open `index.html` in a web browser. To change the channels or region, edit `LINEUP` near the top of the script.
