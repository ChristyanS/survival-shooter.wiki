This project use Github Actions to automate your workflow. The concepts of CI/CD are applied, so all change make in the main branch is automatically release and generate a game.exe. 

Throughout this session we show each step of the configuration of this repository, see the diagram below for an overview of how this automate it works.


### CI/CD diagram overview
![continuos integration](https://i.ibb.co/98BwYBF/imagem-2021-05-30-115328.png)

(this diagram is [also available on Miro](https://miro.com/app/board/o9J_lBwSnTk=/) for bigger text)

## Branches
The fist thing you should know to work on this project is how to configure your branch correctly. Every branches must be liked to an issue, be it a feature or bug. Choose the issue you will work on and create a branch following the pattern `{issue type}/#{issue number}-{description}`. Sample: `feature/#12-add-hello-world`.
* **issue type**: feature or bugfix

### branch workflow diagram
![branch workflow](https://i.ibb.co/gwZYMMR/Captura-de-tela-2021-05-30-105740.png)
(this diagram is [also available on Miro](https://miro.com/app/board/o9J_lBwIOrQ=/) for bigger text)

PS: Remember to always update your preferred branch using rebase method





