Hello All, 

Here is how I have installed the Selenium Webdriver on Mac, and it worked fine.

1- Install pip if you do not have it already using this command: 

`sudo easy_install pip`

if you have any problems check this page: http://stackoverflow.com/questions/17271319/installing-pip-on-mac-os-x

2- Download chrome webdriver from this link: http://chromedriver.storage.googleapis.com/index.html?path=2.14/ then extract it..

3- In order to copy the web driver to the right path, write the following command in the terminal:

`cd downloads` then

`cp chromedriver /usr/local/bin`

check if the chromedriver is copied to the bin folder by writing these two commands:

`cd /usr/local/bin` then

`ls`

4- Open a new terminal window then write: 

`sudo pip install -U selenium`

Until you see "Successfully installed selenium"

5- Now you need to check is the selenium working fine or not, open your sublime or any other editor..

write:

`from selenium import web driver`

`driver = webdriver.Chrome()`

`driver.get("http://www.google.com")`

`driver.quit()`

6- Save it as test.py on your desktop

7- Open the terminal and write:

`cd desktop`

then 

`python test.py`

8- A chrome window will be opened, having google home page... 

By this step you are sure that the selenium is installed..


Regards,

Reem AlSuhaibani