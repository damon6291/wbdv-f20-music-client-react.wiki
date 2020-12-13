Client: https://github.com/damon6291/wbdv-f20-music-client-react

Server: https://github.com/damon6291/wbdv-f20-music-server-express-v2

To run the project on the local machine, the User needs to change a few variables. 

Client: 
* src/utils/constant.js -> comment out for deployment and uncomment for test server.
* Client could be run by npm run dev.

Server: 
* index.js -> uncomment line 10 Access-Control-Allow-Origin on localhost and comment out Access-Control-Allow-Origin on herokuapp
* controllers/spotify-controller.js -> uncomment line 14 & 15 on localhosts urls and comment out line 16 & 17 about herokuapp url.
* Server could be run by npm run dev -> it will start nodemon.

Any other issues, please contact (201) 856-7857.