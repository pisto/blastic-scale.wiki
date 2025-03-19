The board shows the current weight and the progression of the submission to the Google Form on an LCD matrix, sized 8x12.

When powered on, the scale display the current weight continuously. After 60 seconds of no interaction with the user (no button press), the display is switched off. Press any button to turn it on again.

After placing your plastic on the scale, and after the reading has stabilized, you can start the submission procedure by using the ✓ (OK) button. The scale will take a more precise reading, and show it flashing on the LCD. After that, you will be able to select the plastic type: the LCD will show the plastic name (PET, HDPE, ...), select the correct one with the ← (PREVIOUS) or → (NEXT) buttons, and again confirm your selection with ✓ (OK). After that, the scale will begin the upload over the internet, and display a confirmation message once done.

The submission procedure gives limited diagnostics on the LCD in case of failures (wifi connection error or others). For debugging failures, it is suggested to attach the device to the USB cable and observe the serial console outputs during a failed upload.

## Weight encoding

Since the LCD can only show 3 digits, the position of the decimal point is encoded in a particular way to ensure the readability of the LCD screen.

Of each measure, only the three first most significant digits are shown. As an exception, the scale shows the single digit "0" if the weight is below the submission threshold (see `submit::threshold`).

For the purpose of showing the decimal point or the magnitude of a large reading, there are three cases, depending on the order (= power of 10) of the scale sensor reading:
- -1 <= order =< 2 (.100 <= reading < 1000): show the decimal point as expected, between digits (the dot is not shown for readings between 100 and 999, but it is shown on the left for readings between .100 and .999). All readings in this range need no transformation to get the actual weight value
- order < -1 (reading < .100): place to the bottom left x dots, where x is the number of zeroes counting from units. For example, "...127" with 3 dots to the left means 0.00127
- order > 2 (reading > 1000): place to the bottom right x dots, where x is the number of additional zeroes to the right. For example, "387." with 1 dots to the right means 3870.