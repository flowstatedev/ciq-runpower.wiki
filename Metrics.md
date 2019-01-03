## Available Metrics

Run Power supports 100s of metrics selected by any meaningful combo of the following:

* Overall (current/total), Lap, Last Lap
* Average, Minimum, Maximum, 3/10/30s avg (T3), or none of the above
* The following base metrics:
  * Time, Distance, Pace, Speed, Cadence, HR, Power, Power Zone, Efficiency Factor, Efficiency Index, Power/HR, Running Effectiveness
  * (T1) Calories, Elevation, Ascent, Descent
  * (T2) HR Zone, HR %Max, HRR%, %FTP
  * (T3) Normalized Power, NP Zone, Intensity Factor
  * (T5) Custom Metric A, Custom Metric B

e.g. Available power metrics:  
Power, Avg Power, Min Power, Max Power, 3s/10s/30s Power (T3), and (Min/Max/Current) NP (T3)  
For the current and last lap: Avg, Min, Max and (Min/Max/Current) NP (T3) are available

## Derived Metrics
Metric | Formula
--- | ---
Efficiency Factor |	Speed in m/min / HR
Efficiency Index |	Speed in m/min / Power
Running Effectiveness	|Speed in m/s / (Power / Weight in kg)
Normalized Power |	Average((30 second Power)<sup>4</sup>)<sup>0.25</sup>
%FTP |	Power / FTP
Intensity Factor	 | Normalized Power / FTP