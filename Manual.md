# Manual
In this manual, you will build a part of the HueFeel necklace: changing the rgb colors through internet. There are a couple things we be needing to build HueFeel. This guide is meant for Windows users. We **won't** be providing a Mac tutorial.

## Hardware
Make sure you have the following parts:

1. 2x [NodeMCU Arduino Board, ESP8266.](https://www.otronic.nl/nl/nodemcu-esp8266-v3-4mb-development-board-wifi.html?source=googlebase&gclid=Cj0KCQjw4bipBhCyARIsAFsieCzLB2D5S0M5kh25F6GdABNLL5-ESBBywYi1PQk6ToDH7I5BpjtgvKAaAumiEALw_wcB)
2. 2x [A RGB LED strip](https://nl.aliexpress.com/item/32805117272.html?src=google&src=google&albch=shopping&acnt=494-037-6276&slnk=&plac=&mtctp=&albbt=Google_7_shopping&albagn=888888&isSmbAutoCall=false&needSmbHouyi=false&albcp=19215243779&albag=&trgt=&crea=nl32805117272&netw=x&device=c&albpg=&albpd=nl32805117272&gad=1&gclid=Cj0KCQjw4bipBhCyARIsAFsieCzkIkzBwLS25XL4PkL3WvwVaRBT4SJ4Hhp77GuriNwJ4u2_ABs0hGsaAi6aEALw_wcB&gclsrc=aw.ds&aff_fcid=cebd1e32de2d41eb915edac53a1666f0-1697534692212-08257-UneMJZVf&aff_fsk=UneMJZVf&aff_platform=aaf&sk=UneMJZVf&aff_trace_key=cebd1e32de2d41eb915edac53a1666f0-1697534692212-08257-UneMJZVf&terminal_id=740ea1866c494eadbfa67ac3ff1a2697&afSmartRedirect=y)
3. [Arduino IDE](https://www.arduino.cc/en/software)
4. A stable Wifi connection

We assume that you have correctly installed the Arduino board. If you dont, follow [this tutorial](https://randomnerdtutorials.com/how-to-install-esp8266-board-arduino-ide/). Make sure you installed both of the arduino boards. Once you have all the components ready, we will get started.

## Step 1: Install your Arduino Libraries
Open Arduino IDE and click on new sketch. This makes sure that you work from a new file. 
![image](https://github.com/Kvdekker/HueFeel/assets/96053886/6a6d4298-eb7f-4836-8612-d93d71d8c613)

Next, click on Tools -> Manage Libraries.

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/141d8bf5-23c3-42fe-bdc4-d33168af14cf)

At the top, under Library Manager, search for 'Adafruit IO Arduino.' You will see a list of various libraries. Find the one you have entered.

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/c105af69-f37f-4fff-911c-ab2113d1bfe9)

Click on Install, and after that, click on Install All. This will install the correct library that you can use for your self-made HueFeel!

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/4b4d69e8-1075-4995-a272-31fe6ebe4818)

Go to the notification icon at the bottom right and click on it. If it says 'Successfully installed library Adafruit IO Arduino:4.2.7,' then it has been installed successfully.

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/9ba516a5-ec48-4a25-a774-23365557fd76)

## Complications
I made a mistake at the beginning by not starting a new sketch and saved my work. This caused my personal work to disappear in an instant.