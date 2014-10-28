Hacking on Azure - presenter's notes.

## 00 : PREP

1. Visual Studio running
1. Skype, Dropbox, etc, stopped.
1. Power > High Performance
1. On-access scan > Off
1. Un-mount drives that aren't needed.
1. All other apps off.
1. Superfluous Browser tabs closed.
1. Demo pages loaded.
    1. Jukebox 30 checker board
    1. Spotify Web API links
1. PowerPoint running
1. Presenter remote plugged in and switched on
1. Console default font size 28
1. PS default font size, properties font size 24
1. PS `cd D:\Daniel\Github\Hacking-on-Azure; cls`
1. Jukebox solution open.
1. Prime New Azure Portal
    1. Open Monaco
    1. Turn on Application logs

## 00 : SPLASH


## 00 : INTRO
 

## 05 : Node.js in Azure Websites

- Uses [iisnode](https://github.com/tjanczuk/iisnode), which hosts Node.js apps in IIS - why?
	- On Linux: NGINX + Node.js. On Windows: IIS + Node.js.
		- Reliability (process management, recycles when process dies, or app.js is updated)
		- Scalability (Multiple Node.exe processes per IIS Application.)
- What I prepared earlier:
	- Visual Studio 2013 Update 3
	- Web Essentials
	- [NTVS 1.0 beta 2](http://nodejstools.codeplex.com/)


## 10 : DEMO - Node.js + NTVS + Azure Websites (15)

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
- _Now can publish to Azure using Web Publish or Github deploy_


## 25 : SPOTIFY WEB API (10)

- It's not the Desktop API (SpotifyLib). Web API released in June 2014
- [https://developer.spotify.com/web-api/](https://developer.spotify.com/web-api/)
- API Endpoint reference > Search Artist > Try in Web Console
- Postman - Get artist using ID from web console
- Only thing you can't do with the Spotify Web API is play fill tracks :\	
- [Xbox Music API](http://music.xbox.com/Developer) (released July 2014) promises to allow playing of full tracks (you must apply) and is (apparently) monetised through an Affiliate program.
	- [GET /artists](http://msdn.microsoft.com/en-us/library/dn546680.aspx)
- [Thirtify](http://lab.possan.se/thirtify)

## 35 : Jukebox 30 (10)
- (Start up 4 Chrome instances, new Jukebox, checkerboard synced players)
- Demo app is a Jukebox-style Radio app plays a random track from a playlist on multiple web clients. It uses socket.io to keep the players in sync so that
  Alice and Bob and their friends can enjoy the same track at the same moment in time.
- Because of the Spotify limitation on playing full tracks, only the 30" previews are used, hence _"Jukebox 30"_.
	- This also keeps the demo simple as no authentication is needed to play 30" previews, and I can avoid complex playhead syncronisation logic.
- Architecture
- "New" Azure Portal
    - Streaming logs
    - Console
    - Webtests
    - Monaco


## 45 : Queue Storage, WebJobs
- [About Azure Queue Storage](http://azure.microsoft.com/en-us/documentation/articles/storage-dotnet-how-to-use-queues/)


## 45 : WALKTHROUGH: Queue Storage, WebJobs (10)

- Queue Storage in Node.js
    - POST /api/jukeboxes/:id/tracks
    - api.js > importPlaylist()
    - queuestorage.js > createMessage()
- WebJobs SDK
    - Jukebox.WebJobs.exe
    - `JobHost.RunAndBlock()`
    - `QueueTrigger` replaces lines of code
        - polls queue with exponential backoff strategy
        - logs to a dashboard (Kudu)
        - Poison message handling -> poison queue
    - WebJob is deployed with the website 
        - (_there is a trick for that_) Publish wizard DNG
- GOTCHA: MaxPollingInterval (!) 
	- [Defaults to 10 mins](http://azure.microsoft.com/blog/2014/08/21/announcing-the-0-4-0-beta-preview-of-microsoft-azure-webjobs-sdk/)


## 55 : WALKTHROUGH: Express API, Table Storage (10)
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


## 65 : OUTRO
- Recap


## 70 : Questions?
