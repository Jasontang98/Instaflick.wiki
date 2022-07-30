Welcome to the Instaflick wiki!

Instaflick is a clone of Instagram. This app allows users to post and share their favorite moments.  Users can comment and like on other posts from users, and edit their profile as well.

## How to Install and Run the Site
Git clone the repository or download the zip file onto your local machine via Ubuntu.  

```git clone https://github.com/Jasontang98/Instaflick.git```

Make sure to unzip the file if the latter method was used. Launch VSCode with your Ubuntu terminal inside of the project folder. Open up a VSCode terminal for the project folder, and make sure that all commands are operating within the shell with ```pipenv shell```. The list of the necessary installations are in the ```requirements.txt``` file at the base of the project's directory. Use ```pipenv install``` to install all the necessary dependencies for the Python backend. Once those dependencies are installed, make sure to install the database and start the backend server via

```flask db upgrade```

```flask seed all```

```flask run```


Create a new terminal, and change the directory into the front end titled 'react-app'. ```npm install``` all the frontend dependencies to run the React frontend. Once that is completed, ```npm start``` will launch the app onto the designated browser.  

## Launched on Heroku
[Instaflick](https://instaflick-app.herokuapp.com/login)

## [Database Schema](https://github.com/Jasontang98/Instaflick/wiki/Database-Schema)
Schema of the PostgresQL database

## [MVP Feature List](https://github.com/Jasontang98/Instaflick/wiki/MVP-Feature-List)
List of MVP Instaflick features

## [User Stories and Acceptance Criteria](https://github.com/Jasontang98/Instaflick/wiki/User-Stories)
List of user stories for each feature and their respective acceptance criteria

## Screenshots of Instaflick
![Login page of Instaflick](https://i.imgur.com/h7aeSpj.png)

![Feed page](https://i.imgur.com/Ooi3sSr.png)

![Upload image](https://i.imgur.com/YmZGojo.png)