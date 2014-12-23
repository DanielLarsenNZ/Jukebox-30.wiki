# More Presenter's notes

These are notes cut from the standard one-hour presentation.

## Express API
- Anatomy of an API call implemented in Express
- List Jukeboxes
- [Fiddler: Observe GET /api/jukeboxes]
- Postman: Call /api/jukeboxes
- NTVS: Debug with breakpoint in app.js and explore:
	- Node.js + Express
		- Routing
		- API, req/res, req.params
		- [module.require, module.exports](http://fredkschott.com/post/2014/06/require-and-the-module-system/)
		- [error-first callbacks](http://fredkschott.com/post/2014/03/understanding-error-first-callbacks-in-node-js/)
		- jukeboxservice.js
		- tablestorage.js


## New Azure Website

- New Azure Website
	- Free Website
	- Turn off PHP
	- Turn on Websockets (if using socket.io)
	- Edit in Visual Studio
		- Bugs
			- https://github.com/projectkudu/kudu/issues/1344
			- http://social.msdn.microsoft.com/Forums/azure/en-US/b0bda8aa-c89a-464f-b8c4-bdb523662012/edit-in-visual-studio-online-http-error-5001001?forum=windowsazurewebsitespreview
	- App Settings
		- Spotify keys
		- Storage keys
	- Application Logging (File System) On (12 hours)
- New Storage account
- GitHub
	- Deploy
- Feature map.
- Architecture
	- Scale, performance, resilience
- Queue Storage
- Azure Storage Explorer
- Streaming logs
	- Turn on File logging - Information level
- Socket.io and Angularjs - http://www.html5rocks.com/en/tutorials/frameworks/angular-websockets/


###	PRICING
- Free website
- HTTP/1.1 403 Site Disabled
- Shared website = $13/mo => 18/mo (+33%) (custom domain name, auto scale)
- Basic website w/ Always On = $72/mo
- Standard Scheduler = $18/mo (1 min)
- Web Role (Cloud Service) = $19/mo

##	GIT & GITHUB
- git stash is your friend - http://git-scm.com/docs/git-stash

## WebJobs

- GitHub deploy
	- Project=Jukebox.Web (Kudu)
		- [use .deployment file](https://github.com/projectkudu/kudu/wiki/Customizing-deployments)
- Deploying WebJobs (App_Data folder/)
	- 
	- Post-build step
- [[Logging](http://blog.amitapple.com/post/2014/06/azure-website-logging/)]
