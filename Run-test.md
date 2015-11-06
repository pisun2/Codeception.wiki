- Run phantomjs<br/>
`phantomjs --webdriver=4444`
- Run test<br/>
`cd /tiki/www/tala`<br/>

- Test Signup<br/>
`php codecept.phar run acceptance /Frontend/Registration/SignupCept.php --steps`<br/>

- Test Others<br/>
`php codecept.phar run acceptance --skip=/Frontend/Registration/SignupCept.php --steps`<br/>