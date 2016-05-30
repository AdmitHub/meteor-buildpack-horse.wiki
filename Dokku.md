`meteor-buildpack-horse` is written and maintained primarily for heroku, but many people have success using it with [Dokku](https://github.com/dokku/dokku) as well.  Here are steps for getting started with Dokku:

  1. Create `.buildpacks` file and put `https://github.com/AdmitHub/meteor-buildpack-horse.git` in it.
  2. Configure dokku app on your server:
    - Create mongo instance `dokku mongo:create my-mongo`
    - Link mongo to your app `dokku mongo:link my-mongo my-app`
    - Set `ROOT_URL` variable: `dokku config:set my-app ROOT_URL=http://my-app.dokkuhost.com`
    - You are good to push. `git push dokku`
  3. Configure settings.  Meteor can load settings in two ways.  Please update this wiki!   
    - METEOR_SETTINGS environment variable.  This is how "production" does it.  `export METEOR_SETTINGS=$(cat whatever.json)` and get that into Dokku.  Note: this is for bash.  zsh?
    - `--settings somefile.json` argument.  This is how "development" does it.  This [Dokku plugin may help](https://github.com/JarnoLeConte/dokku-meteor)

You can see more info here: https://github.com/meteor/meteor/issues/1116

 