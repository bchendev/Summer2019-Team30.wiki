# Overview
This guide is specific to Summer 2019 Team 30 as it uses a combination of technologies such as React, Redux, Protobuffs, Maven + Google App Engine. The technologies we use are specific to modern day web development. Many of these tools have been developed to make web development significantly easier than using vanilla javascript. While we sacrifice setup and learning time to understand how to use each of these frameworks, the ultimate goal is to make our future development time significantly faster.

This project is split between server and client. Server refers to any code residing in the `//server folder` and client refers to any code residing in the `//client folder`. The `//` refers to the root folder which holds our repository aka `Summer2019-Team30`.

# Editor Setup
1. Our editor of choice is [VS Code](https://code.visualstudio.com/) because of the really nice extensions for react.
2. Please install these extensions in VS Code:
- `"Prettier - Code formatter"` by Esben Petersen.
- `"ES7 React/Redux/GraphQL/React-Native snippets"` by dsznajder
- `"Sublime Babel"` by Josh Peng
- [OPTIONAL] `"Monokai++"` by Davide Casella. This is just an editor theme to change the colors of VS Code.

3. Refer to the [README.md](https://github.com/fluffysheep-codeu/Summer2019-Team30/blob/master/README.md) for cloning the repo. "Cloning the repo/repository" means to get the code from Github on to your computer.

4. Add the root folder of the cloned repo to VS Code. `File -> Add Folder To Workspace -> Summer2019-Team30`.
5. Save the VS Project. `File -> Save Workspace As`. Navigate to the root directory `Summer2019-Team30` and add a new folder named `local`. It must be named `local` because our `.gitignore` will prevent the `local` folder from being pushed to our shared repository on Github. Save your workspace in the `local` folder. My workspace is just called `project.code-workspace`.
6. Turn format save on in VS Code. `Gear icon in the bottom left corner -> Settings -> Type "Format on Save" in the searchbar -> Click checkbox next to "Format on Save"`.

# Learning the Client
The client uses React, Redux, and Protobuffs (aka Protos). You will use Javascript, HTML, CSS. Don't worry if you don't know anything about them now, we will use Youtube to learn.

Watch the [React + Redux Tutorial on Youtube by The Net Ninja](https://www.youtube.com/playlist?list=PL4cUxeGkcC9ij8CfkAY2RAGb-tmkNwQHG). Make sure you actually manually write the code while watching the video rather than just watching the videos or copy and pasting it from his Github codebase. Typing out the actual code helps with muscle memory. You will not submit the code you write for this Youtube playlist, rather please take a screenshot of the end result.

Important Takeaways from the videos:
1. [Video #10](https://www.youtube.com/watch?v=5QwNCX3UbXc&list=PL4cUxeGkcC9ij8CfkAY2RAGb-tmkNwQHG&index=11&t=0s) demonstrates how to run a terminal in VS Code. This is super useful so you don't have a bunch of terminals open.

# Learning the Server
The server is compiled using maven and deployed to Google App Engine. The server can be deployed "headless", or no client ui attached to it. The server code generally handles any interaction with Google App Engine such as storing User data or redirect a user to a different web page based on some criteria.

# Client + Server Architecture
The client and server can run separately, however there are times where you need to run both at the same time to test end-to-end interaction. Maven will copy everything in the //client/build directory to the //server/target so that when Maven deploys a local development server to http://localhost:8080 or a deployment to our live website, the client and server code is bundled together in web app. The web app file time is `.war` which stands for web application resource file. 