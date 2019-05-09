# Developer Guide 
This guide is specific to Summer 2019 Team 30 as it uses a combination of technologies such as React, Protobuffs, Maven + Google App Engine.

# Overview
This project is split between server and client. Server refers to any code residing in the server/ folder and client refers to any code residing in the client/ folder. The server and client are "compiled" differently. Compiled is in quotes because the client isn't really compiled, but rather "transpiled" to javascript.

# Client Architecture
The client uses the React framework. React is an open source framework maintained by Facebook that helps organize your web ui code in javascript. Rather than writing HTML files, developers write reusable javascript components that generate HTML. It is one of the easiest web frameworks to work with and has great documentation and tutorials at https://reactjs.org/.

# Server Architecture
The server is compiled using maven and deployed to Google App Engine. The server can be deployed "headless", or no client ui attached to it. The server code generally handles any interaction with Google App Engine such as storing User data or redirect a user to a different web page based on some criteria.

# Client + Server Architecture
The client and server can run separately, however there are times where you need to run both at the same time to test end-to-end interaction. Maven will copy everything in the //client/build directory to the //server/target so that when Maven deploys a local development server to http://localhost:8080 or a deployment to our live website, the client and server code is bundled together in web app. The web app file time is `.war` which stands for web application resource file. 