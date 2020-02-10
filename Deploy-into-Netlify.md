1. Create an account in Netlify  
2. Go to app.netlify.com  
3. Click on "New site from Git" and choose Github
4. In the second step, choose "why not earth" from the dropdown, search for the project name (e.g. vkirirom.com) and select it.
5. In the third step, choose `master` branch, build command is `yarn build` and publish directory is `dist`
6. Click "Show Advanced" button and enter the environment variables inside the `.env.example` file, one by one. (Set VUE_APP_DEV_MODE=0 and customize others)
7. Click deploy. deploy URL will be ready in ~3 min.

_Note 1: Changing environment variables needs redeploy._  
_Note 2: Every pull request has a **Deploy preview**, so you usually don't need to create your own deployment._