# General information about the RF hardware
Model: FishFinder XJ-01 Wireless

## XN297
"Datasheet" for the RF chip: [xn297](https://webcache.googleusercontent.com/search?q=cache:5VCdoyaVkooJ:https://opendevices.ru/wp-content/uploads/2017/03/XN297-Low-Power-2.4GHz-GFSK-Transceiver.pdf+&cd=8&hl=en&ct=clnk&gl=uk)


### Reverse engineer
https://mcumix.blogspot.co.uk/2016/07/reverse-engineering-24ghz-rf-chip-xn297.html

https://github.com/victzh/xn297_reveng

# How does the device works
2 parts, 
- the screen that receive sonar, temperature, battery level from the second part
- the sonar

The sonar knows when the screen is listening (a led blinks)


# Progress
We managed to see the 2 vertical bands in a waterfall corresponding to the 2 frequencies of the GFSK around 2.400126GHz.

Attempt to demodulate the signal, using a gqrx fm demodulator doesn't seem to work, (signal very weak as well), probably need to tweak gain?

## Next steps
- try to see what is in victzh/xn297_reveng (what/how can we recycle it)
- demodulate the signal to see if we have similar header for example
- 



