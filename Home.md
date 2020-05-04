Welcome to the commbond-web wiki!

Basic architecture for PoC:

## Database 
Using [Airtable](https://airtable.com/) as a simple Excel-like DB (please ask Gigi @ggho for access)

## Backend/ Sever-side
Web Server to communicate with Bot API 
- hosted on Heroku free tier: https://commbond.herokuapp.com/ (please ask Gigi @ggho for access)
- [UptimeRobot](https://uptimerobot.com) was set up to wake up asleep  server every 25 minutes (because of free-tier), ask Gigi to turn off/ edit. 
- nodeJS server using [NestJS](https://github.com/nestjs/nest) as an API framework
- Using [NestJs-Telegraf](https://www.npmjs.com/package/nestjs-telegraf) as a premade Telegram module on NestJS. Documentation [here](https://telegraf.js.org/#/).

## Frontend/ Client-side
- Telegram Bot @CommBondBot
