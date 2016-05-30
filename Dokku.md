`meteor-buildpack-horse` is written and maintained primarily for heroku, but many people have success using it with [Dokku](https://github.com/dokku/dokku) as well.  Here are steps for getting started with Dokku:

 1. Create `.buildpacks` file and put `https://github.com/AdmitHub/meteor-buildpack-horse.git` in it.
 2. Make sure mongo plugin is installed
 3. Create mongo instance `dokku mongo:create my-mongo`
 4. Link mongo to your app `dokku mongo:link my-mongo my-app`
 5. Set `ROOT_URL` variable: `dokku config:set my-app ROOT_URL=http://my-app.dokkuhost.com`
 6. You are good to push. `git push dokku`