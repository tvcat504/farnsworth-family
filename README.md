# The Farnsworth Families

The family website: farnsworthfamilies.com

- `index.html`: family home page (Missy's update and notes at the top, then calendar, birthdays, movies, photos, photo/video uploads, the Family Chalkboard, Farnsworths in Heaven)
- `christmas/`: Christmas 2026, one party at Cat's (the North Shore party was called off on Dec 18), with Santa's List showing each family's picture next to their dish (now under Past Events)
- `thanksgiving/`: Thanksgiving 2026 RSVP page and slideshow (now under Past Events)
- Family photos live in Cat's Google Drive folder "Farnsworth Website Photos (drop photos here)" and the movie list lives in the backend, so neither is stored in this repo.
- `assets/`: shared look (black, gold and red) and the logo and settings

No family names, photos or RSVP answers are stored in this repo. The pages load them
when someone opens the site from a private Google Apps Script in Cat's account, and
RSVP answers are saved to a Google Sheet only Cat can open.

Missy's updates are rows in the "Family chalkboard" tab of that sheet, not text in this repo.
