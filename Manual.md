# Manual
In this manual, you will be constructing 2 HueFeel prototypes, specifically a component of the HueFeel necklaces. This component allows you to change the RGB colors through the internet. There are a couple things we be needing to build a HueFeel. This guide is meant for Windows users. We **won't** be providing a Mac tutorial.

## Hardware
Make sure you have the following parts:

1. 2x [NodeMCU Arduino Board, ESP8266.](https://www.otronic.nl/nl/nodemcu-esp8266-v3-4mb-development-board-wifi.html?source=googlebase&gclid=Cj0KCQjw4bipBhCyARIsAFsieCzLB2D5S0M5kh25F6GdABNLL5-ESBBywYi1PQk6ToDH7I5BpjtgvKAaAumiEALw_wcB) 

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/29c03c44-3d5c-4095-8ace-1dfde97b6f0a)

2. 2x [A RGB LED strip](https://nl.aliexpress.com/item/32805117272.html?src=google&src=google&albch=shopping&acnt=494-037-6276&slnk=&plac=&mtctp=&albbt=Google_7_shopping&albagn=888888&isSmbAutoCall=false&needSmbHouyi=false&albcp=19215243779&albag=&trgt=&crea=nl32805117272&netw=x&device=c&albpg=&albpd=nl32805117272&gad=1&gclid=Cj0KCQjw4bipBhCyARIsAFsieCzkIkzBwLS25XL4PkL3WvwVaRBT4SJ4Hhp77GuriNwJ4u2_ABs0hGsaAi6aEALw_wcB&gclsrc=aw.ds&aff_fcid=cebd1e32de2d41eb915edac53a1666f0-1697534692212-08257-UneMJZVf&aff_fsk=UneMJZVf&aff_platform=aaf&sk=UneMJZVf&aff_trace_key=cebd1e32de2d41eb915edac53a1666f0-1697534692212-08257-UneMJZVf&terminal_id=740ea1866c494eadbfa67ac3ff1a2697&afSmartRedirect=y)

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/98ba42f8-5532-440e-9c61-15605359b858)

3. [Arduino IDE](https://www.arduino.cc/en/software)
4. A stable Wifi connection

We assume that you have correctly installed the Arduino board. If you dont, follow [this tutorial](https://randomnerdtutorials.com/how-to-install-esp8266-board-arduino-ide/). Once you have all the components ready, we will get started.

## Step 1: Install your Arduino Libraries
Open Arduino IDE and click on new sketch. This makes sure that you work from a new file. 

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/6a6d4298-eb7f-4836-8612-d93d71d8c613)

Check if both of the Arduino boards are installed by clicking on the dropdown menu at the top of the screen while having the Arduino boards connected to your pc.

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/d73e15a0-8a4d-4975-87fd-89fb760cf477)


Next, click on Tools -> Manage Libraries.

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/141d8bf5-23c3-42fe-bdc4-d33168af14cf)

At the top, under Library Manager, search for 'Adafruit IO Arduino.' You will see a list of various libraries. Find the one you have entered.

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/c105af69-f37f-4fff-911c-ab2113d1bfe9)

Click on Install, and after that, click on Install All. This will install the correct library that you can use for your self-made HueFeel!

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/4b4d69e8-1075-4995-a272-31fe6ebe4818)

Go to the notification icon at the bottom right and click on it. If it says 'Successfully installed library Adafruit IO Arduino:4.2.7,' then it has been installed successfully.

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/9ba516a5-ec48-4a25-a774-23365557fd76)

## Step 2: Make a Adafruit dashboard
We will be using 4 color pickers to adjust the different RGB leds of your HueFeel device.
You will need an Adafruit IO account. You can create one at https://io.adafruit.com/. If you already have an account, navigate to the Adafruit website and access your dashboard.

Then, click on the yellow key icon in the top right corner of your screen.

![Schermafbeelding 2023-10-17 121521](https://github.com/Kvdekker/HueFeel/assets/96053886/a49308d3-27e2-41aa-b540-d95144a9a494)

You will arrive on a screen where you can see your username and your personal key. Keep this information strictly to yourself. This safeguards your data from those who might misuse it. Copy the entire code provided under the Arduino section. It should look something like this: 

```javascript
#define IO_USERNAME "YourUsername" 
#define IO_KEY "YourKeyCode" 
```

Once you've copied this code, close this window and then click on New Dashboard. Name this dashboard according to your personal preference, add a description, and click 'Create.'

![Schermafbeelding 2023-10-17 122027](https://github.com/Kvdekker/HueFeel/assets/96053886/3ae74988-7fa8-48d9-93c9-149354a306f4)

Click on the dashboard you've just created. This page acts as a communicator with your Arduino board. Here, you can, for our example, connect a color picker to our RGB LED strip and change colors via the website!

## Step 3: Color picker
Click on the gear icon at the top right of the page and then select Create New Block.

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/9bb476cf-75cf-4340-8cc0-15e185cc4061)

Click color picker.

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/bdb95715-620f-498d-9882-9edf208cf363)

