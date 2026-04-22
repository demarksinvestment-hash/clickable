STYL Stable Master Sync + Music Tabs Fix

What changed:
- rebuilt from the stable single playback build
- added Master Sync Mode safely
- broadcast now happens only on direct user actions (tab taps and swipes)
- remote Firebase updates no longer rebroadcast, preventing blinking/loops
- added music tabs:
  - R&B 80s
  - R&B 90s

Use:
- tablets: live.html
- phone: admin-live.html


Media mode layout added:
- iframe becomes larger whenever YouTube, News, Sports, Music, Book, or VIP is opened
- slim premium sidebar stays visible
- QR code remains visible in a smaller size during media mode
- home mode keeps the fuller dashboard layout


Admin home control added:
- Added Home / Stop Media button to admin panel
- Tapping it sends tablets back to Home
- Stops active media remotely on all connected tablets

True Remote Admin Panel added:
- matching remote buttons for Home, YouTube, News, Sports, Music, Book, and VIP
- matching music buttons for Executive, Vibe, Party, R&B 80s, and R&B 90s
- phone admin now behaves like a real remote for all connected tablets


Visual upgrade:
- Admin buttons now match dashboard style (black + gold luxury theme)
- Improved spacing, hover effect, and layout
- Better usability on phone (larger touch targets)


Scrolling message editor added to STYL True Remote Admin Panel (Styled):
- admin now has a Scrolling Message field
- Save Profile Settings updates the scrolling text on all connected tablets


Fixes:
- removed Spotify from the main top tabs
- added Spotify inside the Music submodes
- replaced R&B 90s with Afrobeats in dashboard and admin
- added editable music link fields to admin
- based on the stable styled scroll editable build to keep main tabs clickable
