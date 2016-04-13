Welcome to the 350map.org wiki!

Trello board: https://trello.com/b/fJtwIvhs/350map


Original Codebase: https://github.com/350dotorg/350map.org

Within that, just about everything is in https://github.com/350dotorg/350map.org/blob/gh-pages/js/script.js, plus https://github.com/350dotorg/350map.org/blob/gh-pages/js/script.js, plus https://github.com/350dotorg/350map.org/blob/gh-pages/index.html

Front end: https://www.350map.org/ (which gets embedded in pages like 350.org/map -- <iframe src="https://www.350map.org/"> -- with some query string parameters to control behaviors)

Data spreadsheet: https://docs.google.com/spreadsheets/d/1FW0GW7YQjY_9_wVf1XGKkpqImaHGuGpIgOt13aCp1qY/edit#gid=1 (this is not the "production" spreadsheet, so feel free to edit -- note that if you want to make another new copy from this one, there are a few minor hoops you'll need to jump through)

Actionkit event data samples:

https://act.350.org/event/break-free-world/?template_set=json_nearby_events&jsonp=myCallbackFunctionName (note: use &jsonp, not &callback)

https://act.350.org/event/peoples-climate-plan-actions/?template_set=json_nearby_events

-- note that we don't currently have a machine-readable list of all active event campaigns, so there's no single index of all of the URLs like the above.

User guide: https://docs.google.com/document/d/1iff-c_S7noKLkpwNW5n4XmqkhrEvRV1dmqqW3vns5x8/edit?usp=sharing

Documentation of options for embedding a map: https://www.350map.org/embed.html