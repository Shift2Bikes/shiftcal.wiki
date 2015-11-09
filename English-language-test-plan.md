# overview

We don't have any automated testing set up yet, but we do know the basic range of situations that the code should work with, and it's small enough that we can describe it in a single web page. If you want to verify that your display or event entry code works right, here is the world of potential situations you should test.  Each section is written in my best bet at an "ordered from most to least important" order.  **Viewing** is more common than **posting** is more common than **other**.

# event viewing

- can you view an event from the DB?
- does your viewer handle recurring events?
- does your viewer handle events with and without images included?
- does your viewer handle events that occur across date borders (11pm-2am)?
- does your viewer support all event fields as described in https://github.com/ShiftGithub/shiftcal/blob/master/setup/testdata.sh ?  As an example, does it somehow show events as family friendly/general audience/adult only, and respect the hide contact details settings?


# event posting

- can anyone submit and edit an event?  (might be in separate forms in a different viewer than we have now)
- does your event poster have all the fields from all 3 versions of the current posting (effectively, allow filling out of each of the fields listed in https://github.com/ShiftGithub/shiftcal/blob/master/setup/testdata.sh )
- do your events come out of the JSON (quasi-API) view at this URL looking like other events (eg have a fully qualified date and other fields that are sensible)?  

http://shiftbikes.org/cal/viewjson.php 

You might want to ask [chris](mailto:gently@gmail.com) to verify the following are working as expected:

- pedalpalooza event export
- pedalpalooza event organizer info export
- admin event editing