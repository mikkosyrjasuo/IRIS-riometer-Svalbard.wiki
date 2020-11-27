# Data coding
## Phase coding

The data is transferred as serial data. The electronics comprise optocouplers as well as voltage-level converters and the output is a logic level signal that is then decoded. The original technical report from the Danish Meteorological Institute uses the word "phase coding", but in practice the implementation is similar to [Manchester coding](https://en.wikipedia.org/wiki/Manchester_code). The low-to-high or high-to-low transitions of the signal in the middle of the bit period determines whether the data bit is zero or one.

![Phase coding](https://raw.githubusercontent.com/mikkosyrjasuo/IRIS-riometer-Svalbard/main/WikiDiagrams/phasecoding1.PNG)

The data block starts with an 8-bit _preamble_ (`01010101`)and ends with an identical _postamble_.

## Data blocks

One data block contains 996 bits. One data block is transmitted every second, but the duration of the actual transmission is 0.75s, after which there is pause of 0.25s. The data word length is 12 bits, so there are 83 words in total.

| Word #| Description |
| --- | --- |
| 1 | Preamble + calibration count (`bbbb`) |
| 2-10 | A/D-converter #1, scans #1-#9 |
| 11-19 | A/D-converter #2, scans #1-#9 |
| 20-28 | A/D-converter #3, scans #1-#9 |
| 29-37 | A/D-converter #4, scans #1-#9 |
| 38-46 | A/D-converter #5, scans #1-#9 |
| 47-55 | A/D-converter #6, scans #1-#9 |
| 56-64 | A/D-converter #7, scans #1-#9 |
| 65-73 | A/D-converter #8, scans #1-#9 |
| 74-82 | A/D-converter #9, scans #1-#9 |
| 83 | `0000` + postamble |

In here, the A/D-converter channels 1 to 8 are the riometer measurements and the channel 9 is housekeeping data. The scans 1 to 8 are the antenna signals, while the scan 9 is from the noise generators (except for A/D-converter #9)
