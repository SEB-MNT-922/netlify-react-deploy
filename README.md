# Deploy A React App to Netlify

1. Create an account on [Netlify](https://www.netlify.com/)
1. Create a file called **_redirects** in your **public** folder.  add `/*    /index.html   200` to that file. Push your code to GitHub. Note: the _redirects file does not have an extension.
1. Click on the green `New Site from Git` button.
1. Choose `GitHub`.
1. Choose your repository.
1. Click yes to everything!

Your site will re-deploy whenever you push to master

**Note:** `src` *must* be at the root of your repository. If it is not, please follow these instructions:

Navigatie to your project, then navigate to the React sub-repo. Remove the _REACT README.md_  (NOT YOUR PROJECT README), then move ALL React contents (including the hidden files) up one level, to the Git repo.
When you next add and commit your project, it may look like there are massive changes to your repo. Make sure, if it says “deleted ./ReactApp/fileName.jsx”, that there is also a “created ./fileName.jsx”, which means it was just moved, not deleted and created.
