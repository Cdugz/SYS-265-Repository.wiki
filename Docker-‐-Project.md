In this project I decided to go with creating a docker compose application that essentially consisted of two containers; a PostgreSQL database, and a Flask web app. The purpose was for the web container to connect to the database container in order to store and display visit records.

The most challenging part of this project for me was the working with python, which I was quite rusty at, so I had to look up a bunch of guides and even consulted some use of ChatGPT to check my work. (which really helped me with formatting and tying up the loose ends.)
- Specifically, [this one.](https://github.com/Cdugz/SYS-265-Repository/blob/main/project-docker/app.py)

It started with making the necessary directories;
- sudo mkdir docker-project
- cd ~/docker-project

Then moved on to creating and writing the relevant files;
- sudo nano app.py
- sudo nano requirements.txt
- sudo nano Dockerfile
- sudo nano docker-compose.yml

Then moved on to building and running;
- docker compose up --build

I did run into a few issues with the nano editor being very picky and it somehow started seeing ghosts, being very picky about certain lines that were perfectly fine and well formatted. (Was saying at one point; "yaml: line 3: did not find expected key")

Then, it got caught on not being able to download the dependencies from [requirements.txt](https://github.com/Cdugz/SYS-265-Repository/blob/main/project-docker/requirements.txt), and so I needed to create a file under /etc/docker that essentially opened it up to 8.8.8.8 and 1.1.1.1 for DNS. Then it allowed "docker compose up --build" to run.

Then finally, I obtained a successful test by using;
- curl http://localhost:5000 OR curl http://10.0.5.12:5000

I then ran into a snag with uploading the files to git, with it saying that I couldn't push my new files because I needed to pull to obtain other info first, so I pulled and then it said I had divergent branches, which I fixed by messing around with the git pull --rebase origin main command, the git stash command and others. (Thank you google)

