This was a part of a case study for Google Data Analytic Certification.     

**Ask**    
Business Task    
Analyze smart device data of non-Bellabeat devices to identify trends with the intention to help guide Bellabeat marketing team strategize for the future of one of their smart devices.

Key Stakeholders    
Urška Sršen: Bellabeat's cofounder and Chief Creative Officer

Sando Mur: Mathematician and cofounder    

Bellabeat marketing analytic team: Team responsible for guiding Bellabeat's marketing strategy    


**Prepare**    
FitBit Fitness Tracker Data (CCO: Public Domain, dataset made available through Mobius): This Kaggle data set contains personal fitness tracker from thirty fitbit users. Thirty elibible Fitbit users consented to the submission of personal tracker data, including minute-level output for physicl activity, heart rate, and sleep monitoring information about daily activity, steps, and hear rate that can be used to explore users' habits.

**Data Integrity**    
Reliable: Low, small sample size of "30-35" participants.    
Original: Low. Third party data collected by Amazon Mechanical Turk.    
Comprehensive: Medium. Includes minute-level output for physical activity, heart rate, and sleep monitoring.    
Current: Low. Data is from 2016.    
Credible: High. Publicly available on Kaggle.    

**Process    **
Setting up Environment:    
Kaggle notebook is has many packages "pre-installed", so we will be loading R packages to conduct data manipulation and cleaning.

I imported the FitBit Fitness Tracker Data from Kaggle. Focusing on daily activity, hourly steps, minutes slept and weight log info between March 12, 2016 - May 12, 2016.

**Cleaning Data**    
* Checked for and removed any duplicates. Identified how many participants were in daily activity, hourly steps, minutes slept and weight log information.

* For some tables, time was in the 12 hour fomat. I decided to keep the 12 hour format for those tables by adding tow columns for date only and 12hr time.

* There were 525 duplicates in min_sleep1 removed and 198034 remained. There were 543 duplicates in min_sleep2 removed and 187978 remained.

* Not all fields were filed out in the weight log tables. The most common column with missing data is Fat, which is the percentage of body fat.

* The number of participants varies from the number of particitpants the dataset originally stated, "thirty fitbit users". There are up to 35 users. Not all users participated in all areas that were tracked, i.e. weight_log and mins_sleep.

* The weight_log participants are very low. 31.43% of participants of daily_activity1 and 24.24% of participants of daily_activity2 participated in weight_log.

* Since the number of participants was inaccurate, I wanted to check to see how many days were accouted for in the quarter activity table. March 12, 2016 to May 12, 2016 is 61 days.
* I will look at the sleep data in the future after I create a new table (sleep_daily) to perform calculations on.

* Created groups of activity level to perform calculations on. These activity levels were Sedentary, Lightly Active, Fairly Active, and Very Active.

* 37.14% of participants fell into the Sedentary group

* 22.86 % of participants fell into the Fairly Active group.

* 20% of participants fell into the Lightly Active or Very Active group

**Share & Act**    
Weight log has very limited participation. Insights gained from this category will not be reliable due to participation size. It appears that participants did not log all information for weight. There were 8-11 people who participated.
    
Total number of participants is ranged from 33 to 35 for daily activity and hourly steps. Interesting that hourly steps 1 and daily activity 1 does not have the same number of participants. Both number of participants from each dataset are higher than what was reported as participants, "30 users".
    
There were 23-24 sleep participants.
    
Of the 61 days between March 12, 2016 and May 12, 2016, there was sleep data for 33 days, weight log data 44 days, and daily activity data for 62 days.
    
What are some trends in smart devices usage?    

There was a high number of Sedentary participants.    
* On average, Sedentary participants burned more calories and took less steps than Lightly Active participants.
While in bed, participants spent 64 minutes awake or restless, however the sample size was very low as this was only 7.8% of the participants.
* Sunday is the "least active" day averaging 6,606 steps, however, the most popular day for participants to "weigh-in" in their weight log.
* Hours with most step activity were 2 PM, 5 PM, 6 PM, and 7 PM.
* 5 AM, 6 AM, 9 PM and 10 PM were the hours that had activiy that could potentially be imporved.

How could these trends apply to Bellabeat customers?    
* A lot of people work 9 AM - 5 PM jobs which leaves limited time before work to be active. It is reasonable to believe Bellabeat customers follow the trend of being more active during the "post work" of 5 PM, 6 PM and 7 PM.
* A lot of people also have jobs where they do not move a lot, meaning they could have a lot of customers that fall into the "Sedentary" category of activity.

How could these trends help influence Bellabeat marketing strategy?    
* For users who are active in the morning, they could receive push notifications to take more steps or a short guided workout. This could help users start their day off activated.
* For users who are spend time in bed with out sleeping, they could receive guided meditations to encourage sleep if late in the day or receive push notifications to take more steps. Additionally, Bellabeat could create "challenges" to encourage users who want to get out of bed sooner.
* Since Sunday and Tuesday are the least movement day, Bellabeat could counsider hosting fitness events or partnering with social walking or run clubs to encourage activity.
