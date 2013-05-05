Calendar Event Consolidation XML Feeds - Contributions to the dialog that hopefully people will find helpful.

I received an email from Brice Pissard with ESSfeed.org (https://github.com/essfeed/java-ess ) which made me want to share lessons learned the hard way so we as a group don't repeat them. Python loves DRY, right? 

Notes on consolidation of calendar events across multiple sites. This is based on experience building out consolidated events in Tendenci 4.x with a focus on human factors. This is all experience from our technically successful but not widely adopted consolidation via XML of the Tendenci events module built in 2004. It is currently deprecated as Tendenci 4.x to Tendenci 5.x is the line in 2009 when we made the jump from our custom framework to Django and Python. And we haven't rewritten event consolidation in python yet besides exposing ics producers (but no consumers.) And it won't be a quick fix as we also changed our naming conventions in Tendenci 5.

I do think ESS is a great idea. And I wanted to share what I did learn doing something similar.

My original intent in Tendenci 4.x was to use RSS but that protocol is much too limited (just look at all of the junk in iTunes podcast rss feeds) so I used, and had to add, to our own custom XML schema we already included in every object in Tendenci 4. XML in T4 replicated most but not all of the fields in the database table exactly. OConns was the glue behind the scenes where it was easier to just query three or four databases than pull the XML. And this predated the ICS standard, but even that wouldn't have worked knowing all of the human factors.


SORTING - The holy grail where all previous attempts at consolidated event lists have gone to die. Sorting is intensely personal to each site owner and has always been the biggest obstacle for adoption on Tendenci. Here are a few things learned the hard way from clients when I implemented consolicated calendar event lists. Please learn from my pain so you don't have to repeat it. It wasn't fun and it was all about the people, not the technology. More on sorting below.

NOTES:

1) The monthly view is typically the most popular. It can usually only accomodate 3 to 4 events in each daily box which means some events get pushed to a "more events" link. If client A is pulling in events from client B, then client A wants all of their events listed first regardless in that tiny little box regardless start time on that day. 

2) In a list view they want their events listed, typically they didn't mind if they were sorted by start time. BUT, given Tendenci allows people to mark events a "featured" client A wanted their "featured" events at the top of the list and to ignore featured events on partner sites they were pulling from.

3) Rich HTML - some clients are very verbose. This again created resistance because a partners event might seem more prominent. Given we remove HTML from the list view, but not detail views, the XML for a speakers bio would have the CDATA! reference. Again because of clients fighting over this I fell back and ran an internal function called "simpletext" which stripped all HTML and images from the text shown. The modern equivalent in XML would be #PCDATA as I understand it. And if you have to truncate then we truncate to the end of the last word to avoid cutting words in half.

HOWEVER, we rolled this back when we implemented hCalendar and just included everything in the feed including javascript. This solved a second problem of people wanting their email addresses obfuscated by javascript at a minimum so they didn't get so much spam.

Remember, these are humans, so they would do things like put HTML to render their sponsors logo in the Title of the event field thereby putting their sponsors logo on a partner site.

4) The detail view page is a BIG DEAL. This one almost got me killed. I consolidated the events, put the owner of the event at the top of the page and all registration links on site A would point to site B if the event was pulled from site B. So technically a detailed view did in fact appear on site A as well as site B even though all registration would go to site B links. Big mistake. Even if it all linked to site B for registration.

Why?

Because of the money. What I didn't realize was how upset this made clients because they were putting event and association sponsors and advertisers in the side bar, at the top, and at the bottom of the BASE template on THEIR own sites. (site B in this exammple). And they might not actually list the event sponsor in the event itself at all if they created a custom landing page to display that event (which is possible - you just pull in the event display function. Thus we learned to show the title, a description (truncated if possible although to truncate you have to clean the HTML which removes microformats as well unfortunately), link these to the detailed page on the ORIGINATING site. 

To repeat that, shared events showed up in search and list views (see sorting below), monthly views, weekly views but never in a detailed view because that was viewed as harmful to the event sponsor for the NPO actually hosting the event.

They care greatly about the sort order of the events on the site. And some will display a bit of online gamesmanship like starting their event at 7:59 to put them above another sites' 8 AM event on the network of sites. Or if two events start at the same time and you make the mistake of sorting by name, they will put "_My Event" so it sorts to the top. Same problem in resumes.

5) List views - while there is typically a list view, using a T4 directory structure example, like www.example.com/en/calendarevents/search.asp or on T5.x this is http://thinkla.org/events/search/ - those are subject to the notes I made above about featured, sort ordered, and we also used the boolean field "syndicate" to indicate if they wanted the event pushed out to RSS or by Tendenci-XML to share with their predefined sharing partner sites. But home pages ALSO typically have a short list of upcoming events. Clients usually want ONLY their events to show up on that list and none of their partner events because site A might have only 1 gala a year and site B might have three events a week. Thus the gala would only hit the home page a day or two before hand using the typical list sort (promoted by date time, regular events by date time for day 1, repeat for day 2 -- that is the structure they did NOT like on the home page.

6) All caps. Some people are unaware of the caps key on their keyboard. This annoys partner sites and that also got political to the point of it became a "if they make the title all caps then don't show it." So then it was camel case with 8 humped camels etc.... The battles they waged were ridiculous.

