Welcome to the ScheduleMe wiki!

Schedule me is an android app that will pull information from your and your friend's google calendars, and will use this to plan events.

**Beginnings of ScheduleMe** 

Planning events between people is hard. Doodle polls are what is primarily utilized, however, all the entries can be tedious. Google Calendar is a great way to organize your own events, but is hard to utilize between multiple people. Our app was designed to combine the two, compare a group of friend's google calendar events and calculate the times when they are free.

**Current State**

This app can currently pull your information once you sign into your gmail account, and access friends that you have stored in a friends list, and your current google calendar events. You can then either create a quick event, and write an event to your google calendar, or create a group event. You can choose a day, a list of friends, and a meeting duration, and the app will return a list of hours that comply to everyone's schedule.

**How We Did It**

We pull everyone's events and sort it in a list. We iterate through the list and see if we can fit a meeting in between one meeting and the next. We add all the possible time slots and display them to the user. Google Calendar Api is used to access all of the data, with Google login, to access all of these events, and MongoDB stores events, and pending events.