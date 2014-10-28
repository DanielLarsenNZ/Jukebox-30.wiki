Hacking on Azure - presenter's notes.

## 00 : SPLASH

## 05 : INTRO
 
## 10 : Node.js in Azure Websites

- Uses [iisnode](https://github.com/tjanczuk/iisnode), which hosts Node.js apps in IIS - why?
	- On Linux: NGINX + Node.js. On Windows: IIS + Node.js.
		- Reliability (process management, recycles when process dies, or app.js is updated)
		- Scalability (Multiple Node.exe processes per IIS Application.)
- What I prepared earlier:
	- Visual Studio 2013 Update 3
	- Web Essentials
	- [NTVS 1.0 beta 2](http://nodejstools.codeplex.com/)

## 15 : DEMO - Node.js + NTVS + Azure Websites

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

		
## 25 : SPOTIFY WEB API

- It's not the Desktop API (SpotifyLib). Web API released in June 2014
- [https://developer.spotify.com/web-api/](https://developer.spotify.com/web-api/)
- API Endpoint reference > Search Artist > Try in Web Console
- Postman - Get artist using ID from web console
- Only thing you can't do with the Spotify Web API is play fill tracks :\	
- [Xbox Music API](http://music.xbox.com/Developer) (released July 2014) promises to allow playing of full tracks (you must apply) and is (apparently) monetised through an Affiliate program.
	- [GET /artists](http://msdn.microsoft.com/en-us/library/dn546680.aspx)
- [Thirtify](http://lab.possan.se/thirtify)

## 35 : Jukebox 30
- My goal is to build a demo app that goes beyond "Hello World" and Azure Websites 101, because this way I will try harder to get the technology to achieve
  what I want "as a user".
- Demo app is a Jukebox-style Radio app plays a random track from a playlist on multiple web clients. It uses socket.io to keep the players in sync so that
  Alice and Bob and their friends can enjoy the same track at the same moment in time.
- Because of the Spotify limitation on playing full tracks, only the 30" previews are used, hence _"Jukebox 30"_.
	- This also keeps the demo simple as no authentication is needed to play 30" previews, and I can avoid complex playhead syncronisation logic.
- *Feature map*
- *Architecture*
		
## 40 : Express API, Table Storage
- Anatomy of an API call implemented in Express
- List Jukeboxes
- [Fiddler: Observe GET /api/jukeboxes]
- Postman: Call /api/jukeboxes
- NTVS: Debug with breakpoint in app.js and explore:
- jukeboxservice.js
+ tablestorage.js
	- Mapping "entries" to "entities"
	- When querying, there is no order by, but results are sorted by Partition Key, then Row Key.
	- [Properties with default values are dropped.]


## 50 : Queue Storage, WebJobs

- WebJobs SDK
- Table Storage
- GitHub deploy
	- Project=Jukebox.Web (Kudu)
		- [use .deployment file](https://github.com/projectkudu/kudu/wiki/Customizing-deployments)
- Deploying WebJobs (App_Data folder/)
	- Publish wizard DNG
	- Post-build step
- [[Logging](http://blog.amitapple.com/post/2014/06/azure-website-logging/)]
- MaxPollingInterval (!) 
	- [Defaults to 10 mins](http://azure.microsoft.com/blog/2014/08/21/announcing-the-0-4-0-beta-preview-of-microsoft-azure-webjobs-sdk/)


## 60 : OUTRO
- Recap


## 65 : Questions
