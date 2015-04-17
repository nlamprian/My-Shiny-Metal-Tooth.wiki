You probably already know what this project is about, so let's get right on it.

> The whole project was developed under Linux/Ubuntu.


<a href="http://s76.photobucket.com/user/paign10/media/tooth_zps23hyz6ry.png.html" target="_blank"><img src="http://i76.photobucket.com/albums/j16/paign10/tooth_zps23hyz6ry.png" border="0" height="250" alt=" photo tooth_zps23hyz6ry.png" align="right"/></a>

First things first. We need a design for the tooth. I sketched the tooth in **GIMP**. Take a look at `design/tooth.xcf`. The **paths** are available, so you can **modify** the tooth directly, if you like.

I was going to built the frame of the tooth out of wire. I needed to print the design in 1:1 scale, so I can use it as a reference as I bend the wire. But the output was over a meter tall, so I'd have to print it over **multiple A4 pages**. This process involved the following steps:

I had to present some **structure** within the tooth, so I can later be able to line up the pages. I used a [GIMP script](http://members.optusnet.com.au/~charles57/GIMP/randomlines.html) to create **random lines**.


<a href="http://s76.photobucket.com/user/paign10/media/tooth-pages_zpsqqda4ees.jpg.html" target="_blank"><img src="http://i76.photobucket.com/albums/j16/paign10/tooth-pages_zpsqqda4ees.jpg" border="0" align="left" width="320" alt=" photo tooth-pages_zpsqqda4ees.jpg" hspace="10"/></a>

I used [PosteRazor](http://askubuntu.com/questions/18698/printing-a-poster-over-several-sheets-of-paper) to **split** the tooth in multiple pages. To install, run the following command in your terminal:
```bash
sudo apt-get install posterazor
```

When configuring **PosteRazor**, you'll have to take into account the **borders** of your own printer. PosteRazor will consider them and avoid placing anything within those areas. Later, you'll have to cut the created "frame" from each page. Also, give a **5-10 mm** overlap, so you can make the alignment easier.

The picture I created had the dimensions of the window behind which the tooth would sit. So there is a lot of empty space. As a result, PosteRazor outputted a few **blank pages**. To remove those pages, I used `pdftk`. To install, run:

```bash
sudo apt-get install pdftk
```
Then execute the following command:
```bash
pdftk <your-file-from-posterazor>.pdf cat 6-7 10-11 14-15 output <output-file>.pdf
```

I had to print 6 pages, so I included the numbers showing above. Specify your own page ranges with dashes, and separate them with spaces.

<a href="http://s76.photobucket.com/user/paign10/media/tooth-4_zpsz9ljqcfz.jpg.html" target="_blank"><img src="http://i76.photobucket.com/albums/j16/paign10/tooth-4_zpsz9ljqcfz.jpg" border="0" alt=" photo tooth-4_zpsz9ljqcfz.jpg"/></a>

Now it's time to actually **build** the **frame**. I used **5 mm thick anodized wire** which I bent by hand. I spent quite a few hours on this. Truth be told, if I had a CNC in my hands, I would just send the file to it without second thought. But on the other hand, I wouldn't say this process was a waste of time. Working this way, you come to appreciate specific properties of the material at hand which helps you build intuition.

<a href="http://s76.photobucket.com/user/paign10/media/tooth-5_zpspvym5tax.jpg.html" target="_blank"><img src="http://i76.photobucket.com/albums/j16/paign10/tooth-5_zpspvym5tax.jpg" border="0" alt=" photo tooth-5_zpspvym5tax.jpg"/></a>

<a href="http://s76.photobucket.com/user/paign10/media/Pixlr_20150327115802566_zpssrgmuz8v.jpg.html" target="_blank"><img src="http://i76.photobucket.com/albums/j16/paign10/Pixlr_20150327115802566_zpssrgmuz8v.jpg" border="0" align="right" hspace="10" height="200" alt=" photo Pixlr_20150327115802566_zpssrgmuz8v.jpg"/></a>

Obviously there are many ways you can **bend a metal**. The tools I used were a **dremel**, a **vice**, **tongue and groove joint pliers**, a piece of **copper pipe**, a **hammer**, and a **marker**. I placed the pipe around the wire, and then I would press against the vice to create step by step the curves. The pliers and hammer would come later to fix the spots where the use of the pipe was no longer an option. I used the dremel to cut the pieces and create notches on the really small curvatures where the wire was not able to bend enough.

After the frame was formed, the pieces were **welded** together. Then I **sanded** the frame, **cleaned** it from any lipids with **nitro thinner**, and **spray painted** with green paint. At least that's what I did the first time. Due to the galvanizing, the paint wasn't able to stick to the metal. So, I had to do it all over again. I used the dremel to remove most of the paint. I cleaned the frame once more with nitro thinner. Then I applied a layer of **Zinc-Aluminum spray**. Its use is for regalvanization and/or as **primer** (if interested, its color is silver and you can leave it as is). I let it **cure** for a day, and then **painted** it with the green spray. And then I came to realize that the adhesion got only a little better! I'm gonna try a few other things in the future.

<hr>

<a href="http://s76.photobucket.com/user/paign10/media/Pixlr_20150412125452721_zpsyrvxpyxj.jpg.html" target="_blank"><img src="http://i76.photobucket.com/albums/j16/paign10/Pixlr_20150412125452721_zpsyrvxpyxj.jpg" border="0" hspace="10" align="right" height="300" alt=" photo Pixlr_20150412125452721_zpsyrvxpyxj.jpg"/></a>

Now it's time for the **electronics**. I used **EL-Wire** for the lighting of the sign... green color for the "tooth part"-whatever, and blue color for the neuron. EL-Wire works with AC. So, I have an inverter for each of the two parts of the tooth. I also wanted to add some lighting effects on the sign, but I didn't have access nor experience with triacs. So, I thought about controlling the input of the inverters. With my limited knowledge and understanding of power electronics, my belief was that there shouldn't be a problem. But just in case, I **PWMed** only one of the inverters, so if anything happens to that inverter, I could load everything on the other. And it works so far!

EL-Wire is very... I mean veeeeeerrry convenient. It bends really easy and you can apply it just about anywhere. The one unfortunate thing about it is that it's not that bright. To give you an idea, the 5 m length wires, I got, consumed only 0.7 W of power at 12 V. So, in a bright area, it's not going to be noticeable. One last thing about EL-Wire is their inverters. They work at audible frequencies, and so they produce noise. You'll have to take measures to cover that noise.

You can cut an EL-Wire at any length you please. It's only a solid wire coated with phosphor and surrounded by two thin wires. The whole structure is protected with some PVC plastic. The center wire and the two outer wires are in parallel. You "don't need" to close any circuit. You just cut the EL-Wire to your length and make the necessary connections from one end. One terminal is the center wire, and another is the two thin wires (they are soldered together). To make the connections, cut the PVC with some wire strippers. Use a lighter to burn some material, expose, and then carefully pull the outer wires. Finally, use a knife to scrape away the phosphor and expose the center wire.

I used a **DS1307 RTC** module for timekeeping and the [TimeLord](http://swfltek.com/arduino/timelord.html) library to calculate **sunset times**, so the sign can operate autonomously. The TimeLord library is not that accurate, but that's not critical in this application.

<a href="http://s76.photobucket.com/user/paign10/media/Pixlr_20150414211357150_zpsue09p9w6.jpg.html" target="_blank"><img src="http://i76.photobucket.com/albums/j16/paign10/Pixlr_20150414211357150_zpsue09p9w6.jpg" border="0" align="left" width="300" hspace="10" alt=" photo Pixlr_20150414211357150_zpsue09p9w6.jpg"/></a>

I thought about using an **ATTiny85** for the brains of the system, but it wasn't time for experimentation. I wanted to get done with it. Instead I used and **got rid of** one of the `crappy` **Borderless Electronics** boards I had. This is a failed clone of the **Arduino Leonardo**. Then I built a shield to host the driver electronics and distribute power. Power, for both the Arduino and the EL-Wire, comes from just a 12 V power supply. Any one will do, since the power consumption is minimal. You can see the schematic built below.

<a href="http://s76.photobucket.com/user/paign10/media/schematic_zpsk1bbodad.png.html" target="_blank"><img src="http://i76.photobucket.com/albums/j16/paign10/schematic_zpsk1bbodad.png" border="0" alt=" photo schematic_zpsk1bbodad.png"/></a>

Then it was time for programming. I've programmed the sign to turn on at sunset, and turn off by 11:00 PM. The code as is can support turn off times up to 11:59 PM. As mentioned above, one of the inverters (the one for the neuron) is PWMed. That means visual effects can be applied. I've set it to pick randomly between 3 variations. With 50% probability, the neuron stays on for 20 s. With 25% probability, the neuron blinks for 20 s. And with the last 25% probability, the neuron fades in and out for 20 s.

<div><a href="http://s76.photobucket.com/user/paign10/media/Pixlr_20150414215519552_zpsevjchc6z.jpg.html" target="_blank"><img src="http://i76.photobucket.com/albums/j16/paign10/Pixlr_20150414215519552_zpsevjchc6z.jpg" border="0" align="left" width="230" hspace="10" alt=" photo Pixlr_20150414215519552_zpsevjchc6z.jpg"/></a></div>

When it's time for deployment, remember to comment out the `DEBUG` flag. In debugging mode, I'm using `Serial` to print status information. Apparently, upon reset, Arduino Leonardo needs to communicate with the other side for the Serial to be initialized. If the Leonardo is not connected to a computer, the board will get stuck within `setup`.

<div><a href="http://s76.photobucket.com/user/paign10/media/Pixlr_20150415211746673_zpsk0dzofzx.jpg.html" target="_blank"><img src="http://i76.photobucket.com/albums/j16/paign10/Pixlr_20150415211746673_zpsk0dzofzx.jpg" border="0" align="right" width="300" hspace="10" alt=" photo Pixlr_20150415211746673_zpsk0dzofzx.jpg"/></a></div>

Finally, I put everything in an enclosure, making sure to cover any dangerous or sensitive parts with some plastic sheet. I hung the sign with two strings, and covered the strings and cables with cylinders I fashioned from a piece of fabric. And that was it. The sign works perfectly. Though, the light could be stronger. And yet, overall the result is really sweet.

