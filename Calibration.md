## How to calibrate your own sensor

It's easy to calibrate yourself. Preferrably you'd do this after installing the sensor into your project. The flow meter then benefits from increased precision within the flow range of your application. But you can also use the procedure in order to select a certain sensor from different specimen.

1. Load the [Calibration](https://github.com/sekdiy/FlowMeter/blob/master/examples/Calibration/Calibration.ino) example (in the folder `examples/`) into your Arduino and hook up your flow sensor.
2. Take a measuring cup, a bucket with scale or any suitable container of known size (depending on the flow rates you expect).
3. Enter your application's maximum flow rate (a.k.a. `capacity`) and the sensor's `kFactor` into the line where `MySensor` is defined (see [example](Examples#simulation-example)).
3. Apply flow and dial in a flow rate. Adjust until you get a stable reading.
4. Reset the Arduino and start filling your measurement container.
5. Once it's full (or filled to a reproducible level), take note of the current flow rate,
   nominal volume and actual (container level) volume at this time.
   Don't forget to empty your container afterwards.
6. Repeat steps 3 to 5 for ten evenly spaced flow rate settings.
   Preferrably you'd do multiple measurements per setting and average your results.

It is mandatory that you select **ten evenly spaced points**, as this is how calibration operates in the **FlowMeter** library.
Try to span the whole flow range that is relevant to your application.

Create a value table in which you record all the data. Use this table to derive the meter calibration (*M-Factor*) values as explained on the [properties](Properties#m-factor) page.

A possible template could look like this, your values will vary:

|    | flow rate (l/min)   | 2   | 4     | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 |
|----|---------------------|-----|-------|---|---|----|----|----|----|----|----|
| Va | actual volume (l)   | 0.3 | 0.45  |...|   |    |    |    |    |    |    |
| Vn | nominal volume (l)  | 0.2 | 0.4   |   |   |    |    |    |    |    |    |
| MF | proportion (Va/Vn)  | 1.5 | 1.125 |   |   |    |    |    |    |    |... |

Finally, enter your row of *M-Factors* into the program and save it:

```c++
// enter your own sensor properties here, including calibration points
FlowSensorProperties MySensor = {20.0f, 5.5f, {1.5, 1.125, ...}};
```

You can directly *prove* your calibration by re-measuring within the flow range you just calibrated for.

In case your calculated *M-Factors* all deviate into the same direction, maybe try to correct your *K-Factor* into that direction.

Please note that this simple, volumetric calibration procedure does not compensate for deviations that result from changes in liquid viscosity or temperature.
