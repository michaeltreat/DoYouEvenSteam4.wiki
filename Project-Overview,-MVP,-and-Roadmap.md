# DYES4 Project Overview

DYES allows users to view their steam data to gain better insights into their gaming history and habits.

The project features the user's top played games and compares their total amount of hours played with other users on a Leaderboard.

The goal of this project is primarily for me to refresh myself with web dev tech. 

Some of the things I hope to learn/re-learn and apply during this project:

- General web-dev work-flow
- Local building and hosting
- Cloud services
- Testing
- Front-end/ React
- Back-end work
- Databases and queries 
- User account creation, Auth
- Usage of Data Structures


## MVP:
Our MVP will allow a user to enter their Steam username or ID and receive their steam data, visualized for them. 
The user will be able to view their data through a visually pleasing UI experience, and may choose to add their total hours played to a Leaderboard.
The app will allow a user to create an account with our app, so that the user may log in and save snapshot's of their history.

### MVP Requirements:

- Allow a user to enter their user name or sign into their steam profile.
- Display the user's general stats.
- Display the user's owned games with the user's data attached to that game.
- Display a Leaderboard where user's can rank themselves based on total number of hours played.

### Optional Requirements:

- Use graphs to display data
- Allow the user to sign in using the steam passport

## App requirements:

- Must use React for the front end
- SPA style app
- Hosted online via cloud services
- Enable account creation
- Must use the Steam API
- Must eventually include tests
- Must setup CI/CD


## Ideal Roadmap to MVP:

### Back-End
1. Create a server that the developers can connect to, and that can connect and receive a user's data from the Steam API.
2. Create the database and be able to connect to it.
3. Create the user account feature for the application, allowing a user to create a basic account, and to securely log into the application.
4. Create the endpoints in the server that allow us to make requests for user data ( such as requesting game data, achievements, inventory.)
5. Complete the Leaderboard feature.

### Front-End
1. Wire frame the UI and mock the features we wish to implement.
2. Create the Front-End using React and dummy data.
3. Connect Front and back ends together.
4. Style the Front-End UI

### Cloud Services

I'm not sure which cloud services I will need yet. I want to use this app to explore some cloud services, and to eventually host the app on a website.

