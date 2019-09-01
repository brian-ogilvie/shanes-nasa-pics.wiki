Welcome to the shanes-nasa-pics wiki!

## Notes on Deployment

This project was created using `create-react-app`, and that creates a few strange requirements when it comes to environment variables. `dotenv` must be installed as a dependency as always. But the config file must be named `.env.development`, placed in the root directory of the app. All variables must be named beginning with `REACT_APP_`. For instance, this site needs a NASA API key, and the only way to make that variable available in the env is to name it `REACT_APP_API_KEY`. 

This project is continuously deployed through Netlify. Environment variables must be defined on the Netlify dashboard, again beginning with `REACT_APP_` because of the requirements of `create-react-app`. CI was set up by defining the build script (`npm run build`) and the publish directory (`build/`).

Also, I found that keeping both `package-lock.json` and `yarn.lock` caused problems. Since I don't use Yarn, I elected to delete `yarn.log` from the directory.
