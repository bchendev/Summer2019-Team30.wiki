# Overview
This guide is specific to Summer 2019 Team 30 as it uses a combination of technologies such as React, Protobuffs, Maven + Google App Engine.

This project is split between server and client. Server refers to any code residing in the //server folder and client refers to any code residing in the //client folder. The server and client are "compiled" differently. Compiled is in quotes because the client isn't really compiled, but rather "transpiled" from jsx (javascript xml) to javascript.

# Client Architecture
Go through the entire tutorial [React + Redux Tutorial on Youtube by The Net Ninja](https://www.youtube.com/playlist?list=PL4cUxeGkcC9ij8CfkAY2RAGb-tmkNwQHG). Make sure you actually do the tutorial rather than just watching the videos. Typing out the actual code helps alot!

Important notes about the playlist:
* I use Visual Studio Code and the same extensions as The Net Ninja.
* Please also add the VS Code extension "Prettier - Code Formatter" by Esben Petersen which has over 8 million downloads.
* In VS Code, click the gear icon in the bottom left corner and click settings. In the search bar, type "Format on Save". The first item should be "Editor: Format on Save". Click the checkbox.

# Server Architecture
The server is compiled using maven and deployed to Google App Engine. The server can be deployed "headless", or no client ui attached to it. The server code generally handles any interaction with Google App Engine such as storing User data or redirect a user to a different web page based on some criteria.

# Client + Server Architecture
The client and server can run separately, however there are times where you need to run both at the same time to test end-to-end interaction. Maven will copy everything in the //client/build directory to the //server/target so that when Maven deploys a local development server to http://localhost:8080 or a deployment to our live website, the client and server code is bundled together in web app. The web app file time is `.war` which stands for web application resource file. 