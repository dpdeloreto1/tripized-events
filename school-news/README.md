# Pinellas School News feed (trueschoolreport.com)

The TSR School News plugin reads `news.json` twice a day and turns new items into posts
in the "School News" category. This folder is separate from the Tripized files.

    {"updated": "YYYY-MM-DD",
     "items": [{
       "id": "YYYY-MM-DD-short-slug",     // never reused; the site imports each id once
       "title": "Headline",
       "topic": "district | private | events | general",
       "paragraphs": ["at least 3 short paragraphs (5+ when the facts allow)"],
       "rev": 1,                          // raise it to replace the text of a story already on the site
       "source_name": "Who reported or announced it",
       "source_url": "https://..."
     }]}

Keep the newest 30 items.
