### Share your favorite Shortcuts with the community and browse shortcuts shared by you all.

Sharecuts is written in Swift and it uses the <a href="https://vapor.codes" target="_blank" title="Vapor Server-Side Swift Development Framework">Vapor</a> framework. Shortcuts itself is developed by Apple. If you would like to install it on your own iOS device request an invitation through <a href="https://developer.apple.com/download/" target="_blank">Apple Developer Downloads</a>. 

**Note:** You must be a registered Apple Developer to be invited and use the Shortcuts app.

# Production Stack

The app is hosted on a Mac Mini in <a href="https://macstadium.com" target="_blank">MacStadium</a>, running macOS High Sierra. It uses PostgreSQL as its database and <a href="https://www.backblaze.com/b2/cloud-storage.html" target="_blank">Backblaze B2</a> to store the shortcuts files.

In production, the app listens on a local port and is started by a launch daemon, to expose the app to the internet, Nginx is used as a proxy. All access to the website and API goes through <a href="https://cloudflare.com" target="_blank">CloudFlare</a> which is used as a DNS provider, cache, CDN and to protect the app from abuse.

# Setting Up The Development Environment

### Develop Sharecuts with the following recommended environment:

## Operating System
Sharecuts is developed on **macOS High Sierra 10.13**. macOS Mojave 10.14 is not recommended *(yet)*.

Swift development is also available for <a href="https://swift.org/download/" target="_blank" title="Swift for Ubuntu">Ubuntu</a> and <a href="https://swiftforwindows.github.io/" target="_blank" title="Swift for Windows">Windows</a>. We can't verify if those work however and can't provide support.

## IDE / Editor
The core project is developed with <a href="https://developer.apple.com/xcode/" target="_blank" title="Xcode 10 for macOS">Xcode 10</a> in conjunction with <a href="https://docs.vapor.codes/3.0/getting-started/toolbox/" target="_blank" title="Vapor Toolbox for Swift">Vapor's Toolbox</a>.

Prefer to use your own editor? <a href="https://github.com/RLovelett/vscode-swift" target="_blank" title="Swift for Visual Studio Code">Visual Studio Code</a>, <a href="https://github.com/johncsnyder/SwiftKitten" target="_blank" title="Swift for Sublime Text">Sublime Text</a>, and <a href="https://theswiftwebdeveloper.com/using-atom-for-web-development-with-swift-6ab42ac415c2" target="_blank" title="Using Atom for Web Development with Swift">Atom</a> support Swift as well. There's probably more.

## Swift
Sharecuts started on and supports <a href="https://swift.org/download/#snapshots" target="_blank" title="Swift v4.1.2">Swift 4.1.2</a>. <a href="https://swift.org/download/#snapshots" target="_blank" title="Swift v4.2">Swift 4.2</a> is now recommended.

**Note:** <a href="https://github.com/kylef/swiftenv" target="_blank">SwiftEnv</a> is great for when you work on projects that require different versions of Swift.

## Database
Sharecuts utilizies <a href="https://www.postgresql.org/" target="_blank" title="PostgreSQL">PostgreSQL</a>, a highly advanced open source relational database. A base database file is not provided so no items (sharecuts) will appear on your local server.

**macOS**  
Setup a PostgreSQL server with <a href="http://postgresapp.com" target="_blank" title="Postgres.app Server Application for macOS">Postgres.app For Mac</a>. <a href="https://eggerapps.at/postico/" target="_blank" title="Postico - PostgreSQL Management Application for macOS">Postico</a> is a great GUI app for managing your database.

**Ubuntu *or* Windows**  
Give <a href="https://www.postgresql.org/" target="_blank" title="PostgreSQL - The World's Most Advanced Open Source Relational Database">PostgreSQL</a> a visit for download and installation instructions.

**All Platforms**  
<a href="https://www.pgadmin.org/" target="_blank" title="pgAdmin PostgreSQL Database Administrator">pgAdmin</a>, a management web app, is available for almost every operating system.

## Environment Variables

A `.env` file should be placed in the app's working (root) directory to configure some aspects of the app. Here's a brief explanation of the environment variables:

`DB_HOST`: The Postgres database host (required)  
`DB_PORT`: The Postgres database port (required)  
`DB_USER`: The Postgres user name (required)  
`DB_NAME`: The Postgres database name (required)  
`DB_PWD`: The Postgres password (optional, default is empty in development)  
`MASTER_KEY`: The master API key that can be used to perform administrative tasks such as creating new users (optional, there's a default key for development that can be found in `configure.swift`)  
`B2_BUCKET_NAME`: The name of the B2 bucket where the files should be stored (optional)  
`B2_BUCKET_BASE_URL`: The base URL for the B2 bucket (optional)  
`B2_EXECUTABLE_PATH`: The path to the B2 executable (optional)  
`B2_INFO_PATH`: The path where B2 should look for the authentication database (optional)  
`CF_ZONE_ID`: The ID of the CloudFlare zone for the website (optional)  
`CF_EMAIL`: The CloudFlare login e-mail (optional)  
`CF_KEY`: The CloudFlare API key (optional)  
`CF_APP_URL`: The base URL for the app in CloudFlare (optional)  
`CF_ENABLED`: `1` = enable CloudFlare `2` = disable CloudFlare (optional)  

## Backblaze B2 Cloud Storage  *optional*
<a href="https://www.backblaze.com/b2/docs/quick_command_line.html" target="_blank">Backblaze B2</a> is utilized for optimal performance on the production/live server. This is not required for development.