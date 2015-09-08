All settings are in the package.json 

An exemple is as follow
```
{
  "name": "reach5 app",
  "version": "2.0.0",
  "description": "Front end of reach5 app",
  "scripts": {
    "start": "node node_modules/http-server/bin/http-server -o"
  },
  "keywords": [
    "social",
    "app",
  ],

  "repository": "https://reach5@bitbucket.org/heyflat/sim-dashboard.hit",
  "author": "reach5",
  "dependencies": {},
  "devDependencies": {
    "grunt": "^0.4.5",
    "grunt-bower-install-simple": "^0.9.3",
    "grunt-bump": "0.0.15",
    "grunt-changelog": "^0.2.2",
    "grunt-contrib-clean": "^0.6.0",
    "grunt-contrib-concat": "^0.5.0",
    "grunt-contrib-copy": "^0.5.0",
    "grunt-contrib-htmlmin": "^0.3.0",
    "grunt-contrib-uglify": "^0.5.1",
    "grunt-recess": "^1.0.0",
    "gruntfile-gtx": "^0.3.0",
    "http-server": "^0.6.1",
    "require-directory": "^2.0.0"
  }
}

Let's list plugins that can be useful depending of the config

```

# necessary plugin 

grunt 