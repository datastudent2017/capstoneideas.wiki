What is the problem you want to solve?
-
The amount of time that vehicles spend with their engine on but not moving is called "Idle Time". This can affect how much money the company spends on fuel. Approximately .8 gallons of gasoline are spent per hour of idling(1), and the company I work for currently spends ~6,000 hours of idling per year. This is over $100,000 of fuel spent idling each year. 

1) https://energy.gov/eere/vehicles/fact-861-february-23-2015-idle-fuel-consumption-selected-gasoline-and-diesel-vehicles

Who is your client and why do they care about this problem? In other words, what will your client DO or DECIDE based on your analysis that they wouldn’t have otherwise?
-
The client is Malin Corporation - a forklift and warehouse equipment dealer based out of Dallas Texas. They care about this problem as they have hundreds of techs that can potentially decrease their idle time and save the company money. Ideally we would find a way to help reduce idling by identifying outliers, trends, and so on. 

What data are you going to use for this? How will you acquire this data?
-
The data we will use is downloaded from the company's GPS system. The vendor for this data is InTouch GPS. 

In brief, outline your approach to solving this problem (knowing that this might change later).
-
The general approach would be:
*  First do basic descriptive stats and graphing on the idling data. We'd be looking for how long the average person idles, how often, and so on. Ideally we would locate outliers who may be driving up the total time. 
*  Next, we'd look for any correlation between other variables - such as driving in the city verses driving in the highway, total miles driven per year, total hours driven, and so on. This might give us more data we can use to help refine why people idle and how we can lower that time. 
*  Finally, we'd pick a certain set of attributes that we consider to be abnormal idling - for example: we might decide that staying idle over 45 minutes is abnormal. Once this attribute is identified, we would send alerts to managers and technicians when this abnormal idling is occurring, all the while attempting to get an idea as to why it is happening. For instance, it may be that people are running tools from their van, charging their laptop, etc. 
* We would then track to see if the total idle time is going down over the coming weeks. That way we could prove that we're lowering the amount of idle time, and saving the company money. 

What are your deliverables? Typically, this would include code, along with a paper and/or a slide deck.
-
The deliverable would be a juypter notebook with the data analysis, as well as a slide deck displaying the results, with a brief writeup. 

The long term trend would be tracked (outside of the scope of this capstone project) which would show if we are doing a good job in lowering and policing idle times.  