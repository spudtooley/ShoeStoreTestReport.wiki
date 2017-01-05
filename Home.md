# TEST REPORT
## Shoe Store! Website
### Mike Rucker, 01/04/17

### STATIC TESTING

I would initially do static testing on the user stories and the acceptance criteria.  People incorrectly think that requirements in Agile are in the User Story.  They are not.  They are in the acceptance criteria.  Good, thorough acceptance criteria are where requirements get documented.  When the set is complete, you have the possibility of having a living, executable specification which supports automated testing and an evolving definition of the application that is understood by all.

That said, I would not as a QA resource accept this acceptance criteria as defined.  It is minimal at best.  It looks like it was created without QA input, which is unacceptable.  QA needs to be involved in the creation of the User Story and the acceptance criteria.  We are one of the ‘three amigos’, and we should have a seat at the table, senior.

### TEST APPROACH

Because the acceptance criteria is insufficient, the type of testing most useful on this application is exploratory testing.  My approach then is to try all options, keep in mind typical web operation, check common validations that should be in place, test on three browsers (I’m on a Mac and cannot use IE), and note ‘extras’ that do not seem to be in the requirements as errors requiring further clarification.  I would also try SQL injection on the input fields.

### ISSUES FOUND

All these issues appeared on Firefox, Chrome and Safari browsers (I was testing on an iMac).

1	On the home page, the Brand list dropdown has the brands listed twice.

2	On any page, if you narrow the horizontal width of the browser window just past where September should move to the second line, the entire top menu options disappear.  Only the red bar is shown.

3	There are references here and there, e.g., the Charlotte Olympia Priscilla Genuine Python Pump in January, to a pre-order mechanism and adding the show to the Shopping bag.  Neither of these features is being implemented in this release.

4	January doesn’t have the email address feature for its individual shoes.  This, to this tester, is the correct operation, since User Story 2 really seems to be focused on the email address option at the top of the page.  However, since all other pages have an email option beside each shoe, you should conclude that January is operating incorrectly.  This item would need to be clarified with development and the Product Owner.

5	The release date (month) on the monthly lists seems unnecessary; hitting it seems to just refresh the page.  However, on the brand listing of shoes it makes sense.  Having the month listed with each shoe on the monthly list page is not a requirement per User Story 1.  My view is it should be removed from those pages and left on the brand listing pages.

6	November doesn’t have shoe images.  The content manager needs to be shot.

7	December doesn’t list any shoes.  If there are no shoes expected, there should be a message that says so.  The content manager should be hung after he is shot.

8	“All Shoes” has a ‘Back’ link that goes ‘back’ to the home page.  This isn’t acceptable.  Back has unique connotations to go to the previously displayed screen.  If we want to go ‘HOME’, we already have a HOME link in the upper left hand corner.

9	Promotional code isn’t defined in these user stories.  I entered numerics and it said ‘Invalid code format’.  Entering all alpha characters said the same.  Drop down prompt stored the chars but not the numerics.  Somewhere a promo code hint for format should be displayed.  For instance, if you enter an email address without ‘a’, or take off ‘.com’, it displays what a properly formatted email looks like.  I’m assuming this functionality was added in an earlier sprint, and was insufficiently tested…

10	Prompt on home page says ‘pre-order your shoes today’ but there is no mechanism to do that anywhere.  Functionality that is not fully implemented should be left out.

11	The ‘Thanks! We will notify you…’ blurb has a yellow background.  When you enter it by a specific shoe, it has no background.  This seems inconsistent as the error message also have a colored background.

12	The ‘Thanks! We will notify you…’ blurb remains on previously viewed pages if you use the back or forward arrows.  This seems unnecessary and doesn’t follow normal web operation.

13	The ‘Thanks! We will notify you…’ colored backing seems set at a fixed size.  If you enter a very long email address the email address spills outside the box.  It should be dynamic and expand to fit what is displayed.

14	If you click ‘Submit Query’ with no email address on the email box next to a specific shoe, it gives you the ‘Thanks!’ message with no email address shown.  It should give the same ‘Please enter an email address’ message you get at the top of the page email submission when you put no email address in.  In short, it doesn’t look like the email address is validated at all next to a specific shoe.

15	There’s a ‘B Brian Atwood’ and a ‘Brian Atwood’ listed in the brands list.  This may or may not be correct; I’d have to check with the sales manager.

16	The brand for each shoe listed is given as a link to a brands list page.  This seems like a nice feature, but is not a part of either of these user stories.