Now, we need to create a feed. This feed is used to connect the color picker to the Arduino board. Click on 'Enter New Feed Name' and fill in 'HueFeelLED.' This name will be used in the code.

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/bf05b8bc-48c7-4fbc-99aa-7e3b67e42673)

Click on 'Next Step.' Give your color picker a name. I will be using 'Led 1' since it represents one of the four LEDs.

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/96fb0a89-ea93-4447-b856-734b3cf5dfaf)

Click on create block and try to change the color. If the color changed, your are on the right path.

Now, repeat Step 3 again. But this time, add a different number after 'HueFeelLED' and 'Led' for the color picker until you have 4 color pickers on your screen.

Check if you have added 4 feeds:

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/9e8397eb-2edd-413f-85cb-be129ab61441)

And 4 color pickers, each with different names:

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/4348e0bb-567f-480e-8441-c619dee102e8)

If you have added everything, continue to step 4.

## Step 4: Connect Arduino to Adafruit

Return to your Arduino IDE file that you opened in step 1. Click on "File" -> "Examples" -> "Adafruit IO Arduino" (scroll down if needed) -> "adafruitio_14_neopixel." Click on it, and it will open a new sketch. Maximize the window for a clearer view.

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/2c3da813-87d9-4d0b-b0d9-d4219344604d)

With this code, we will connect your LEDs to the dashboard you created earlier, where your color picker is ready for use.

Now, click on the tab at the top called 'config.h.' Here, you will paste the username and key you copied from your dashboard. Replace the code below with the credentials you copied.

```javascript
#define IO_USERNAME
#define IO_KEY
```
Next go to:
```javascript
#define WIFI_SSID 
#define WIFI_PASS
```
Here, enter your WiFi username and password within the code.

Return to your other tab, which is named 'adafruit_14_neopixel.ino and change the PIXEL_PIN to D5 and PIXEL_count to 4. We have our RGB Ledstrip connectetd to D5 and will be using 4 leds.

```javascript
#define PIXEL_PIN D5
#define PIXEL_COUNT 4
```

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/5e4b1933-8a54-4014-8fe0-684c73757045)

Scroll down to "Set up the color feed" on line 30 and change it to:

