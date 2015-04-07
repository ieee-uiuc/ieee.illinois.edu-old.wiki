Here are some notes about what I'd like to accomplish with the new website. 

Frameworks (included via CDN links in head tag):
* jQuery
* jQuery Mobile (for touch optimization). We may not need this, we'll see.
	
Design: 
* Overall flat design
* Colors
    * blue: 20, 54, 70
    * orange (accent color): 255, 116, 0
    * off-white: 243, 243, 243
    * gray: 68, 85, 92
- [x] Some sort of parallax scrolling from the main image down.
- [x] Finalize a design with Caleb, Sheel

Some design aspects I'd like to mimic:
- [x] [Fixed Nav Bar, Parallax Scrolling](http://purecss.io/layouts/marketing/)
- [x] [Transparent nav bar, then solid](http://ironsummitmedia.github.io/startbootstrap-grayscale/)
- [x] [Horizontal to Vertical Menu](http://purecss.io/layouts/tucked-menu-vertical/)
- [ ] [Line Indicator Animation on Nav Bar](http://css-tricks.com/jquery-magicline-navigation/)
	
Navigation Bar:
* Link to: About (dropdown), News (dropdown), Join, Corporate, Awards, Contact
    * Dropdowns need to be mobile optimized
- [x] On mobile, it should turn into a hamburger icon.
    - [x] When menu opened on mobile, animate the icon to an X.
	
Footer
- [x] Same info as the contact page: RSO office address, Links to social media
		
Somewhere

Other Things to Add
- [ ] Facebook crawler optimization using head meta tags
- [ ] Google Webmaster Tools optimization
- [ ] Website Modification/Update Request Google Form
- [ ] A common AJAX-->PHP-->MySQL Uploader
    * Make sure to sanitize inputs!
- [ ] Section for problem of the week - in the last section before footer on the homepage
    - [ ] place for submission in the same section
	
Things to implement later:
- [ ] Update 404 and other status pages
- [ ] Search function
- [ ] Internal Board Wiki
    * Use a CITES Wiki
    * Or roll our own with Shibboleth or LDAP/AD authentication 
- [ ] Use TLS on the entire website 

Database Things
- [ ] Move MySQL log in info to a common external file, lock it down with htaccess
- [ ] Should only need one DB, with the following tables:
    * Announce, Upcoming Events/Calendar
    * Member info, resumes, committee membership
