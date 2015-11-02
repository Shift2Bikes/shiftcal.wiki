#Some Ideas for changes to the calendar#

##Engaging contributors to the source code##
* Advertise to users the fact that they can make changes themselves to the source code and add link to https://github.com/ShiftGithub/shiftcal on the landing page

##Social integration##
(@snaptortoise has done some of this work)
### facebook "cooperation" ###
* need to discuss direction further, but didn't seem to be big pushback on optional integration with FB etc (shiftcal fully usable without account but data can flow between)
* single page event view to link from FB - ***using the forum page for now***
* forum single-event page view has meta tags that are "facebook friendly" ***George has done this***
* FB link field in shift cal event - **add to database, submission forum, forum single-event page**
* FB "like" and "number of attendees" button on events
* event leads to FB autopost-post-on-shift-page?

### do we need anything for twitter or other social networks?  bikefunfinder, glympse, etc?###
* google/facebook "login" (optional) ?

## event enhancements
* add some optional fields to events DB:
    * distance
    * FB event link 

## misc suggestions ##
* google maps API and/or integrate w/Trimet
* highlight forum link ***George's work to make "title link to forum" was a good start***
* enhance search:
     * filtering, promote search button to primary place on page
     * add more fields from current DB (see @annanuxol's pull request for how-to: <https://github.com/ShiftGithub/shiftcal/pull/12>
     * add fields we add to DB in future
* enhance event view:
     * more icons (?)
* mobile app?  (momoko as lead?)

## back-end stuff ##
* regular backups ***chris has set these up***
* security audit
* scratch server that we can all share 
    * set up amazon tiny VM? 


## architecture
* framework changes **@tommctighe has started this**
* mobile friendly **may be free with Tom's changes**