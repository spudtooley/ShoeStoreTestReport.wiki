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

### AUTOMATION APPROACH

Initial note: I have been a Senior Manager or Manager in various roles since 1998.  During that time, while managing anywhere from 17-18 resources at each, across dozens of projects, I worked hard to step in as time allowed and try to trail blaze new ways of doing the work my team was doing, generally in the area of automation.  It was probably no more than 5% of my time, typically done because it let me get back to my development roots, which is what I did the first three years after leaving Georgia Tech in 1983.

Bottom line: I don’t do automation every day.  My knowledge is very surface level in the technical details of implementation (although there’s nothing I haven’t been able to figure out in my career).  My knowledge is very high in recognizing how and what to automate, and finding creative ways to come to a solution.

That said, this would be my approach.  Use the Page Object Model (POM) to define a HOME PAGE, a MONTHLY LISTINGS PAGE, and a BRAND LISTINGS PAGE.

_HOME PAGE_

The **HOME** link at the top of the page can be access via XPath (//*[@id='home_link_div']/a) and would reload the _HOME PAGE_.

Red bar Menu: Access to each of these elements can be uniquely accessed by LinkText.  The month options would go to the _MONTHLY LISTINGS PAGE_, passing the selected month.

The elements allowing entry of an email address are all part of id="remind_email_form". **Remind me of new shoes** can be accessed by label.  The **Email Address** box and the **Submit Query** button would provide further operations such as sendKeys and Submit and click, and would be identified by id.

The elements allowing **Promotional Code** entry would be handled in a similar fashion.

**Welcome to Shoe Store!** would be accessed by header level and **Pre-Order your shoes today** would be identified by legend tag.  Presence of these items and validation of the text would be done on both in various tests.

**Choose a brand** would be accessed via label, and the **Select Brand** drop down has a unique id, as does the **Search Button**, which would provide a click option.  Selecting a brand would navigate to the _BRAND LISTINGS PAGE_.

Once all this support for the page is in place, test cases would call the supporting methods for these elements and be abstracted away from the actual means to identify each element and implementation of the appropriate operational methods.

Similar definition would be done for _MONTHLY LISTINGS PAGE_ and _BRAND LISTINGS PAGE_.

Each page would have “isPresent” validations performed on all elements when the page is navigated to.

### FINAL NOTE 

Why am I giving you this instead of code?  I'd say "time", but I'd be lying.  The bottom line is I'm stuck with only my iMac at the moment, and I've never done development on it (only music), and I have been unable to get the various pieces (Selenium 3, Cucumber, Java 1.8, and Eclipse neon) to all play together like they did on my Windows laptop that died last year.  Even reverted to command line - and somehow kept losing the driver handle to Firefox there.  C'est la vie.

Somehow, though, giving you this probably gives you an accurate picture of what I'd be bringing to your team: an understanding of what needs to be done, what will make tests less brittle, and how we can abstract away implementation from each test case.  But I make no bones about my technical implementation skills needing to be dusted off and polished a bit since I'm trying hard - and with a lot of passion - to make the transition from senior leadership back to my roots.

Thanks for reading.
Mike