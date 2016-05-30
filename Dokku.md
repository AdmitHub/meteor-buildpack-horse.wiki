`meteor-buildpack-horse` is written and maintained primarily for heroku, but many people have success using it with [Dokku](https://github.com/dokku/dokku) as well.  Here are steps for getting started with Dokku:

  1. Create `.buildpacks` file and put `https://github.com/AdmitHub/meteor-buildpack-horse.git` in it.
  2. Configure dokku app on your server:
    - Create mongo instance `dokku mongo:create my-mongo`
    - Link mongo to your app `dokku mongo:link my-mongo my-app`
    - Set `ROOT_URL` variable: `dokku config:set my-app ROOT_URL=http://my-app.dokkuhost.com`
    - You are good to push. `git push dokku`
  3. Configure settings:

There are two approaches to doing this.  Please update this wiki!  Meteor can load it's settings in two ways:
    - From the METEOR_SETTINGS environment variable.  This is how "production" does it.
    - From a file specified in `meteor run --settings somefile.json`.  This is how "development" does it.

So you've got to get settings into Meteor in one of those two ways.
    - To use a file, this [Dokku plugin may work](https://github.com/JarnoLeConte/dokku-meteor)
    - To use the environment variable, `export METEOR_SETTINGS=$(cat whatever.json)` and get that into Dokku.  Note: this is for bash.  zsh?

You can see more info here: https://github.com/meteor/meteor/issues/1116

 