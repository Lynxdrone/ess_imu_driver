^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Changelog for package ess_imu_driver
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

lynx-1.0.1 (2026-12-03)
-----------------------
Lynxdrone fork, based on upstream 1.0.1 (UART, G366PDG0).

* UART: open the serial port with TIOCEXCL (a second instance now fails
  with EBUSY instead of silently corrupting the byte stream)
* UART: bound every read with a 2 s poll() timeout (read() could block
  forever with VMIN=4 when the IMU did not answer, node ignored SIGINT)
* init: stop sampling, drain the line and software-reset the IMU before
  configuring it (RESET pin not wired: a previously killed driver left the
  IMU streaming and the next start failed with exit 255)
* init: fail fast with an explicit error when the IMU does not answer at
  all (only a power cycle recovers it, a USB reset does not)
* publish fixed orientation/gyro covariances and an adaptive linear
  acceleration covariance, inflated on acceleration spikes and relaxed
  back to nominal (accel_cov_threshold, accel_cov_max_factor,
  accel_cov_decay_time)
* add launch/g366.launch for the rover (/dev/G366PDG, 400 Sps, FIR Kaiser
  TAP=32 fc=100, vehicle attitude profile, mounting axis inversions,
  remap to /imu/data); same settings in g330_g365_g366.launch

1.0.1 (2023-11-30)
------------------

1.0.0 (2023-11-29)
------------------
* support UART or SPI in same package
* add publisher for temperature sensor data

