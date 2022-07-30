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

## List of Technologies Used
### Front End
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Redux](https://img.shields.io/badge/redux-%23593d88.svg?style=for-the-badge&logo=redux&logoColor=white)
![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![Heroku](https://img.shields.io/badge/heroku-%23430098.svg?style=for-the-badge&logo=heroku&logoColor=white)

### Back End
![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)

## Future Features
* Adding likes to comments

