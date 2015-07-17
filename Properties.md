<!-- TOC depth:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Flow sensor properties](#flow-sensor-properties)
- [Capaciy](#capaciy)
- [K-Factor](#k-factor)
- [M-Factor](#m-factor)
- [Turndown ratio](#turndown-ratio)

<!-- /TOC -->

# Flow sensor properties

There's a structure **FlowSensorProperties** in the library that you can use to customize the **FlowMeter** for your flow sensor:

```c++
typedef struct {
    double capacity;        // capacity
    double kFactor;         // k-factor
    double mFactor[10];     // m-factors
} FlowSensorProperties;
```

A default set of properties is supplied in order to get you started.

# Capaciy

One quality of a flow sensor is it's **capacity**, i.e. the maximum flow that it is able to handle without stalling or failing.

Sometimes the usable capacity of a sensor is smaller than its mechanical capabilities would suggest. See the [turndown ratio](#turndown-ratio) section for details.

The **FlowMeter** stores the sensor capacity in the `capacity` field of a `FlowSensorProperties` structure.

# K-Factor

This is the most important quality of the flow sensor you use.

In theory a flow sensor (as considered in this library) converts a frequency into a flow rate.

The conversion factor between frequency *f* and flow rate *Q* is called the **K-Factor** *KF*:

```math
KF = f / Q
 Q = f / KF
```

The **FlowMeter** stores the K-Factor in the `kFactor` field of a `FlowSensorProperties` structure.

# M-Factor

Practical flow sensors are non-ideal in that their output signal contains nonlinearities.

This error can be compensated by measuring volumes at different flow rates/frequencies/volumes and deriving a set of near-unity factors.

```math
MF = Q_actual / Q_nominal
   = f_actual / f_nominal
   = V_actual / V_nominal
```

The *meter factor* is applied during **FlowMeter's** internal calculations as follows (you don't need to do this yourself):

```math
Q_corrected = f / (KF / MF)
            = (f / KF) * MF
```

The **FlowMeter** stores the M-Factor in the `mFactor` field of a `FlowSensorProperties` structure. It can take ten data points, namely the deciles *0-10%* to *90-100%* of the sensor's `capacity` value.

If you don't provide individual `mFactor` values with your custom `FlowSensorProperties`, simply fill in the unity factor *1.0*.

# Turndown ratio

The [turndown ratio](https://en.wikipedia.org/wiki/Turndown_ratio#Flow_meters) can be referred to as the "rangeability" of a sensor. It describes the ratio between maximum and minimum flow rates at which the sensor can still deliver a usable signal.

```math
turndown ratio = Q_max / Q_min
```

The turndown ratio of a typical flow meter can be  [assumed](https://en.wikipedia.org/wiki/Turndown_ratio#Typical_turndown_ratio_of_various_meter_types) as approximately 10:1.

You should consider this when choosing a flow sensor for your purpose. As a general rule, refrain from using a sensor at its absolute maximum or minimum flow rate if you expect reliable results.
