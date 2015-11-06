- Phantomjs for linux:
`cd /usr/local/share`<br/>
`sudo wget https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-1.9.7-linux-x86_64.tar.bz2`<br/>
`sudo tar xjf phantomjs-1.9.7-linux-x86_64.tar.bz2`<br/>
`sudo ln -s /usr/local/share/phantomjs-1.9.7-linux-x86_64/bin/phantomjs /usr/local/share/phantomjs`<br/>
`sudo ln -s /usr/local/share/phantomjs-1.9.7-linux-x86_64/bin/phantomjs /usr/local/bin/phantomjs`<br/>
`sudo ln -s /usr/local/share/phantomjs-1.9.7-linux-x86_64/bin/phantomjs /usr/bin/phantomjs`<br/>

- use npm:
`sudo npm install -g phantomjs`

- Start: `phantomjs --webdriver=4444`

- Enable module:
`modules:`<br/>
   `      enabled: [Selenium2]`<br/>
   `      config:`<br/>
      `Selenium2:`<br/>
         `url: 'http://localhost/'`<br/>
         `browser: phantomjs`<br/>
         `capabilities:`<br/>
             `webStorageEnabled: true``<br/>