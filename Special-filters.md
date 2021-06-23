## Special filters
This is a list of special uBlock Origin filters you can use. Most of these are too specific to be put into a filter list, so they are just listed here:<br/>
### Hiding comments on Google Meet
`meet.google.com##div.GDhqjd:has-text([text])`
### Hiding DuckDuckGo results
_Please tell me if there is a better way to hide DDG results; this is just the one I found via the Element Picker_ <br/>
`duckduckgo.com##.links_deep.links_main.result__body:has-text([text])`
### Hiding Google results
_Please tell me if there is a better way to hide Google results; this is just the one I found via the Element Picker_<br/>
`www.google.com##.tF2Cxc:has-text([text])`

### Preventing unload prompts (any site)
`[siteyouwantpopupsblockedon.com]##+js(aopw,window.onbeforeunload)`

### Block use of `window.name`
`[sitewhoabuseswindow.name]##+js(aopr,window.name)`

### Change the selection color
`[website]#$#* ::selection {color:[newcolor] !important}`<br>
If you want it to apply to all websites, use `*#$#* ::selection {color:[newcolor] !important}`.<br>
Replace `[newcolor]` with the color (i.e. red) and `[website]` with the website (i.e. example.com).
