# Deploy A React App to Netlify

1. Create an account on [Netlify](https://www.netlify.com/)
1. Create a file called **_redirects** in your **public** folder.  add `/*    /index.html   200` to that file. Push your code to GitHub. Note: the _redirects file does not have an extension.
1. Make sure you don't have any warnings or errors in your React code. Netlify will see those and cancel your build. (ie unused imports will make your build fail)
1. Click on the green `New Site from Git` button.
1. Choose `GitHub`.
1. Choose your repository.
1. Click yes to everything!

Your site will re-deploy whenever you push to master

Set Environment variables
- CI - false

**Note:** `src` *must* be at the root of your repository. If it is not, please follow these instructions:

- Base Directory (if client is nested in repo, otherwise just a “/“)
  - client/
- Build Command
  - npm run build
- Publish Directory
  - client/build

## Adding Environment Variables

**ie securing your API Key**

1. In react app add a `.env` file
1. In your `.gitignore` add a line for `.env`
1. Add a key value pair for your API key 

**You must prefix the key with `REACT_APP_` for React to load it automatically**

```
REACT_APP_API_KEY=YOUR_API_KEY_HERE
```

4. Restart your local react app (ie cancel and restart `npm start` tab) to read in new environment variables.
1. Update anywhere that uses your API Key to use `process.env.REACT_APP_API_KEY` instead.
1. Test that your local app can use the API successfully. 
1. In your Netlify dashboard navigate to the environment variable portion:  `Site settings > Build & deploy > Environment > Environment variables`
1. Add the same key & value pair from your `.env` file.
1. Git add, commit, and push the changes from your local app.
1. Wait for Netlify to build your app and then double check your API works in your deployed app.
1. Pat yourself on the back for a job well done!


## Resources

[Netlify environment variables](https://docs.netlify.com/configure-builds/environment-variables/#declare-variables)

[React add environment variables](https://create-react-app.dev/docs/adding-custom-environment-variables/)
