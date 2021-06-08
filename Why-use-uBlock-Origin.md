Please note that I have no affiliation to the developer of uBlock Origin
### Why block ads?
Ads are annoying, and consume large amount of space on pages. Some ads even prevent access to the real content. They also use a lot of bandwidth, making pages load slower. 
### But adblocking is stealing, right?
Short answer; no. Unless you buy the product the ads are advertising, and unless you do that by clicking on the ad, that ad brought no money anyway. Based on that, it is stealing to not click on the ad, yet almost no one clicks on every ad on every site and even fewer make that argument. <br/>
Also, in reality, ads are stealing from you; they are stealing your attention to get you to buy something you don't want, they are stealing your data and tracking you across the internet, and they are stealing your bandwidth and CPU to do that. 
### Why uBlock Origin, not AdBlock Plus
1. AdBlock Plus lets websites show ads for money - so basically it is a _selective adblocker_. uBlock Origin does not, and aims to block all ads.
2. uBlock Origin supports advanced adblocking by safely allowing filter lists - lists of rules used to block ads and trackers - to modify how webpages work
3. uBlock Origin is better at disarming anti-adblock warnings and avoiding site breakage
4. You can use most or all of the filter lists (the things that tell your adblocker what to do) from AdBlock Plus in uBlock Origin, and some are included by default. Plus, uBlock Origin comes with its own lists (General filters, Malware and phishing filters, tracking protection, anti-crypto miners, unbreak) plus other external filters (URLHaus for malware protection, Peter Lowe’s Ad and tracking server list) which are not used in AdBlock Plus
5. AdBlock Plus _does not_ allow an entire webpage to be blocked
I tried adding a filter to block a domain - in this case it is just example.com, but in reality it could be an adware/malware site:<br>
<img alt="an example.com filter in AdBlock Plus" src="https://raw.githubusercontent.com/iam-py-test/my_filters_001/main/wiki/example-filter-abp.jpeg" width="600px"><br>
However, this _still_ allows me to visit `example.com`.<br>
In uBlock Origin, adding `example.com` to my filters shows a block page:<br>
<img alt="uBlock Origin preventing me from visiting example.com" src="https://raw.githubusercontent.com/iam-py-test/my_filters_001/main/wiki/uBlock%20Origin%20Block%20page.jpeg" width="650"><br>
If that had been a malware/phishing page - and I added an malware domain blocklist to AdBlock Plus - it would have _still_ allowed me to visit it and it still could infect me with ransomware.<br>

### Why should my adblocker block websites? My antivirus/browser/firewall/browser-extension does that already
Even if you do not care about blocking malware websites with uBlock Origin, it still helps to be able to block sites which are entirely ads or which are used for tracking redirects. <br>
Also, you will find that uBlock Origin will work together with your antivirus, as it uses its own malware/phishing blocklists. There are many scam sites that _are not_ blocked by antivirus extensions and firewalls which uBlock Origin blocks _by default_. 


### What if _I_ want to control what uBlock Origin does?
uBlock Origin lets you control uBlock Origin via 4 things;
1. External filters - which can be turned on/off
2. Your own static filters - which can be added via the _my filters_ tab *
3. Custom filters (like mine and @DandelionSprout's)
4. If you are in _Advanced User Mode_, you also can use the popup to block or allow _anything_

### This sounds too good to be true...
uBlock Origin does sound too good to be true, but it is real and you can trust it. <br>
_All_ of its source code has undergone review by Mozilla, Google, and Microsoft, and is all [posted on GitHub](https://github.com/gorhill/uBlock) (the website you are on now) so anyone can look over it. If it was doing bad things behind your back, someone would know. Also, uBlock Origin _even_ lets you see its own network requests (to GitHub to update its filters - of course it could lie but if it did, someone would know).<br>
uBlock Origin also _has no home server_; it only has GitHub, and that is owned by Microsoft. <br>
I have used uBlock Origin across several devices and have studied its source code (via devtools and via GitHub) and have yet to have found evidence that its doing anything other than what Raymond Hill - its developer - says it does.


### Can't I just use my HOSTS file?
[HOSTS files](https://en.wikipedia.org/wiki/Hosts_(file)) are great tools for set-in-stone device-wide blocking of a domain. However, they have several problems:
1. On almost any OS, you need ROOT access to modify it, which means you need to `sudo` it every time you need to modify it. If you don't have root access, you can not use your HOSTS file. uBlock Origin does not require root access.
2. Things can not be blocked by url/type. With a HOSTS file, if you wanted to block `example.com/adsyouwanttoblock.js`, you need to block example.com, preventing you from using that website. That is ok for hosts used only for ads (in this example, `ads.example.net`), malware, or spyware (i.e. `googleanalytics.com`), but not ok for hosts where there is _some_ content you want. uBlock Origin lets you block `example.com/adsyouwanttoblock.js` without blocking example.com via a rule like `||example.com/adsyouwanttoblock.js$all`. Also, you can block all images from example.com without blocking `example.com/iamhelpful.js`
3. You can not block something only on a certain domain. This means that if you needed to block `script.example.net` on example.com because it was used for tracking, but don't want to block it on `example.net` because it breaks that page, you could not do it. That is possible with uBlock Origin.
4. You can not unbreak things easily. In uBlock Origin, you can unbreak things via a static filter (i.e. uBlock Origin unbreak), via `my filters`, or (if in advanced user mode), via a local `noop` (local means only on the current page, `noop` means it undoes your filters but not the static filters).
<br> In advanced user mode, you even can do the `control` key twice and allow something past _all_ filters.
 <br>
In my opinion, HOSTS files are good for domains which you never want requested (i.e. malware domains), but uBlock Origin is better for everyday use. <br>
You also can use them together, which is what I have done for a while now. <br>

### This sounds like an ad. Can I block it in uBlock Origin?
Yes, by adding `||github.com/iam-py-test/my_filters_001/wiki/Why-use-uBlock-Origin%3F$document,popup` to the _my filters_ tab.

<br><br>

\* See this great guide by [@DandelionSprout](https://github.com/DandelionSprout) - https://github.com/DandelionSprout/adfilt/blob/master/Wiki/SyntaxMeaningsThatAreActuallyHumanReadable.md
