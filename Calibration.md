<!-- TOC depth:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [How to calibrate your own sensor](#how-to-calibrate-your-own-sensor)
	- [Step-by-step procedure](#step-by-step-procedure)
	- [Collecting the results](#collecting-the-results)
	- [Value table](#value-table)
	- [Flow sensor properties](#flow-sensor-properties)
	- [Practical tips](#practical-tips)
	- [Limitations](#limitations)
- [Calibration Example: Garden irrigation](#calibration-example-garden-irrigation)
- [Calibration Example: Digimesa FHKSC](#calibration-example-digimesa-fhksc)
	- [Understanding the datasheet](#understanding-the-datasheet)
	- [Capacity and K-Factor](#capacity-and-k-factor)
	- [Flow range and turndown ratio](#flow-range-and-turndown-ratio)
	- [Mapping to scale](#mapping-to-scale)
	- [M-Factors](#m-factors)
	- [Putting it all together](#putting-it-all-together)

<!-- /TOC -->

# How to calibrate your own sensor

It's easy to calibrate yourself. Preferrably you'd do this after installing the sensor into your project. The flow meter then benefits from increased precision within the flow range of your application.

Please make sure you have read the chapter about [sensor properties](Properties) first.

## Step-by-step procedure

1. Load the [Calibration](https://github.com/sekdiy/FlowMeter/blob/master/examples/Calibration/Calibration.ino)
   example into your Arduino and hook up your flow sensor. For optimum results, use your final sensor setup, but keep in mind that you need some kind of valve to control and limit the flow.
2. Enter your project's `capacity` and your sensor's `kFactor`
   into the  line where `MySensor` is defined (see [example](Examples#simulation-example)). These figures can depend on your application and may deviate from the datasheet values, but make sure you understand your sensor's [turndown ratio](Properties#turndown-ratio).
3. Take a measuring cup, a bucket or any suitable container of known size
      (larger is better, within limits).
4. Apply flow and dial in a flow rate reading that is around 5% of your `capacity`. Adjust until you get a stable reading.
5. Reset the Arduino, start filling your (empty) measurement container and take note of the current flow rate.
6. Once it's filled to a reproducible level, stop the flow or divert it from the container.
   Note the nominal volume (*Vn*) and actual (container level) volume (*Va*) at this time. Instead of this purely *volumetric* approach, you could also go *gravimetric* and use a scale in order to determine the exact mass (Ma) of the collected liquid.
   Don't forget the tare weight.
7. Repeat steps 3 to 5 with a flow rate setting increased by 10 percentage points (i.e. at 15%, 25%, etc.).
   Preferrably you'd do multiple measurements per setting and average your results.

## Collecting the results

It is mandatory that you select **ten evenly spaced flow rates** between 0 and `capacity`, as this is how calibration operates in the **FlowMeter** library.

Use a value table in which you record all the data and derive the calibration factor (*M-Factor*) values as explained in the [properties](Properties#m-factor) chapter.

## Value table

A possible template (for use with water) could look like this, your values will vary:

| Q        | flow rate (l/min)               | 2   | 4     | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 |
|----------|---------------------------------|-----|-------|---|---|----|----|----|----|----|----|
| Va or Ma | actual volume (l) or mass (kg)  | 0.3 | 0.45  |...|   |    |    |    |    |    |    |
| Vn or Mn | nominal volume (l) or mass (kg) | 0.2 | 0.4   |   |   |    |    |    |    |    |    |
| MF       | proportion (Va/Vn or Ma/Mn)     | 1.5 | 1.125 |   |   |    |    |    |    |    |... |

## Flow sensor properties

Finally, enter your row of *M-Factor* values into the program and save it:

```c++
// enter your own sensor properties here, including calibration points
FlowSensorProperties MySensor = {20.0f, 5.5f, {1.5, 1.125, ...}};
```

## Practical tips

You can directly *prove* your calibration by loading the adjusted program into your Arduino and re-measuring within the flow range you just calibrated for.

In case your *M-Factors* all strongly deviate from [unity](https://en.wikipedia.org/w/index.php?title=Unity_%28mathematics%29&redirect=no) into the same direction, maybe try to correct your *K-Factor* into that direction.

## Limitations

Please note that this is a *simplified* calibration procedure. It doesn't compensate for changes in [viscosity](https://en.wikipedia.org/wiki/Viscosity) or [temperature](https://en.wikipedia.org/wiki/Standard_conditions_for_temperature_and_pressure), nor does it consider dirt or wear within the sensor.

# Calibration Example: Garden irrigation

| Q        | flow rate (l/min)               | 10   | 20     | 30 |
|----------|---------------------------------|-----|-------|---|---|----|----|----|----|----|----|
| Va or Ma | actual volume (l) or mass (kg)  | 30 | 30  | 30 |
| Vn or Mn | nominal volume (l) or mass (kg) | 29.5 | 30.7 | 29.5 |
| MF       | proportion (Va/Vn or Ma/Mn)     | 1.0169491525 | 0.9976720984 | 1,0169491525 |

```c++
// enter your own sensor properties here, including calibration points
FlowSensorProperties MySensor = {100.0f, 4.25f, {1,0169491525, 1,0169491525, 0,9976720984, 1,0169491525, 1, 1, 1, 1, 1, 1}};
```

# Calibration Example: Digimesa FHKSC

This example demonstrates how to use manufacturer provided information in order to generate a set of calibration data.

## Understanding the datasheet

Luckily, Digimesa displays a set of detailed diagrams for their flow meters in the [datasheet](documents/932-950xBxxx_GB_20V.pdf):

![Measurement Curve FHKSC](images/Measurement-Curve-FHKSC-1.00-mm.png)

## Capacity and K-Factor

In this example we calibrate a sensor with an 1 mm nozzle. For this type the datasheet lists `2382 pulses/liter`. We convert this to `39.7 Hz / (l/min)` as explained in the section about the [K-Factor](Properties#k-factor). The maximum flow rate, thus the sensor's `capacity`, is given as `0.4023 l/min`.

## Flow range and turndown ratio

The linear range practically starts around `0.1 l/min`, although Digimesa claims a value of `0.0333 l/min`.

For the sake of this example, let's pick the range from `0.125 l/min` to `0.375 l/min`, as it provides the lowest error band, which results in a [turndown ratio](Properties#turndown-ratio) of `0.375/0.125 = 3`.

## Mapping to scale

We now pick ten evenly spaced intervals between our lower limit `0.125 l/min` and our upper limit `0.375 l/min`, which corresponds to an interval size of `0.025 l/min`. For each of these intervals, we estimate the mean error over the interval width from the above diagram as a percentage.

## M-Factors

As a final conversion step, we can take these percentages and express them as factors (by normalizing to [unity](https://en.wikipedia.org/w/index.php?title=Unity_%28mathematics%29&redirect=no)):

```math
MF = (percentage / 100) + 1
```



| interval       | 1          | 2          | 3         | 4         | 5          | 6          | 7         | 8         | 9          | 10         |
|----------------|:----------:|:----------:|:---------:|:---------:|:----------:|:----------:|:---------:|:---------:|:----------:|:----------:|
| range (l/min)  | 0.125–0.15 | 0.15-0.175 | 0.175–0.2 | 0.2–0.225 | 0.225–0.25 | 0.25–0.275 | 0.275–0.3 | 0.3–0.325 | 0.325–0.35 | 0.35–0.375 |
| mean  (%)      | 0          | -0.5 | -0.75 | -0.8 | -0.75 | -0.6 | -0.5 | -0.25 | 0.125 | 0.6 |
| M-Factor        | 1.0 | 0.995 | 0.9925 | 0.992 | 0.9925 | 0.994 | 0.995 | 0.9975 | 1.00125 | 1.006 |

## Putting it all together

With a capacity of `0.4 l/min`, a *K-Factor* of `39.7 Hz / (l/min)` and *M-Factor* values as calculated in the table above, we can now provide a **FlowSensorProperties** structure as follows:

```c++
// let's provide our own sensor properties (without applying further calibration)
FlowSensorProperties MySensor = {0.4, 39.7, {1.0, 0.995, 0.9925, 0.992, 0.9925, 0.994, 0.995, 0.9975, 1.00125, 1.006}};
```
