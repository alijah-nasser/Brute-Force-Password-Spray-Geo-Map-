# Brute-Force-Password-Spray-Geo-Map-
This Microsoft Defender XDR Advanced Hunting query identifies potentially suspicious login activity over the last 30 days, looking for accounts with more than 10 failed login attempts followed by at least one successful login from the same IP address and device. 

*Note: Time Generated can be adjusted to visualize a larger or shorter timespan. 

(Below is an example visualization based on data provided and applied to Sentinel Workbook JSON data.)

<img width="1643" height="845" alt="Screenshot 2026-12-13 at 11 37 33 PM" src="https://github.com/user-attachments/assets/337c13ae-4be6-4e67-8dc5-1cda0fefcb5e" />


Use Case:
The security objective is to identify brute force or password spraying activity where an attacker may have eventually obtained valid credentials and successfully authenticated.

What the query does

1. Collects login events: Retrieves successful and failed login attempts from the last 30 days.

2. Filters activity: Excludes events without a remote IP address.

3. Aggregates login attempts: Groups activity by account, device, and remote IP, counting failed and successful attempts and recording their timestamps.

4. Identifies suspicious behavior: Flags accounts with more than 10 failed attempts, at least one successful login, and a successful login occurring after the most recent failure.

5. Enriches geographic data: Uses the remote IP to identify the approximate country, state, city, latitude, and longitude.

6. Calculates time difference: Measures the time between the last failed and last successful login.

7. Assigns a confidence score: Calculates a score from 0–100 based on failed login volume, successful authentication, and geographic enrichment availability.

8. Classifies risk: Labels activity as Low, Medium, or High confidence.

9. Displays results: Shows account details, login statistics, geographic information, timestamps, and confidence scores, sorted by highest score first.

Confidence scoring model:


Detection indicator
Points
More than 10 failed attempts
30
Successful login after last failure
25
More than 20 failed attempts
15
Geographic information unavailable
0
Geographic location enrichment available
10
More than 50 failed attempts
20


How to interpret the confidence score (It is heuristic, so not statistically calibrated for probability of compromise):


Score
Criticality Level
Interpretation
80–100
High
Stronger collection of suspicious indicators.
50–79
Medium
Suspicious authentication activity requiring investigation.
0–49
Low
Lower confidence based on the available indicators.





























