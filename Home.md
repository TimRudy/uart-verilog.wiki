Welcome -

**Jan 5, 2023 Current notes**

The code is good to go now. A couple of bug fixes completed end of 2022, and I checked over all the waveforms and filed them as base reference (see screenshots of some of the tests).

Completion for tests is the following:
- I might add a couple more, I am thinking of scenarios;  
  one example: Receiver {done} & {busy} signals between one transaction and the next: Should {busy} drop, when should it, and does it test out correctly?
- Create page displaying the images of waveforms (selected ones) with pertinent description for each
- I have a code-coverage cross-reference too: it links conditionals/blocks in the code to the tests where that block applies

One more awesome thing:
- Add an .ice device of this UART, to download, for Icestudio
