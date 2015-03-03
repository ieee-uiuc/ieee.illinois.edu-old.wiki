- [ ] Front page
    * main info and links
    * section for upcoming events (photo/news slider like ece.illinois.edu, or pulse.ece.illinois.edu/2014)
        * links to posts for more info as necessary, if they're still active/valid events

- [ ] About (navbar should have dropdown menu)
    - [ ] About IEEE UIUC | See Issue #8
        * History and description of IEEE UIUC
        * History and description of national IEEE
    - [ ] Committees | See Issue #7
        * Description of the committee
        * Link to contact director
    - [ ] Exec Board | See Issue #6
        * Description of the director
        * Link to committee

- [ ] News/Events (dropdown)
    * All upcoming events
    * Calendar
        * Needs to connect to our Google Calendar, feed events to it (so users can have an ics feed)
        * Design
            * Make a table that pulls from DB, OR
            * Embed Google Calendar
        * Use JS to create an event invite if they want to add it to their calendar
    * Announce Archive
    * Twitter stream

- [ ] Join
    * Master DB of all members
    * Registration page: Name, NetID, UIN, national member id (optional), resume (optional), mailing lists
    * Option to join following mailing lists: Announce, committees
        * Easy way to unsubscribe (some PHP script with POST parameter being the name of list)
        * Unsubscribe link in emails should link to the PHP script
    * Get rid of the skillset database
    * If you want to update information, you can by just filling it out again (since we won't have log-ins).

- [ ] Corporate Relations
    * How to request a tech talk/info session, with email contact
    * Form to request tech talk/info session
    * Resume access
    * Link to upcoming events

- [ ] Awards
    * Based on EC Awards website
    * List of student awards. (faculty awards?)
    * Some voting mechanism
    * About, committee members, contact?
	
- [ ] Spark - Just link to it, doesn't need folder

- [ ] Contact Us
    * Address/RSO office
    * Links to social media
    * Link to National IEEE

- [ ] Internal (should be /internal/, but not on navbar)
    * Announce Request
        * Options to put request on: Announce, News/Events DB/page, Front News Slider
        * Links to ECE Wire, EngrIT TV form
    * Announce Generation

- [ ] Problem of the Week
    * Link to Problem of the Week
    * Archive old problems and solutions
    * Be able to track user submissions (email? netid? uniquely generated hash?)