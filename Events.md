1. [Event Archive](#event-archive)
1. [Event View](#event-view)
1. [Event Locations](#event-locations)
1. [Adding an Event](#adding-an-event)
1. [Managing Categories](#managing-categories)
1. [Badges](#badges)
1. [Recurring Events](#recurring-events)
1. [Misc Details](#misc-details)

---

# Event Archive 
The archive view is shown on the "/events" page as well as Ministry and Campus pages. The archive will display the event thumbnail, a trimmed description, and some event details with a "read more" button.

**Events Page** -
All events will display on the "/events " page.
* controller: event-archive.php
* view: event-archive.twig

**Ministry Pages** -
Events tied to a category will be displayed on ministry pages. For example, an event might be created and selected as a  "Mens" category event. While editing a ministry page, there is a field to pull in custom categories for events. On the Men's Ministry page, the "Event Categories" field should include "Mens".
* controller: page-ministry.php
* view: ministrypage.twig

**Campus Pages** -
Events only with the category "Homepage" will be displayed on the campus home pages. These events will sort "featured" first.
* controller: page-campus.php
* view: campusVENT VIEW.twig

--

# Event View
This is the view when you click on an event in the archive. A "single view" if you will. 

This view will interpret all of the info you add in the event back-end and display it. If the optional info is not input, the event post will ignore those pieces.

--

# Event Locations
There are 2 choices for event locations. 
* On Campus
* Off Campus

The default is off-campus. You can search for locations in the "search for a location" input field. This can be either the name of the location like "Bayside Church", or an address. 
_Note: If you do search by location name and the pin gets populated successfully, click the location icon next to the populated title. This is needed to include the address in the event._

By selecting "On Campus" in the event editor, you can choose an on-campus location in the dropdown. 

_NOTE: If the location map is displaying an 80% width gray bar over it, just resize your browser window and it should fix itself._

These locations  are managed through a custom taxonomy called "locations". This is an event-only taxonomy. Navigate to Events > locations in your dashboard to add/remove or edit the locations. 
Locations have 3 important fields:
* Title (The regular title field)
* Coordinates (field marked as such)
* Address (field marked as such)

If you select an on-campus location, the event view will display your custom map with a zoomed in view. If off-campus is selected and a location has been chosen, a nearly identical map with a zoomed out view will be displayed.

Note: A meta box in the sidebar may display in your event editor called "Locations". This can ignored. Locations are associated through the "on-campus" dropdown only.

--

# Adding an Event
1. Navigate to the campus hosting the event. (Or simply log in if your user isn't a Super Admin)
2. Find "Events" in the Admin dashboard left sidebar. Under this, select "Add New"
3. Add title as well as mandatory fields such as dates and description.
4. (Recommended) Add additional fields such as location, video, registration call to action.
5. Add Ministry category this event belongs to.

--

# Managing Categories
As stated above, events tied to a category will be displayed on ministry pages.

You can add categories while you're creating/editing event posts, or you can manage categories through Events>Categories in the Admin dashboard.

Ministries connect themselves to their events by editing the "Event Categories" field in the Ministry page editor.

--

# Badges
Badges can be added from Event posts to display on the home page.

There is a separate Meta Box on each Event post editor for Badges. Check the [Badges documentation](https://github.com/bamboocreative/baysidechurch/wiki/Badges) for more info.

--

# Recurring Events
Recurring events are added just like standard events, with the addition of activating the "Recurring Events Options" box below the "event fields" in the event editor.

> Note: You can monitor all system tasks(CRON jobs) by navigating to TOOLS>Crontrol in the WP dashboard. Weekly and EOW(Every Other Week) events are set up as 1 tasks, but Custom Pattern events are set up as 1 task for each occurrence. If you need to delete a "bs_repeat_event" or "bs_repeat_custom_event" task(tasks are usually automatically deleted), just click the "delete" button. If you run tasks manually, be sure to refresh your event editor page as well to avoid duplicate tasks.

There are 3 types of recurring events: Weekly, Every Other Week, and Custom Pattern.

#### Weekly and Every Other Week Events 
* Weekly events occur every single week at the same time. _Example: My small group meets every Wednesday at 8:00pm._
* Every Other Week events occur every other week at the same time. _Example: Our youth leaders meet every other Tuesday at 7:00pm._

When you save/update your weekly/EOW events, there is a task that is set up in the system. This task runs at the end date for the event. When this task runs, it updates the start & end dates of your event to the next occurrence. _Example: My start date is (8/1/14@5:00pm) and my end date is (8/1/14@8:00pm). At (8/1/14@8:00pm), the system task will run. If the event is weekly, the new dates will be (8/8/14@5:00pm - 8/8/14@8:00pm). If the event is EOW, the new dates will be (8/15/14@5:00pm - 8/15/14@8:00pm)_

The **Repeat Until** field exists for recurring events to have an expiration date. You should set this date to the day after your last event occurrence(Any time is ok). For example, If my recurring event stops at the beginning of Summer, and my last event ends 6/10/14@8:00pm, I will set my **Repeat Until** date for 6/11/14@12:00am. After the last event date, the system task will fall off & your event will remain in the Wordpress database.

#### Custom Pattern Events

* Custom Pattern events have some other pattern for recurrence. _Example: Pacesetters meet August 5th @ 5:00pm, August 19th @ 7:15, and August 30th @ 8:00pm_

Custom Pattern Events are added with a repeater field of dates. You can add as many as you need(for system speed, you should limit this to ~10).
* For the example above, you should set the start date of the event to (8/05/14@5:00pm) and the end date to (8/30/14@10:00pm). The website will display a span of dates: Aug 5 - 30, 2014
* Each custom "date" should be start date of that event occurrence.
* For the example above, the custom dates would be (8/05/14@5:00pm),(8/19/14@7:15pm), and (8/30/14@6:00pm). Once these dates hit, the system task will update only the "Start Date" of your event to the next occurrence. 

--

# Misc Details
* To hide an event from archives, choose "hidden" as an event category.
* At the moment, the support for cross-campus events is sparse.