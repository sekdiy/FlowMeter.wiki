[![analytics](http://www.google-analytics.com/collect?v=1&t=pageview&dl=https%3A%2F%2Fgithub.com%2Fsekdiy%2FFlowMeter%2Fwiki%2FSensors&cid=2238D739-76DE-4205-9768-2F3277FA2561&tid=UA-65656434-2&aip=1&dt=Sensors)]()

Below are some sensors that I came across while working on the library. There are many more out there and the best choice strongly depends on the application.

#### FS300A

* Flow rate range: 1–60 l/min
* Precision: 3% (flow rate from 1L/min to 10L/min)
* K-Factor: 5.5

Source: [Seed Studio](http://www.seeedstudio.com/wiki/G3/4_Water_Flow_sensor).

![FS300A](images/P21408651.jpg)

Note that while the range figure suggests a turndown ratio of 60:1, the limits to the precision figure indicate an actual turndown ratio of 10:1.

![Flow Rate vs. Frequency](images/G34_Flow_rate_to_frequency.jpg)

The flow rate vs. frequency diagram shows two slightly different specimen of the same sensor type. While the difference may seem small, your sensor may vary.

#### FS400A

* Flow rate range: 1–60 l/min
* Precision: none stated
* K-Factor: 4.5 (sometimes falsely stated as 56)

Source: [Ultisolar](http://ultisensor.com/post/G1-Hall-Effect-Flow-Sensor-USN-HS10TA-1-60Lmin.html)

![FS400A](images/USN-HS10TA.jpg)

This sensor is similar to the FS300A.
Suitable wherever precision isn't crucial.

![Flow Rate vs. Frequency](images/G1_pro3.jpg)

The values in this diagram indicate a different K-Factor for this sensor model (i.e. different frequency per flow rate values). This is a direct result of the larger impeller compared to the FS300A.

It can also be adverse to assume linearity over the whole turndown ratio, let alone the complete range. Note how the diagram starts at *2 l/min* and ends at *10 l/min*, that's a linear range of only 5:1.

#### FHKSC

* Flow rate range: 0.05–1.2 l/min (depending on model)
* Precision: 2%
* Repeatability: 0.25%
* K-Factor: 20–40 (see [datasheet](documents/932-950xBxxx_GB_20V.pdf))

Source: [Digimesa](http://www.digmesa.com/product-details/flow-sensor-fhksc/)

![FHKSC](images/FHKSC.jpg)

A rather well documented flow sensor for the vending machine industry. Suitable in applications with lower pressures and flow rates.

Higher precision than the above examples, calibration factors can be derived from the datasheet.
