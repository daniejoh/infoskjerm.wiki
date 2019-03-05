# Getting started
To get started you have to do a couple of things:
1. Install git, Node, npm and vue.
2. Clone the repository and make a branch. !!NB change to Fork


## 1.
* [How to install git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
* [How to install node](https://nodejs.org/en/)
* You should get npm automatically when you install Node, but here is a link anyways: <https://www.npmjs.com/get-npm>
* [How to install Vue](https://cli.vuejs.org/guide/installation.html)
  * [Here is also a great YouTube tutorial to get started with Vue](https://www.youtube.com/watch?v=78tNYZUS-ps)


## 2.
This is where it can get confusing. Contact me at daniejoh@ifi.uio.no if you get stuck.
* [How to clone repository](https://help.github.com/en/articles/cloning-a-repository)

Once you have cloned the repository you need to make a [branch](https://help.github.com/en/articles/about-branches).
Navigate into the repository and run this in the terminal:
```bash
git checkout YOUR_USERNAME
```
Where you replace YOUR_USERNAME with your UiO username (or any other).

Now it should have created a branch and you can experiment freely.
First time running you will need to download some packages. Do this by running:
```
npm install
```
You can now start a local server:
```
npm run serve
```
Go to your browser and go to: localhost:8080
You should now see the website.
