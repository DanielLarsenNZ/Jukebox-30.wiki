Hacking on Azure

00	SPLASH
	- https://github.com/DanielLarsenNZ/Hacking-on-Azure

05	INTRO
	- 

010 Node.js in Azure Websites
	- Uses [iisnode](https://github.com/tjanczuk/iisnode), which hosts Node.js apps in IIS - why?
		- On Linux: NGINX + Node.js. On Windows: IIS + Node.js.
		- Reliability (process management, recycles when process dies, or app.js is updated)
		- Scalability (Multiple Node.exe processes per IIS Application.)
	- What I prepared earlier:
		- Visual Studio 2013 Update 3
		- Web Essentials
		- NTVS 1.0 beta 2 - http://nodejstools.codeplex.com/

015	DEMO - Node.js + NTVS + Azure Websites
	- New Project > JavaScript > Node.js > Azure Express Application
		- Gotcha: Turn off intellisense for Node.js editor.
		- Observe a web.config file for iisnode
		- Run node.exe from console
		- Run Project in debug
		- AppSetting gotchas
			- Env vars don't show up in watch.
			- App.config appSettings aren't available (use dotenv)
	- Start up Postman
	- GET /api/scouts/ - 404 not found
	- Implement /api/scouts/
	- Postman GET /api/scouts/ - 200 OK
		- _Can save in a collection and run automatically using Newman_
	- _Now can push to Github for deploy to Azure - has everyone seen this?_
		
025	SPOTIFY WEB API
	- It's not the Desktop API (SpotifyLib). Web API released in June 2014
	- https://developer.spotify.com/web-api/
	- API Endpoint reference > Search Artist > Try in Web Console
	- Postman - Get artist using ID from web console
	- Only thing you can't do with this API is play fill tracks :\	
	- http://music.xbox.com/Developer
		- Xbox Music API (released July 2014) promises to allow playing of full tracks (you must apply) and is (apparently) monetised through an Affiliate program.
		- [GET /artists](http://msdn.microsoft.com/en-us/library/dn546680.aspx)
	
	HERE
	
035 JUKEBOX.WEB
	- Node.js
	- NTVS
	- Postman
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

???	TABLE STORAGE
	- When querying, there is no order by, but results are sorted by Partition Key, then Row Key.
	- Properties with default values are dropped.
		
205	JUKEBOX.WEBJOBS
	- WebJobs SDK
	- async/await
	- Table Storage
	- GitHub deploy
		- Project=Jukebox.Web (Kudu)
			- use .deployment file: https://github.com/projectkudu/kudu/wiki/Customizing-deployments
	- Deploying WebJobs (App_Data folder/ )
		- Publish wizard DNG
		- Post-build step
	
	- Logging
		- http://blog.amitapple.com/post/2014/06/azure-website-logging/
	
	- MaxPollingInterval (!) - defaults to 10 mins - http://azure.microsoft.com/blog/2014/08/21/announcing-the-0-4-0-beta-preview-of-microsoft-azure-webjobs-sdk/
	
	PRICING
	- Free website
	- Shared website = $13/mo => 18/mo (+33%) (custom domain name, auto scale)
	- Basic website w/ Always On = $72/mo
	- Standard Scheduler = $18/mo (1 min)
	- Web Role (Cloud Service) = $19/mo

???	GIT & GITHUB
	- git stash is your friend - http://git-scm.com/docs/git-stash
	
	
	
210	OUTRO
	- Recap
	- What I didn't talk about
		- New Relic
		- Newman
		- Kudu ***
		- CoreCLR, OWIN, Density
		- Edge.js
		- Azure costs
		- Visual Studio Monaco ***
		- Lean
	- Azure is changing the way we reason about code.
	- Spotify, Xbox Music and services like it are an opportunity. Music has utility
	- OSS is the future.
	
LINKS
	[1]. 
	
CREDITS
	[1]. 

MORE
	Application Insights SDK API: http://msdn.microsoft.com/en-us/library/dn495445.aspx
	Application Insights for Node: https://www.npmjs.org/package/applicationinsights https://github.com/Microsoft/AppInsights-node.js
	Angular multi-view routing: https://docs.angularjs.org/tutorial/step_07
	IE caching "bug": http://stackoverflow.com/questions/16098430/angular-ie-caching-issue-for-http