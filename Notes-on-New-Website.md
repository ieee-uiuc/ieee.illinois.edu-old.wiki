Here are some notes about what I'd like to accomplish with the new website. 

Frameworks (included via CDN links in head tag):
* jQuery
* jQuery Mobile (for touch optimization). We may not need this, we'll see.
* PureCSS (for most CSS things)
* Bootstrap (only for the menu really, since we want a nice horizontal menu)
	
Design: 
* Overall flat design
* Colors
    * IEEE Blue: #0b5172
    * Complementary Orange: #E37222
* Some sort of parallax scrolling from the main image down.
* Some PureCSS layouts we can use for inspiration:
- [ ] Finalize a design with Caleb, Sheel

Some design aspects I'd like to mimic:
    * [Fixed Nav Bar, Parallax Scrolling](http://purecss.io/layouts/marketing/)
    * [Transparent nav bar, then solid](http://ironsummitmedia.github.io/startbootstrap-grayscale/)
    * [Horizontal to Vertical Menu](http://purecss.io/layouts/tucked-menu-vertical/)
    * [Line Indicator Animation on Nav Bar](http://css-tricks.com/jquery-magicline-navigation/)
	
Navigation Bar:
* Link to: About (dropdown), News (dropdown), Join, Corporate, Awards, Contact
* On mobile, it should turn into a hamburger icon. Bootsrap takes care of this for us.
    * When menu opened on mobile, animate the icon to an X.
* Dropdowns need to be mobile optimized
	
Footer
* Same info as the contact page: RSO office address, Links to social media
		
Somewhere

Other Things to Add
- [ ] Facebook crawler optimization using head meta tags
- [ ] Google Webmaster Tools optimization
- [ ] Website Modification/Update Request Google Form
- [ ] A common AJAX-->PHP-->MySQL Uploader
    * Make sure to sanitize inputs!
- [ ] Section for problem of the week - maybe this should be on the slider	
	
Things to implement later
- [ ] Search function
- [ ] Internal Board Wiki
    * Use a CITES Wiki
    * Or roll our own with Shibboleth or LDAP/AD authentication 
- [ ] Use TLS on the entire website 
- [ ] Update 404 and other status pages

Database Things
- [ ] Move MySQL log in info to a common external file, lock it down with htaccess
- [ ] Should only need one DB, with the following tables:
    * Announce, Upcoming Events/Calendar
    * Member info, resumes, committee membership
