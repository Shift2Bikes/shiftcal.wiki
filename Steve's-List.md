## Steve’s List
### GENERAL

* Send email reminders when a repeating event is about to expire. (When you create/edit a repeating event, each instance of the event is added to the calendar for the following year.  If you don't edit it for a year, it drops off the calendar -- maybe a good thing, maybe not.)

* The day before an event, send email to the event organizer reminding them of how to edit the event.

* The day after the event, send an email to the event organizer suggesting they post a Ride Report to the forum.  Maybe even use a standardized form for this?

* Improve RSS feeds.  They were originally written with Firefox's "live bookmarks" in mind, which makes them rather frustrating with a real RSS reader.

* Maybe show an RSS feed on Shift's front page too?

* Do something to prevent bogus events.  

* Shortly before Pedalpalooza, somebody created an event with an "image" that was really PHP code that would have allowed them to modify our server files.  The calendar renames all incoming images so the attack failed, but the bogus "image" still caused Google and some other services to flag us as being a corrupted site.

* Inspect all incoming images for anything suspicious.  

* Maybe check the client IP address, converting it to a geographical location.  If it is very distant, don't allow them to add an event. (This could pose problems for other cities that wanted to reuse our code though, if we aren't careful.)
* Maybe if the email address is unfamiliar, don't publish until a human has reviewed it?  

* Maybe add a checksum for some fields, as I did in the forums. This was very effective at removing bogus forum messages, without the inconvenience of a Captcha.

### EVENT FORUMS

* Allow pictures to be posted to the event forum.

* Maybe support "reply" messages.  Currently there's just one stream of messages per forum and that has worked well, but we're hoping the forums see more activity and it may matter in the future.

* Show the most recent forum messages on the front page, regardless of which event they're for.  (Obviously we'd want to display the event's title and date. I'm just saying don't segregate them.)

* We'd probably want [Reply] buttons by each one, so followup messages show in the correct event's forum.

* Could we have realtime updates?

* Do we want to keep WNBR photos off the front page?

* Not really forum, but related: We might want to show the most recent Shift List messages on the front page too.

* Maybe allow people to "follow" a given event.  Whenever the event is edited *or* a message is added to the forum, they'd receive email. Currently, only the event organizer receives email that way.

* Since we don't require people to sign in, this could be awkward. We'd need to prompt for their email address each time.  We could use a cookie to store it during a session, but we'd still want to prompt.

* Maybe add "follow these events" to the "Custom Pocket Reference" page (where you see a list of PP events and can put checkmarks by them).

* Use a checksum to discourage bogus signups (else this would be a way to spam somebody mercilessly).

* Each email message would need an "opt out" link -- either for that one event, or for all events.

* Emailing forum messages containing images is a bit tricky in PHP.

* Allow RSVP in the forum.

* Some organizers would prefer RSVP via Facebook.  Do we need to allow Shift RSVP to be disabled for specific events?  Note that not everybody is on Facebook, so a Shift RSVP might be a good alternative.

* If an event is an exception, I don't remember whether it gets its own forum, or continues to use the one from its generic repeating parent event.  It should probably use the generic one.

### INTERFACE WITH OTHER SOFTWARE

* Extend ppical.php to work year round, not just for Pedalpalooza.

* Make it use larger descriptions too.  Generally make it prettier.

* Interface with Glympse or BikeFunFinder -- location sharing software.

* Add a section to the event form making it easy to share the URL.

* BIG: Maybe show all currently active events on a single map?

* Hopefully Glympse has an API they could share.

* Allow events to be "liked" via Facebook.  This probably involves adding a simple and consistent way for people to add references to Facebook events.

* Integrate with a map -- Google Maps, OpenCycleMap.org, Tri-Met's Multi-modal map.

* We used to integrate with the ByCycle.org map.  The code is still there.  Google Maps' API is similar; I don't know about others.

* When adding an event, geocode the address to make sure the map can find it.

* Fix the Tri-Met links in detailed event listings -- they no longer recognize the "arrive by" parameter or the date/time.

* I had an interface to sync with the Wheelmen's calendar.  They were mildly enthusiastic about it at first (which is way more than I would expect from Wheelmen!) but then they lost interest.  Still,  I have an interface that can bring another calendar's events into the Shift calendar.  Can we do something with that?

### CLEAN UP THE CODE

* Can it be better organized?  This code is now about 9 years old and is evolved, more than designed.

* I already have PHP for library functions (as opposed to complete PHP pages) in an "include/" directory.

* There isn't much duplicated code.

* A lot of configuration settings are stored in include/common.php. It'd be nice if they were extracted into a separate text file, and we had a nice interactive editor to change them.  I started this but never quite finished it. (include/options.php)

* When entering an event's date, you should be able to specify the year.  (Currently, it is defined by the intersection of month, week in month, day of week, and day of month.)

* I stupidly made PHP arrays start with index 1, not 0.  Fix that.

* There is one administrator account, hardcoded.  Is it worth adding support for multiple administrator accounts and a database?

* The JavaScript could be *a lot* cleaner.  Maybe use jQuery since it adds cross-browser compatibility and is easy to retrofit into existing code.

* Lift the CSS and related images out to separate files/directories, so we can easily switch themes.

* Don't allow old events to be edited.  No rewriting history, please!

* For repeating events, this gets tricky.  You should still be able to edit future versions.  Maybe the "exception event" mechanism offers a way to do this cleanly?

* Currently, as Pedalpalooza approaches, I make a frozen copy of the previous year's calendar (independent of the database), change some constants, and tweak the database-dependent version of "viewpp*.php" for the new year.  It'd be nice to automate some of that.  Right now I'm the only person who can do it.

* There is only one annual festival: Pedalpalooza.  It'd be nice if we could support multiple festivals.  I envision implementing this by creating a multi-day event ("Pedalpalooza") flagged as a festival. A page similar to the "viewpp*.php" pages would be able to show the festival.

* The little icons at the top of each day in the Pedalpalooza calendars are hardcoded.  When I create a new Pedalpalooza view, I manually adjust those icons.  It'd be nice if they could be sort-of events, and shown automatically in both the PP view and the year-round view.

* Not quite the calendar, but related: Shift's front page automatically shows the Pedalpalooza calendar during May and June, and then hides it other months.

### ACCOUNTS, PRIVATE VIEWS

* This is an idea I've been kicking around for a long time, but haven't even begun to implement.

* Accounts would be optional; you can add an event to the Shift calendar without one.  But if your group adds a lot of events, then having an account could make it easier for you to manage them.

* Tie to Google and/or Facebook?  That would save people from having to remember yet another username/password.  But it should be optional.

* When you sign into your account, you're shown a list of your events, both upcoming and historic.  You can edit any upcoming events, and post messages to the forum of past or future events.  (Note that repeating events can make this a little messy.)

* You can upload a default image (e.g., your club logo) as the default image for all of your events.  You can still override it for each event though; this is just the default.

* You can also have a private view -- a separate URL that lists only your events, using your theme.  The idea here is that a group could use the Shift calendar for their own club events, and then they're also on the Shift calendar, spreading the bikey joy.

* Private events should also be allowed though.  No escaping that. Private events would show in the private view but not the larger Shift view.

* I've always viewed Shift as "neutral ground" for bike clubs. The calendar is available to everybody.  I see accounts and private views as a way to extend that slightly further.

* Allow one event to be used as a model for another.  Shawn Granton has been asking for this for years.  For example, Urban Adventure League has recently added the "Dead Freeways" ride to the Shift calendar for the 8th time, and Shawn has to meticulously recreate the details of the event each time.