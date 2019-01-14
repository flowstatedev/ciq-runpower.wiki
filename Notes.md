* <sup>(T4)</sup> Note on custom zone names: if your zone has a letter in it (like "1b"), the text will be smaller, because non-numerical fonts are smaller on Garmin watches.
* <sup>(T5)</sup> The Power / Weight custom metric (example) formula in the settings has been corrected to:  
``power / (userweight_raw / 1000)``  
This ensures that your weight in kg (not lbs) will be used, even if your device settings use lbs for weight.
* <sup>(T5)</sup> The Work custom metric (example) formula in the settings has been corrected to:  
``power * timer / 1000``  
This gives you a much smaller number (in kJ instead of J) and should match the native Work metric.

* <sup>(T5)</sup> Note on custom metrics: currently the Power variable only supports native power, not power from a directly connected sensor. This could change in the future, if there's any interest in custom metrics.