At the 2018-03-03 work session, a short list of improvements were identified for the existing calendar (aka "fun cal") for Pedalpalooza 2018. 

## List view

Improve the existing list view so that we no longer need the similar-but-slightly-different Pedalpalooza-specific view. 

1. Add a date strip above the list 
    * Shows 5 days of rides: today + next 4 days 
      * During PP, this will still be 50+ rides. Generally 10-15 rides on weekdays, 20-25 on weekends. 
    * Sticks at the top of the view when you scroll down 
    * Selecting a day in the date strip scrolls the view to that day 
    * When you reach the end of the list and load more rides, it updates the date strip with the next set of dates
2. For each ride in the list, display some additional attributes in the collapsed summary view 
    * Add location 
      * replaces Vancouver blue color-coding
    * Add ride leader
    * Add image thumbnail, if present 
    * Add a text tag for ride type 
      * replaces (or augments) green/red color-coding 
      * omit for General rides; only show for Family-friendly or Adult Only (21+)
      * links to explanation modal 
    * Expanded ride detail view stays the same, aside from any changes needed to align with the list view
3. Replace the large PP heading with a smaller PP banner
    * Banner links to a separate page (or opens a modal containing) the full info 
    * This banner will be hidden until PP is near/happening 
    * PP-specific URLs (pedalpalooza.org, /fun/pedalpalooza) just link to the regular list view, since the PP info will be present 
4. Add a date picker to the date strip
    * Opens a month-like date grid 
      * not strictly a month; show however many weeks are necessary to cover PP (typically 5)
    * Dates with special events (kickoff, WNBR, etc.) are marked/highlighted in some way. If there is a bit for this in the db, great. But if not, we can just manually mark those dates for PP 2018. There are only a handful. 
    * Full-screen on mobile; reasonably large but not full-screen on larger screen devices 
    * Selecting a date closes the date picker and sets the selected day as the first day in the date strip
5. Accessibility fixes
    * see Josh (carrythebanner) for details

## General bug fixes
* Page scrolls horizontal just a bit; fix layout to eliminate 
  * https://github.com/Shift2Bikes/shiftcal/issues/142
* Fix broken icons after using Shift home link
  * https://github.com/Shift2Bikes/shiftcal/issues/141
* Look into jittery behavior with existing date picker
  * need to file an issue

## Add Event

TBD. Our primary focus will be on the experience of browsing rides, not creating them. But it's still worth a little time seeing if there are small, high-value improvements we can make to the Add Event process. 