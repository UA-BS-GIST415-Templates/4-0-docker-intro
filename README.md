
# Assignment: Introduction to Docker
## Worth: 60 points
## Due: 7 days

## Background

Read https://www.docker.com/resources/what-container

Watch the following overview of what docker is and how it works: https://www.youtube.com/watch?v=YFl2mCHdv24

Read the following pages in the online docker docs. Follow the examples using your own computer as some of these will be included in the deliverable you turn in. Be sure to read the full assignment before you get started with the docs so you will know what to save. Note that you will need to create a docker account (https://success.docker.com/article/how-do-you-register-for-a-docker-id). 

* https://docs.docker.com/get-started/ - Get Started with Docker - Part 1
* https://docs.docker.com/get-started/ - Get Started with Docker - Part 2
* https://docs.docker.com/storage/volumes/ - Manage application data -> Storage overview  
* https://docs.docker.com/storage/volumes/ - Manage application data -> Volumes (use your shared drive)

## Assignment

Save your work files to a new branch named `solution` and submit a Pull Request to merge with `master` when you are finished but _do not merge_. 

### 1. Short answers

Create a text file named `answers.txt` containing the answers to the following questions:
`(4 pts each)`
1) What is your docker username? I will run `docker run -p 4000:4000 your_username/get-started:part2)` where `<your_username>` is your username. If you have tagged and published the docker container you created in Part 2, then I will be able to pull your container and run it on my own machine.
2) What is docker?
3) What is a docker container?
4) What is a docker image?
5) What is a docker volume?
6) What is port-forwarding?
7) What is a docker tag?
8) What is a docker layer?
9) What is the difference between a docker tag and docker id?
10) What is the difference between a docker hub, repository, and image?

### 2. Volume inspect screenshot

Take a screenshot showing output of `docker volume inspect my-vol` in the `Create and manage volumes` section of the `Volumes` doc. `(10 points)`

### 3. Turn in your work via GitHub Pull Request. 

Submit a *Pull request* to merge your assignment files with the `master` branch. `(10 points)`