```javascript
AdafruitIO_Feed *led1 = io.feed("HueFeelLED");
AdafruitIO_Feed *led2 = io.feed("HueFeelLED2");
AdafruitIO_Feed *led3 = io.feed("HueFeelLED3");
AdafruitIO_Feed *led4 = io.feed("HueFeelLED4");
```
![image](https://github.com/Kvdekker/HueFeel/assets/96053886/3f79669f-084a-41dd-9222-8f534b7ec8e8)

Next, go to line 53 (color->onMessage) and change it to:

```javascript
AdafruitIO_Feed *led1 = io.feed("HueFeelLED");
AdafruitIO_Feed *led2 = io.feed("HueFeelLED2");
AdafruitIO_Feed *led3 = io.feed("HueFeelLED3");
AdafruitIO_Feed *led4 = io.feed("HueFeelLED4");
```
![image](https://github.com/Kvdekker/HueFeel/assets/96053886/9502f27d-002a-46d2-b0c2-4023afc9aa3f)

Go to line 67, just below Serial.printIN(io.statusText()); and change the code to:
```javascript
led1->get();
led2->get();
led3->get();
led4->get();
```
![image](https://github.com/Kvdekker/HueFeel/assets/96053886/d7f9bc3e-67db-4a16-882e-5d23781ab8ee)

Last but not least, scroll down to line 89 named Void handleMessage and change the code to:
```javascript
void handleMessage(AdafruitIO_Data *data) {
  // Get the feed name to determine which LED to update
  String feedName = data->feedName();

  // Print the received color and feed name
  Serial.print("Received HEX for ");
  Serial.print(feedName);
  Serial.print(": ");
  Serial.println(data->value());

  // Convert the received color to a NeoPixel color
  long color = data->toNeoPixel();

  // Determine which LED to update based on the feed name
  if (feedName == "HueFeelLED") {
    pixels.setPixelColor(0, color);
  } else if (feedName == "HueFeelLED2") {
    pixels.setPixelColor(1, color);
  } else if (feedName == "HueFeelLED3") {
    pixels.setPixelColor(2, color);
  } else if (feedName == "HueFeelLED4") {
    pixels.setPixelColor(3, color);
  }

  // Update the NeoPixel display
  pixels.show();
}
```
![image](https://github.com/Kvdekker/HueFeel/assets/96053886/10321e7d-0274-4f63-8849-42771a2aa3ac)

We have transformed the original Adafruit NeoPixel code into a custom, hardcoded version that enables the colors to be changed through your Adafruit IO dashboard.

## Step 5: connect your Arduino board
Connect the wires of your RGB ledstrip to your arduino board:

* Wire from 5V to 3.3V
* Middle wire (Din) to D5*
* GND wire to GND

**WIRES MAY HAVE DIFFERENT COLORS**
**DUBBLE CHECK BEFORE POWERING YOUR ARDUINO**

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/5a3ff90e-4527-4931-8c41-ffeb23f465d4)
![image](https://github.com/Kvdekker/HueFeel/assets/96053886/4d4ad51d-1797-4e7c-8ad9-1821612deaef)

Plug in 1 of your Arduino boards to the same USB port that you used for installing your Arduino board.
On top of your screen you should see:

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/316e87c5-ce7c-46a9-953e-e86f1047effc)

After saving your code, click on the right-facing arrow. This action uploads your code to the Arduino kit.

On the bottom of your screen you should see this after uploading:

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/7ebd9bd5-e87f-4c68-8976-1991780d1851)

Now, go to your Adafruit dashboard and modify the colors on the color pickers. If everything is working correctly, you should see the individual colors changing one by one. 

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/df6d0b9b-00cf-4641-94d4-9f51f6871653)
![image](https://github.com/Kvdekker/HueFeel/assets/96053886/7075e838-d777-4bd3-9383-68657fe6b54e)

Congratulations! Your first HueFeel is all set for use. Now, we only need to prepare the second HueFeel.

## Step 6: Setting up the second Huefeel
Repeat everything from step 2, but keep the following in mind:

1. When creating a new dashboard, make sure to name it HueFeel2 to distinguish it from the first device.
2. When creating new feeds, use the names HueFeelLED5, HueFeelLED6, HueFeelLED7, and HueFeelLED8 instead of the numbers used for the first HueFeel. This distinguishes the LEDs of the second HueFeel from the first one.
3. Change the block titles of your color pickers to match the numbers used when creating the feeds. This makes it clear that these are the LEDs for the second HueFeel.
4. When modifying the code in the Arduino IDE, remember to update the numbers to match the names you've given to your new dashboard and feeds like this:

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/aae1a962-8bbf-418c-9e91-f03618b15ce3)
![image](https://github.com/Kvdekker/HueFeel/assets/96053886/788dca31-bfbc-4745-8e79-8506ccc0c087)

After saving your code, click on the right-facing arrow and upload your code to your second Arduino board.

Congratulations! Now you have to working HueFeel prototype devices!

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/78279030-eaf4-4adb-bae8-e2af36148c5a)
![image](https://github.com/Kvdekker/HueFeel/assets/96053886/7daa77ed-670f-4f2d-85b3-b4e23b734e5a)

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/75dd1cf5-c0e0-4b01-a073-c77961113b66)

[Used sources](https://github.com/Kvdekker/HueFeel/wiki/Used-sources)

## Complications
I didn't manage to get my other Arduino board working. I was using a USB hub. This caused everything connected to my USB hub to be recognized as a single COM port. I resolved this issue by removing my USB hub and plugging the cables directly into my PC – one into the USB-C port and the other into the USB port.

I made a mistake at the beginning by not starting a new sketch and saved my work. This caused my personal work to disappear in an instant.

I couldn't find where to paste my personal key and Wi-Fi password. I put on my glasses because I'm visually impaired and saw a tab right next to the tab I'm working in, which is named Config.h.

Making this code work was a bit challenging for me. I copied the original Adafruit IO NeoPixel code and hard-coded it to make it function properly. I encountered several difficulties in comprehending how the code functioned. After staring at my screen for about an hour and attempting various adjustments, such as adding distinct class names and seeking assistance from ChatGPT, I eventually succeeded in getting it to work by altering the `handleMessage` function to individually change the pixels apart from one another.

![image](https://github.com/Kvdekker/HueFeel/assets/96053886/43c6c5e2-3c80-4d7d-81e4-d9687c9af818)
to
![image](https://github.com/Kvdekker/HueFeel/assets/96053886/97fd61fc-c56d-4e09-8f0f-c03dd91d6c1c)

It's possible that you are connected to a 5GHz network, like me, which unfortunately doesn't work for this setup. A 5GHz network is a faster but shorter-range wireless network compared to the 2.4GHz network, often used for high-data activities like streaming and gaming. To bypass this, you can create a hotspot on your phone. Don't forget to re-enter your WiFi name and password in this case.

If your Arduino has started smoking, your Arduino is probably broken. I accidentally burned a module by reversing two wires of my LED strip because I wasn't paying attention. Always wait to plug in your Arduino until you've double-checked that all wires are in the correct positions. Except if you need to build a fire.

Another error I encountered:
![image](https://github.com/Kvdekker/HueFeel/assets/96053886/15016dd3-f7a4-4ae8-93a3-3b6cf98777ae)

I encountered this error multiple times. I created classes or functions that didn't work or that weren't called later in the code. I fixed this by changing the code further down to match the same classes I used at the beginning of the code.