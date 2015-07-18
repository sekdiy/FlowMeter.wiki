## How to calibrate your own sensor

It's easy to calibrate yourself. Preferrably you'd do this after installing the sensor into your project. The flow meter then benefits from increased precision within the flow range of your application.

Please make sure you have read the chapter about [sensor properties](Properties) first.

1. Load the [Calibration](https://github.com/sekdiy/FlowMeter/blob/master/examples/Calibration/Calibration.ino)
   example into your Arduino and hook up your flow sensor. For optimum results, use your final sensor setup, but keep in mind that you need some kind of valve to control and limit the flow.
2. Enter your project's `capacity` and your sensor's `kFactor`
   into the  line where `MySensor` is defined (see [example](Examples#simulation-example)). These figures can depend on your application and may deviate from the datasheet values, but make sure you understand your sensor's [turndown ratio](Properties#turndown-ratio).
3. Take a measuring cup, a bucket or any suitable container of known size
      (larger is better, within limits).
4. Apply flow and dial in a flow rate reading that is around 5% of your `capacity`. Adjust until you get a stable reading.
5. Reset the Arduino, start filling your (empty) measurement container and take note of the current flow rate.
6. Once it's filled to a reproducible level, stop the flow or remove the container.
   Note the nominal volume (*Vn*) and actual (container level) volume (*Va*) at this time. Instead of this purely *volumetric* approach, you could also go *gravimetric* and use a scale in order to determine the exact mass (Ma) of the collected liquid.
   Don't forget to empty your container afterwards.
7. Repeat steps 3 to 5 with a flow rate setting increased by 10 percentage points (i.e. at 15%, 25%, etc.).
   Preferrably you'd do multiple measurements per setting and average your results.

It is mandatory that you select **ten evenly spaced flow rates** between 0 and `capacity`, as this is how calibration operates in the **FlowMeter** library.

Now, create a value table in which you record all the data. Use it to derive the meter calibration (*M-Factor*) values as explained on the [properties](Properties#m-factor) page.

A possible template (for use with water) could look like this, your values will vary:

|    | flow rate (l/min)   | 2   | 4     | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 |
|----|---------------------|-----|-------|---|---|----|----|----|----|----|----|
| Va or Ma | actual volume (l) or mass (kg)   | 0.3 | 0.45  |...|   |    |    |    |    |    |    |
| Vn or Mn | nominal volume (l) or mass (kg) | 0.2 | 0.4   |   |   |    |    |    |    |    |    |
| MF | proportion (Va/Vn or Ma/Mn)  | 1.5 | 1.125 |   |   |    |    |    |    |    |... |

Finally, enter your row of *M-Factors* into the program and save it:

```c++
// enter your own sensor properties here, including calibration points
FlowSensorProperties MySensor = {20.0f, 5.5f, {1.5, 1.125, ...}};
```

You can directly *prove* your calibration by loading the adjusted program into your Arduino and re-measuring within the flow range you just calibrated for.

In case your *M-Factors* all strongly deviate from [unity](https://en.wikipedia.org/w/index.php?title=Unity_%28mathematics%29&redirect=no) into the same direction, maybe try to correct your *K-Factor* into that direction.

Please note that this is a *simplified* calibration procedure. It doesn't compensate for changes in [viscosity](https://en.wikipedia.org/wiki/Viscosity) or [temperature](https://en.wikipedia.org/wiki/Standard_conditions_for_temperature_and_pressure), nor does it consider dirt or wear within the sensor.
