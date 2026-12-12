# Garmin Apps

A collection of unconventional, minimalistic, elegant, open-source Garmin watch faces and apps.

![Faces](resources/graphics/WatchFacesHero1.png)

> ## Why?
> 
> While there is a vast selection of watch faces available from Garmin and third party designers and developers, it appears to be difficult to find elegant, simple, innovative designs that do not focus on displaying all possible metrics at once on the small screen.
> 
> The **Garmin Apps** collection aims at filling this gap.
> The presented watch faces have one **key design principle**: offer something new, carefully crafted, pleasant to look at, intriguing.
>
> Being a free and open-source project developed in spare time, Garmin Apps does not intend to provide a complete user experience.
> The customisation options are limited, some of the watch faces do not expose any user settings at all.
> This is partially by design (minimalism and simplicity), but contributions expanding the functionality are welcome.


## Availability

The watch faces and apps are available from the [Garmin Connect IQ Developer portal](https://apps.garmin.com/developer/84aa79b0-5787-481d-bb10-8c5015ac1158/apps).  

All of them were developed as open-source projects, and are available from GitHub. See links in the table below.

|Resource|Description|
|:-|:-|
|[Google fonts](https://fonts.google.com/)|The watch faces use open source fonts, downloaded from [Google fonts](https://fonts.google.com/) as True Type (scalable) fonts.|
|[`ttf2bmp`](https://github.com/wkusnierczyk/ttf2bmp)|Most Garmin watches do not support scalable fonts, and require bitmap fonts with specific sizes instead. For projects listed here, TTF fonts were converted to bitmaps (`.fnt` font description and `.png` font image files) using the open source tool [`ttf2bmp`](https://github.com/wkusnierczyk/ttf2bmp).|
|[`garmin-font-scaler`](https://github.com/wkusnierczyk/garmin-font-scaler)|To adapt the non-scalable bitmap fonts to various screen resolutions and shapes, the fonts were scaled using `ttf2bmp` with the open source automation tool [`garmin-font-scaler`](https://github.com/wkusnierczyk/garmin-font-scaler).|

## Watch faces

|Screenshot|Description|
|:-|:-|
|![Base Time](resources/graphics/BaseTime.png)|[**Base Time**](https://github.com/wkusnierczyk/garmin-base-time)<br /> Current time as base _n_ numerals, _n_ = 2..16.|
|![Binary Time](resources/graphics/BinaryTime.png)|[**Binary Time**](https://github.com/wkusnierczyk/garmin-binary-time)<br /> Current time as a grid of squares representing binary digits for hours, minutes, and seconds.|
|![Braille Time](resources/graphics/BrailleTime.png)|[**Braille Time**](https://github.com/wkusnierczyk/garmin-braille-time)<br /> Current time as Braille digits.|
|![Daynight Time](resources/graphics/DaynightTime.png)|[**Daynight Time**](https://github.com/wkusnierczyk/garmin-daynight-time)<br /> Current time as the position of the sun across the sky, with a greeting.|
|![English Time](resources/graphics/EnglishTime.png)|[**English Time**](https://github.com/wkusnierczyk/garmin-english-time)<br /> Current time as English words.|
|![Epoch Time](resources/graphics/EpochTime.png)|[**Epoch Time**](https://github.com/wkusnierczyk/garmin-epoch-time)<br /> Unix time since Epoch.|
|![Fancyfont Time](resources/graphics/FancyfontTime.png)|[**Fancyfont Time**](https://github.com/wkusnierczyk/garmin-fancyfont-time)<br /> Current time as English word for hours and digits for minutes, in a variety of beautiful fonts.|
|![French Time](resources/graphics/FrenchTime1.png)|[**French Time**](https://github.com/wkusnierczyk/garmin-french-time)<br /> Current time as French Revolutionary time (Decimal time).|
|![Heartrate Time](resources/graphics/HeartrateTime.png)|[**Heartrate Time**](https://github.com/wkusnierczyk/garmin-heartrate-time)<br /> Current time and heart rate, with the heart rate over a period recorded on the watch: as a timeline round the bezel (in Premium also in the centre), or as the time spent in each heart-rate band. See [its site](https://wkusnierczyk.github.io/garmin-heartrate-time/). In the Connect IQ store as [Lite](https://apps.garmin.com/apps/9fe6c212-044a-4535-abd4-cc93d48cd4d3) (the last 24 hours) and [Premium](https://apps.garmin.com/apps/0b696a8a-b05a-4198-8afb-81236382fd64) (the last hour, the day, the last 24 hours or the last 7 days).|
|![Matrix Time](resources/graphics/MatrixTime.png)|[**Matrix Time**](https://github.com/wkusnierczyk/garmin-matrix-time)<br /> Current time with animated Digital Rain in the background.|
|![Morse Time](resources/graphics/MorseTime.png)|[**Morse Time**](https://github.com/wkusnierczyk/garmin-morse-time)<br /> Current time as Morse digits.|
|![Piechart Time](resources/graphics/PiechartTime2.png)|[**Piechart Time**](https://github.com/wkusnierczyk/garmin-piechart-time)<br /> Current time as piecharts.|
|![Progress Time](resources/graphics/ProgressTime.png)|[**Progress Time**](https://github.com/wkusnierczyk/garmin-progress-time)<br /> Current time as progress bars.|
|![Radar Time](resources/graphics/RadarTime.png)|[**Radar Time**](https://github.com/wkusnierczyk/garmin-radar-time)<br /> Current time as radar screen.|
|![Roman Time](resources/graphics/RomanTime.png)|[**Roman Time**](https://github.com/wkusnierczyk/garmin-roman-time)<br /> Current time as Roman numerals.|
|![Swatch Time](resources/graphics/SwatchTime.png)|[**Swatch Time**](https://github.com/wkusnierczyk/garmin-swatch-time)<br /> Time in Biel, Switzerland, as Swatch beats.|

## Apps

|Screenshot|Description|
|:-|:-|
|![Rockits](resources/graphics/Rockits.png)|[**Rockits**](https://github.com/wkusnierczyk/garmin-rockits)<br /> A rock-shooting arcade game for round watches: turn, thrust and fire on the buttons, and shoot the rocks before they hit your ship. Premium adds a shield, rocks that bounce off each other, and steering by tilting the watch. Coming to the Connect IQ store as Lite and Premium.|
