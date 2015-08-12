<!-- TOC depth:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [1. How to calibrate your own sensor](#1-how-to-calibrate-your-own-sensor)
	- [Step-by-step procedure](#step-by-step-procedure)
	- [Collecting the results](#collecting-the-results)
	- [Value table](#value-table)
	- [Flow sensor properties](#flow-sensor-properties)
	- [Practical tips](#practical-tips)
	- [Limitations](#limitations)
- [2. Calibration Example: Irrigation with FS400A](#2-calibration-example-irrigation-with-fs400a)
	- [Capacity and flow rate](#capacity-and-flow-rate)
	- [Datasheet values](#datasheet-values)
	- [K-Factor](#k-factor)
	- [M-Factors](#m-factors)
	- [Value table](#value-table)
	- [Final sensor properties](#final-sensor-properties)
	- [Conclusion](#conclusion)
- [3. Calibration Example: Digimesa FHKSC](#3-calibration-example-digimesa-fhksc)
	- [Understanding the datasheet](#understanding-the-datasheet)
	- [Capacity and K-Factor](#capacity-and-k-factor)
	- [Flow range and turndown ratio](#flow-range-and-turndown-ratio)
	- [Mapping to scale](#mapping-to-scale)
	- [M-Factors](#m-factors)
	- [Value table](#value-table)
	- [Putting it all together](#putting-it-all-together)

<!-- /TOC -->

# 1. How to calibrate your own sensor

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

| flow rate Q (l/min)               | 2   | 4     | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 |
|----------|---------------------------------|-----|-------|---|---|----|----|----|----|----|----|
| actual volume Va (l) or mass Ma (kg)  | 0.3 | 0.45  |...|   |    |    |    |    |    |    |
| nominal volume Vn (l) or mass Mn (kg) | 0.2 | 0.4   |   |   |    |    |    |    |    |    |
| proportion MF (Va/Vn or Ma/Mn)     | 1.5 | 1.125 |   |   |    |    |    |    |    |... |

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

# 2. Calibration Example: Irrigation with FS400A

For a garden irrigation project that uses rain water and a [submersible pump](https://en.wikipedia.org/wiki/Submersible_pump) (Husqvarna/Gardena [1742](http://www.gardena.com/ca/en/water-management/irrigation-pump/comfort-rain-water-tank-4000-2-automatic/)), I needed a way to determine the amount of water that was distributed through a number of [solenoid valves](https://en.wikipedia.org/wiki/Solenoid_valve) (Baccara [Geva 75](http://www.baccara-geva.com/BaccaraIsrael/userdata/SendFile.asp?DBID=1&LNGID=1&GID=807) 1").

I evaluated the [FS400A](Sensors#fs400a) and found it acceptable for this particular application. This section contains the journal of what I did and why.

![Calibration Example: Irrigation with FS400A](images/FS400A-calibration.jpg)

## Capacity and flow rate

It turned out that my setup dictated some boundary conditions. The pump goes into intermittent shutdown somewhere below a flow rate around *10 l/min* due to lack of pressure drop (it turns on automatically when it detects a certain drop in output pressure). The valves allow a maximum flow rate of around *30 l/min* at *2 bar* pump pressure (they are adjustable, but present a bottleneck to the flow even when fully opened).

Luckily, this was fine in this application, as the irrigation controller would simply open one valve at a time, resulting in a flow rate in the range *15–30 l/min*.

Consequently, the sensor [capacity](Properties#capacity) turned out to be `30 l/min` with a system [turndown ratio](Properties#turndown-ratio) of `3`.

## Datasheet values

The FS400A sensor basically doesn't come with a datasheet at all. Moreover, I found it surprising that – besides the [basic sales information](Sensors#fs400a) – there doesn't seem to be any additional information available at all. This product clearly targets the low-cost market.

Retailers should at least state a proper  [K-Factor](Properties#k-factor) for this sensor, although not all of them do. Let's not speak of calibration factors or individual diagrams. What surpsised me the most, though, was that those retailers who did state a K-Factor didn't even agree on the same value. The span went from 4.5 to 56, a complete order of magnitude off!

## K-Factor

It quickly became clear that I had to determine all of the missing properties myself. The K-Factor can be approximated in an iterative process. I started at `4.5`, the value I found stated most commonly online.

I then took a *40 l* bucket with a scale (marked every *10 l*) and filled it up to the *30 l* mark while measuring. The [program](https://github.com/sekdiy/FlowMeter/blob/master/examples/Calibration/Calibration.ino) showed a discrepancy, the measured value was *28 l*. Not too bad for a cheap sensor, but we can do better.

So I calculated the correction factor from this first iteration as `28/30 ≈ 0.9333` (an error of *6.66%*) and adjusted the K-Factor for my next iteration to `0.9333 * 4.5 ≈ 4.2`.

What I found immediately was that the sensor characteristic was highly nonlinear at very low (bypassing the pump automatic) and very high (bypassing the valve) flow rates.

After a couple of iterations I was able to tie down the K-Factor to a value of `4.25 Hz / (l/min)`, the equivalent of `255 pulses/liter`.

## M-Factors

Now that I had stable results, I tried reproducing them at various flow rates within my desired range.

It turned out that my sensor didn't deviate much between *10* and *30 l/min*, so I decided that I could get by with less than ten measurement points (and interpolate the rest).

The [residual](https://en.wikipedia.org/wiki/Errors_and_residuals) error (*0.2 %*) at the center value was very small (considering my application), so I limited myself to only three [calibration](#1-how-to-calibrate-your-own-sensor) points: one for the lower bound, one for the center of the range and one for the upper bound.

The values at the boundaries even turned out to be the same, with the error (*1.7 %*) still being acceptable (considering my application).

## Value table

The following table contains the results of my measurements and the calculated M-Factor values for calibration:

| flow rate *Q* (l/min)               | 10   | 20     | 30 |
|----------|---------------------------------|-----|-------|---|---|----|----|----|----|----|----|
| actual volume *Va* (l)  | 30 | 30  | 30 |
| nominal volume *Vn* (l) | 29.5 | 30.7 | 29.5 |
| *MF* (*Va/Vn*)     | 1.0169491525 | 0.9976720984 | 1.0169491525 |

Since the **FlowMeter** library requires ten data points instead of the given three, the missing seven points have to be interpolated.

It could be argued that, in an irrigation scenario, one could live with an error of 2%.
In this case, the M-Factor values could even be ignored – provided that an individual K-Factor has been determined.

## Final sensor properties

I came up with two sets of sensor properties: a simple one without correcting the sub-2% residual and a complete one that contains interpolated M-Factor values:

```c++
// simple sensor properties, 2% error, no calibration points
FlowSensorProperties FS400A_simple = {30.0f, 4.25f, {1, 1, 1, 1, 1, 1, 1, 1, 1, 1}};

// complete sensor properties, including calibration points
FlowSensorProperties FS400A_complete = {30.0f, 4.25f, {1.01695, 1.01695, 1.01695, 1.01695, 1, 0.99767, 0.99767, 0.99767, 1, 1.01695}};
```

## Conclusion

I found it surprising how much the measured K-Factor differed from the advertised value (by around 12%).
There could be various ways to explain this,
the not too unlikely production outlier or just plain wrong advertisement only being some of them.

It could have been my measurement arrangement, there could have been air trapped in the sensor, the electrical signal could have been prone to [EMI](https://en.wikipedia.org/wiki/Electromagnetic_interference), there might be a timing issue in the software, etc.

Possible improvements include:
- mount the sensor vertically or with flow going upwards, easing air bleed (I had to patiently bleed prior to measuring);
- use proven measurement container, minimizing systematic offset;
- try alternate sampling algorithm (i.e. timer one instead of millis function), reducing software influences on detected signal frequency;
- compare *flying start and finish* to *standing start and stop* (see e.g. [TÜV NEL: The Calibration of Flow Meters](http://www.tuvnel.com/_x90lbm/The_Calibration_of_Flow_Meters.pdf), a comprehensive source on flow meter calibration), reducing influences from pump and valve transients;
- compare volumetric with gravimetric result.

*This goes to show how important it is to (re-) calibrate yourself.*

What I didn't find surprising, though, was how nonlinear the sensor behaved at low and very low flow rates.
The inexpensive construction (generic [POM](https://en.wikipedia.org/wiki/Polyoxymethylene) rotor rattling on a stainless steel needle, turbulences within the sensor housing, etc.) and the comparably low K-Factor all don't help.

# 3. Calibration Example: Digimesa FHKSC

This example demonstrates how to use manufacturer provided information in order to generate a set of calibration data.

## Understanding the datasheet

Luckily, Digimesa displays a set of detailed diagrams for their flow meters in the [datasheet](documents/932-950xBxxx_GB_20V.pdf). In this example we're calibrating a sensor that has a 1 mm nozzle:

![Measurement Curve FHKSC](images/Measurement-Curve-FHKSC-1.00-mm.png)

## Capacity and K-Factor

For this sensor type, the datasheet lists `2382 pulses/liter`.
We convert this to `39.7 Hz / (l/min)` as explained in the [K-Factor](Properties#k-factor) section.
The maximum flow rate, and thus the sensor's `capacity`, is given as `0.4023 l/min`.

## Flow range and turndown ratio

The linear range practically starts around `0.1 l/min`, although Digimesa claims a value of `0.0333 l/min`.
For the sake of this example, let's pick the range from `0.125 l/min` to `0.375 l/min`, as it provides the narrowest error band. This results in a [turndown ratio](Properties#turndown-ratio) of `0.375/0.125 = 3`.

## Mapping to scale

We now partition our selected range into ten evenly spaced intervals, which corresponds to an interval size of `0.025 l/min`. For each of these intervals, we estimate the mean error over the interval width from the above diagram as a percentage.

## M-Factors

As a final conversion step, we can take these percentages and express them as factors (by normalizing to [unity](https://en.wikipedia.org/w/index.php?title=Unity_%28mathematics%29&redirect=no)):

```math
MF = (percentage / 100) + 1
```

## Value table

| interval       | 1          | 2          | 3         | 4         | 5          | 6          | 7         | 8         | 9          | 10         |
|----------------|:----------:|:----------:|:---------:|:---------:|:----------:|:----------:|:---------:|:---------:|:----------:|:----------:|
| range (l/min)  | 0.125–0.15 | 0.15-0.175 | 0.175–0.2 | 0.2–0.225 | 0.225–0.25 | 0.25–0.275 | 0.275–0.3 | 0.3–0.325 | 0.325–0.35 | 0.35–0.375 |
| mean error (%)      | 0          | -0.5 | -0.75 | -0.8 | -0.75 | -0.6 | -0.5 | -0.25 | 0.125 | 0.6 |
| MF        | 1.0 | 0.995 | 0.9925 | 0.992 | 0.9925 | 0.994 | 0.995 | 0.9975 | 1.00125 | 1.006 |

## Putting it all together

With a *capacity* of `0.4 l/min`, a *K-Factor* of `39.7 Hz / (l/min)` and *M-Factor* values as calculated in the table above, we can now provide a **FlowSensorProperties** structure as follows:

```c++
// let's provide our own sensor properties (without applying further calibration)
FlowSensorProperties FHKCS_1mm_0deg = {0.4, 39.7, {1.0, 0.995, 0.9925, 0.992, 0.9925, 0.994, 0.995, 0.9975, 1.00125, 1.006}};
```

[![analytics](http://www.google-analytics.com/collect?v=1&t=pageview&dl=https%3A%2F%2Fgithub.com%2Fsekdiy%2FFlowMeter%2Fwiki%2FCalibration&cid=2238D739-76DE-4205-9768-2F3277FA2561&tid=UA-65656434-1&aip=1&dt=Calibration)]()
