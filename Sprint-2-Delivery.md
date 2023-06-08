# Scope

## {+ Key take-aways: +}
- UI still WIP
- Server almost done (by today/tomorrow)
- Microcontroller code almost done
- CI + automated tests
  - [Example pipeline run](https://git.chalmers.se/courses/dit113/2023/group-11/plant-stein/-/pipelines/78565/)

# Challenges and Lessons Learned
- **Flutter Learning Curve**: Since we were not familiar with it, we're having some problems using it, but we're seeing improvements
- **Arduino Wifi library**: We had problems with the wifi library, but as recommended, we talked to other groups and they were able to help us. We were able to fix it by going back to an older firmware for the terminal
- **CI Setup**: The CI setup was hard and annoying because to test if the .gitlab-ci.yml works, we have to push the file first, which ended in a lot of commits. We used the squash commits option for the merge request, so that the many commits don't "pollute" the main branch's commit history.
- **Being careful from which branch we create a new branch from**: Sometimes, we didn't create a new branch from the main branch, but instead from another, not yet approved/merged feature branch, which made it messy.

# Learning Outcomes
We became more acquainted with the git workflow and installed Arduino libraries for temperature/humidity. We also learnt about CI and how to apply it to our project.
Other than that, see the lessons learned in the previous section, but most of the concepts were first applied in the previous sprint delivery and we continue using those concepts.

# Video Demo
[Sprint 2 Video](https://drive.google.com/file/d/1qQ0qVbYZEBTuYbVfEfzAKl2Z6AcahRB_/view?usp=sharing)

# API Docs
Can be accessed by running the server and going to [localhost:8080/docs](http://localhost:8080/docs)
![api-docs](uploads/0fc1eddf56cc8f250da8c843cda4f87e/api-docs.png)
<hr />
![api-docs-details](uploads/7ce7122578b0c9c5025d9cbd14b47080/api-docs-details.png)