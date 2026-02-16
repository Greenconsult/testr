Research Corner — Static Website (v2: Gallery + Downloads)
=========================================================

New pages
---------
- gallery.html   : Photo gallery (data-driven from data/gallery.json)
- downloads.html : Slides & videos (data-driven from data/downloads.json)

How to add event photos (after 7 March 2026)
--------------------------------------------
1) Put image files in assets/img/ (e.g., assets/img/photo-01.jpg)
2) Edit data/gallery.json and add entries like:
   [
     {"src":"assets/img/photo-01.jpg","alt":"Research Corner audience","caption":"Networking session"},
     {"src":"assets/img/photo-02.jpg","alt":"Speaker presenting","caption":"Talk 2: LLM benchmarking"}
   ]

How to add slides/videos (after the event)
------------------------------------------
Edit data/downloads.json and add entries like:
[
  {
    "session":"Talk 1",
    "speaker":"Jane Doe",
    "talk_title":"Benchmarking LLM-based Systems",
    "paper_url":"assets/downloads/jane-doe-abstract.pdf",
    "slides_url":"assets/downloads/jane-doe-slides.pdf",
    "video_url":"https://www.youtube.com/watch?v=XXXX"
  }
]

Tip: Store slides as PDF in assets/downloads/ and link them in downloads.json.

Local preview
-------------
python -m http.server 8000
Open http://localhost:8000/

Deploy to GitHub Pages
----------------------
Same as before. Upload repo contents and enable GitHub Pages from main branch.