7) For SEO reasons, not so much any more but at the time, the FQDN was a big deal. So I tried to build the link from the siteURL site settings instead of having the client specify it. (e.g. http://www.tendenci.com/events vs http://tendenci.com ). This is a real pain at the moment as many cloud providers don't allow you to omit the host name in the canonical URL because the CNAME references to their domain names are DHCP based and change on a regular basis. Unfortunately users hate typing in "www" so I don't have a solution for that but I just gave up and used the "www" prefix in settings for all canonical domain names and therefore that was the URL in the XML. This leaves people bewildered when they are logged out because the domain name changed. No fun.

So if you have lived past the battles of sorting, and the balance above mostly works.

8) Shared-Multi-Association events. - Frequently associations and non-profits will ALL list an event on their calendar. And extend a member discount to their partner organization's membership. Sounds simple, right? Nope.

If people register through site B for example then site B makes the margin on the event in some cases. Hence savvy event planners, or maybe just more organized people, will list annual events on their calendar a year in advance. Site A might only think to list it four months ahead of time. Supposing site C is the actual sponsor of the event, then the text would be the same or very similar. This results in our webmaster for site B having his event indexec and ranked in Google search because his page was out there six months before site A. So site B has much to gain from the event being listed on multiple sites as these are link backs that when they do arrive simply further the validity that Site B is the authoritative site. Meanwhile Site A has no idea what is happening, just that everyone including their own membership is registering through their partner site B and they aren't going to make any money. 

Furthermore on shared events, they are usually with convivial associations like PRSA, AAF, IABC, etc, so things can get competitive given the overlap in membership. You can't divide the money by association membership because the chapters aren't going to share their membership lists with each other for fear of their members being recruited away.

And to really upset everyone, because site B is ranked first in google, even if they were to link to site A for registration, the sponsors listed and the banner advertising on site B is still getting far more impressions on the list and month views even if the organizations all agree to revenue share equally. And to make it even messier if everyone is registering their own, then you run the risk of over-selling the room. Or one NPO having to ask the other two or three to turn off reg because the combined total hit the max, even if more than 50% of it is on one of the sites. #groan

This, number 8, is A PEOPLE PROBLEM. Frequently I simply suggest they all register independently and don't replicate to avoid problems with the boards. This hurts in search but prevents a lot of the other problems.

And all of that assumes they are using open registration on the honor system and not verifying the memberid for the attendee (remember they won't share membership lists for competitive reasons just like newspapers won't so you can't check it unless you check by API on ALL of the partner sites for every user and why would the partner site expose that data by API? They won't so you are left with the honor system which actually works fine.)

Bottom line - you can't win with shared events listed on all calendars using software. It is a people problem and needs to be handled as such.


TECHNICAL NOTES

Because of NAT you will have to cache your XML or you will be rate limited. Or it may timeout with invalid XML depending on if it is sychronous. In Python you can test it with BeautifulSoup I suppose. This needs an override or they call support in 10 minutes saying it isn't working.

Sorting is a REAL PROBLEM. It is mostly a PEOPLE problem but don't expect mass adoption between organizations that are similar, which is sadly the exact group of people who would benefit the most from it. It's all about the money and given how hard non-profits have to work to cover their bottom lines I truly sympathize with them.

Timing - some associations and NPOs will show events, job listings, resume postings to logged in verified members early, say for a week only paid members can see the job listing. That means it won't show up on the syndicated stream until it becomes what we call "allow anonymous view." The logic is well intentioned to create a member benefit.

Perhaps add deduplication to the challenges similar to sorting, with each site wanting to sort events their own way.

Time Zones - people don't understand time zones. They believe in the US in "Daylight Savings Time" and don't realize that they are actually switching to an entirely different time zone for half the year. But not all of us. Some states opt out. 

Dates - people believe in "Dates" and don't understand that computers have no concept of dates, only datetimes. Hence the gamesmanship I described above like an input field accepting the full datetime allows someone to add a milisecond, the second site doesn't understand the sorting because the list view only shows the date and not the time. It is hard to explain that dates and times are views of the same object.

Unless you live in GMT, you are hosed. We solved this by defaulting a time zone at the server level but always specifying it. We then had to let some clients hide it with a setting.

Therefore variables in sorting became:
1) Ownership of the event - the originator
2) Was the event featured?
3) Can anyone see the event or only members which blocks syndication.
4) Calculating the time taking into account time zones, the differing standards for Microsoft and Linux on local time or GMT at a server level. And now mobile which resets most devices to the local time when the plane lands. For me I created an array of objects from the XML, loaded those back into the class and had built a "compare" method in every class. The pseudocode version of that looks like this:


<code>
' ==========  BEGIN CLASS DEFINITION  ==================
  Class calendarevents

	Private c_calendareventid

	Private c_title

   '---------------------------------------------------------------
</code>

    ' used with the objSorter function in cb_reports_functions.asp

    ' this is so an array of objects can be sorted by referencing this

    ' method to determine which of two events occurs before the other - ES 09-04


    Public Function compare(objOther)
  	dim boo, mySiteEntityID
        ' Default Compare for the Class is to sort by priority, entityid
        
        ' check if both entities are the same - and if so move on
        
        ' if entities are not the same, put ones where siteEntityID is the same first
        
        ' within those, sort by priority
        
        ' then sort by date


QUESTIONS

We put a lot of energy into hCalendar when it first came out and have seen no discernable results. I love your optimism but are the big guys moving to adopt this standard?

If sets of ESS feeds are published like Squidoo, then you open up the same spam problems Squidoo had until Google just (or it seems to me) lowered their rank. Yet spammers will still 
