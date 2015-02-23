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

- [ ] Contact Us
    * Address/RSO office
    * Links to social media
    * Link to National IEEE

News/events (dropdown)
	Twitter embedded box
	upcoming events (same db as the news slider, announce), but more than just the important ones
	calendar
		should integrate with announce/mysql db, only show the ones that people said should show up
		the db should connect to our google calendar, feed events to it (so users can have an ics feed)
		for the front end on the website itself, we can either make our own table that pulls events from the db or just iframe the google calendar
		use js to create an event invite if they want to add it to their calendar
	Announce Archive

join
	master DB of all members
	national member id
	option to join announce signup and any committee mailing lists
	Get rid of the skillset database
	integrate with resume databases
		should be able to login and modify?
		Or just when you fill it out again instead of adding it should update
	easy way to unsubscribe from Announce
		Make an unsubscribe page, with a GET/POST query from email to easily do it
	Registration page should have check box option to join committee lists (like ACM), name netid uin etc entry, and announce join
	integrate IEEE joining, committee joining, announce joining, resume databases

corporate relations page
	tech talk and info sessions info (how to get one, contact email/form for this)
	donation link
	resume database access
	link to events/calendar

Awards (not main priority)
	based on EC awards
	about, committee members, contact?
	list of student, faculty, society awards
	some voting mechanism
	
link to spark (doesn't need folder)

Internal (should /internal/, but not on navbar)
	announce request
		options for announce,  events page, front news slider, and links to ece the wire/TV links
	announce generation
