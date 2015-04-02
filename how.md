## Config
1. go to http://kalapun.com/mrt-config/
2. url: http://mrt-config.herokuapp.com
3. copy data from `funda`
4. `json -> yaml` into `data`
5. edit `url`
6. set `next: true`
7. edit other to set `next: false`

## run locally
1. `nodemon` in `mrt-crawler`
2. go "http://YOUR-HOSTNAME:3000"
3. see it's not running
4. go "http://YOUR-HOSTNAME:3000/next"
5. it will start
6. go to "http://YOUR-HOSTNAME:3000" and see it's `adding` and `indexing`