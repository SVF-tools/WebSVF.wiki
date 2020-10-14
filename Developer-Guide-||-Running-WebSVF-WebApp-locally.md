## **Running WebApp Locally**

> Running the WebApp locally is not ideal, however this is a work around for times where prod I having issues.

**Before you follow the steps below, please ensure you have gone through and installed all the required software listed in our [Prerequisite](https://github.com/SVF-tools/WebSVF/wiki/Developer-Guide-%7C%7C-Prerequisite) page.**

<br />

* Clone the WebSVF repository from GitHub and navigate to /src/landing-page.
* Run `yarn install` to install all the require packages.
* The "homepage" line needs to be removed from `package.json` file. This line is required because our WebApp is hosted on GitHub Pages. So if you are going to be this running locally, ensure it is removed. If the code is being deployed to GitHub Pages, do not forget to re add the 
* Go back to your terminal / command prompt and run `yarn start` to run the WebApp.