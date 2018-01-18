# Bot setup
Install the Mysql-Server via:

1. <code>sudo apt-get install mysql-server</code>

2. clone the bot via: <code>git clone https://github.com/TheWildBear/bigDataTelgrambot</code>

3. Insert the configuration of your user accounts in the <code>bigdatabot.js</code> file in the lines: [24, 25, 32, 33]

4. Get your Bottoken from [Botfather](https://t.me/botfather) and place it in the <code>bigdatabot.js</code> file in the line 13.

5. Install the dependencies via <code>npm install</code>.

6. You can than start the bot via <code>node bigdatabot.js</code>.

7. If you want to enable debugging set <code>logging = 1</code>.