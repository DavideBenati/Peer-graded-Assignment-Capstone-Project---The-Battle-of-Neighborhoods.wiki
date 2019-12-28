Welcome to the Peer-graded-Assignment-Capstone-Project---The-Battle-of-Neighborhoods wiki!
# Peer-graded-Assignment-Capstone-Project---The-Battle-of-Neighborhoods
Peer-graded Assignment: Capstone Project - The Battle of Neighborhoods

# Week 2 Assignment

This week, you will continue working on your capstone project.
---

# INTRODUCTION
## Scenario

As Italian abroad, a potential customer would like to open a traditional Italian pizzeria in Switzerland, more specifically in Basel.
This is a project that many people already attempted in the past, but only a few succeeded.
The customer is really willing to start his new business, but he is afraid that a simple business plan would not be enough in order to succeed.
Some of the concern of the customers are:

1. How many restaurants are already in Basel
2. How many of them already offer ethical food
3. How many Pizzeria are there in Basel and surrounding
4. What is the best area where to open eventually
5. What could be the expected income of his Pizzeria

There are also many other questions that customers could have not considered so far, but that an efficient data scientist could propose and include in his analysis. Some examples could be:

1. Criminality in various neighborhoods.
2. Corruption.
3. Average salaries for staff.
...

## Project

The idea of the project is the creation of a model capable to predict the success of a new Restaurant in a city similar to Basel (midsize European city).

A high-level approach could be:

- The customer decides what kind of restaurant wants to open and what is the target city
- A website like Tripadvisor scrapped for the restaurant list in the selected city
- Each restaurant is enriched with geographical data
- The historical crime within a predetermined distance of all venues are obtained
- A map is presented showing restaurant and crime statistics of the area
- Areas are also evaluated in term of prestige and number of inhabitants

The main data science aspect of this project including:

- Data Acquisition and Data Cleansing
- Data Analysis
- Machine Learning and Prediction

# DATA

## In this section there will be a summary of the data that will be used for the completion of the project.

The principal source of data are the official statistics provided by Basel-Land website:
https://www.statistik.bs.ch/zahlen/tabellen/1-bevoelkerung/bestand-struktur.html
From this website will be possible to extract and scrumble:

- Name and area of the various districts:

![Quarters](https://user-images.githubusercontent.com/58824292/71520533-ea6a0200-28bc-11ea-85f3-d6a4efb0f53d.JPG)

- Population data (Local and immigrants):

![Population Dats](https://user-images.githubusercontent.com/58824292/71520850-7c263f00-28be-11ea-85b4-d14fb863f99a.JPG)

- Social Welfare quota & Net worth distribution

![Income Per District](https://user-images.githubusercontent.com/58824292/71520880-a677fc80-28be-11ea-8b81-cce1bc869350.JPG)

- Pizzerias in the area 

We will also scramble data from Tripadvisor, in order to understand actual Pizzerias distribution and average ranking and price evaluation.
https://www.tripadvisor.com/Restaurants-g188049-Basel.html

![Tripadvisor](https://user-images.githubusercontent.com/58824292/71520951-fc4ca480-28be-11ea-8ed1-ff109550c090.JPG)

It has been decided to use GeoPy: https://geopy.readthedocs.io/ for the Latitude and Longitude extrapolation and correlation with the various neighborhoods.

These data will provide the answer to the following question:

There is room to open a new Pizzeria in Basel and, if so, where to open it?

# METHODOLOGY

## In this section we discuss and describe any exploratory data analysis that you did, any inferential statistical testing that you performed, if any, and what machine learnings were used and why.

Our main goal is to understand if there is room to open a new pizzeria in Basel.

## Analytic Approach
Basel is a medium-small city with less than 200,000.00 citizens and 24 neighborhoods. 
The first step is to better understand the composition of Basel neighborhoods, clustering the various quarters in an exploratory Data Analysis.

## Exploratory Data Analysis

1.  From https://www.statistik.bs.ch/zahlen/tabellen/1-bevoelkerung/bestand-struktur.html itis possible to download many different.csv files (data are in german). The most interesting ones are:
* BaselDistricts
* IncomePerDistrict
* PopulationPerDistrict

From the first file, we start exploring data plotting the magnitude of various districts.

![District Dimension](https://user-images.githubusercontent.com/58824292/71521704-1c319780-28c2-11ea-8275-1833f3442566.JPG)

The next step is to link neighborhoods with their Latitude and Longitude.
To do so we take advantage of **geopy library**: _!pip install geopy_.

In the below table the result:

![Latitude Longitude](https://user-images.githubusercontent.com/58824292/71521816-919d6800-28c2-11ea-952d-ae4873b20fc8.JPG)

Let now plot Basel city map, and as the second step let map the various neighborhoods.

In order to do so we need to import the following libraries:

`_!conda install -c conda-forge folium=0.5.0 --yes_`

`_import folium_`

`_print('Folium installed and imported!')_`

First of all, we need to identify Basel Latitude and Longitude:

Latitude: 47.55

Longitude: 7.6

![Basel Map](https://user-images.githubusercontent.com/58824292/71530686-5b281300-28eb-11ea-9b14-e76a476c5d39.JPG)

We need now to map the various neighborhoods using _folium.features.CircleMarker_

![Basel mapped](https://user-images.githubusercontent.com/58824292/71530761-c1149a80-28eb-11ea-9662-9a0b18596347.JPG)

Let now focus on the distribution of income per district, both in tabular and in graphical format.

 ![Income Per District](https://user-images.githubusercontent.com/58824292/71530877-6d568100-28ec-11ea-99a4-75f91d669d62.JPG)

![Income Per District graph](https://user-images.githubusercontent.com/58824292/71530878-6d568100-28ec-11ea-8608-3c878a3383a2.JPG)

![Total Income per district](https://user-images.githubusercontent.com/58824292/71531369-ae4f9500-28ee-11ea-9b49-d1113993272c.png)

So we can extract the top 10 districs in terms of income.
 ![top10income](https://user-images.githubusercontent.com/58824292/71531040-2ae17400-28ed-11ea-824d-f0d1023b2f76.JPG)

In the same way, we can analyze the population living in each district, segregating locals and immigrants.

![PopulationDistrict](https://user-images.githubusercontent.com/58824292/71531167-c4a92100-28ed-11ea-8701-0acbd03a032c.JPG)

![PopulationDistrictimage](https://user-images.githubusercontent.com/58824292/71531168-c541b780-28ed-11ea-8fab-a726c62d9cde.png)

Top 10 ranking is below:

![Pop10district](https://user-images.githubusercontent.com/58824292/71531247-16ea4200-28ee-11ea-8f87-51a3855d0318.JPG)

We need now to figure out how is the actual Pizzeria market in Basel.
In order to do so, we are going to scramble data from **TRIPADVISOR**. The results are saved in .csv file as per the below image.
Data Scrambled are:

* Restaurant Name
* Price [0-5]
* Evaluation[0-5]
* Location

From the location, it is possible as well to extrapolate related latitude and longitude, clustering the restaurants altogether, according to the respective area.

![TripadvisorMap](https://user-images.githubusercontent.com/58824292/71531590-a3493480-28ef-11ea-9dd3-490a830b9b51.JPG)

Next stage is to link Pizzerias and neighborhoods, this is possible through the code below:

`from folium import plugins`

`# let's start again with a clean copy of the map of San Francisco`
`Basel_Map = folium.Map(location=[47.55, 7.6], zoom_start=13)`

`# instantiate a mark cluster object for the incidents in the dataframe`
`Basel_Pizzerias = plugins.MarkerCluster().add_to(Basel_Map)`

`# loop through the dataframe and add each data point to the mark cluster`
`for lat, lng, label, in zip(Basel_Pizzeria.Latitude, Basel_Pizzeria.Longitude, Basel_Pizzeria.District):`
    `folium.Marker(`
        `location=[lat, lng],`
        `icon=None,`
       `popup=label,`
    `).add_to(Basel_Pizzerias)`

`# display map`
`Basel_Map`

![Tripadvisor Pizzeria](https://user-images.githubusercontent.com/58824292/71531591-a3493480-28ef-11ea-82ae-17991efb8d08.JPG)

We now have all the data in order to produce some results.

# RESULTS

We now have all the tools to collect useful results. As a matter of fact, we now know the number of Pizzeria, with average price and ranking for each district.

![Pizzavaluerank](https://user-images.githubusercontent.com/58824292/71546228-1b1d6a80-2995-11ea-9d13-fa1ddd200cd7.JPG)

We can also plot the result for better visibility.

![plot](https://user-images.githubusercontent.com/58824292/71546249-51f38080-2995-11ea-9ae2-12b7660c5105.JPG)

We can now put together all data in the same dataframe, listing in the same row all data related to the same district.
It is useful as well adding a new column, showing how the ratio between citizens and pizzerias in each district.

`Citizens_Pizzeria = Overall_Basel.Total / Overall_Basel['Pizzeria number']`

`Overall_Basel['Citizens/Pizzeria'] = Citizens_Pizzeria`

`Overall_Basel`

Below the result.

![complete](https://user-images.githubusercontent.com/58824292/71546299-c2020680-2995-11ea-9156-15c7a3d12a2a.JPG)

The table is already readable by itself, anyway it will be useful highlight the maximum and mim^nimum values for each column.

![maximim](https://user-images.githubusercontent.com/58824292/71546322-11483700-2996-11ea-9df8-07b7ca37790e.JPG)

![minimum](https://user-images.githubusercontent.com/58824292/71546324-11483700-2996-11ea-9b12-d23e07beb69c.JPG)

We can now use the below code in order to extrapolate the best District for each column:

`test = Overall_Basel.set_index('District').select_dtypes('number')`

`test.head()`

`idx = test.idxmax()`

`idx`

Below the result.

![max1](https://user-images.githubusercontent.com/58824292/71546380-8d427f00-2996-11ea-99cf-8a35ca065572.JPG)

Anyway, it seems that there is more than one main parameter that should trigger our decision.
For this reason, we adapt the code in order to consider more than one parameter. Please refer to the code below.

`test = Overall_Basel.set_index(['District','Citizens/Pizzeria','Summe']).select_dtypes('number')`

![sample](https://user-images.githubusercontent.com/58824292/71546444-2a051c80-2997-11ea-8eb1-15364cf16326.JPG)

The results are shown below.

![Results](https://user-images.githubusercontent.com/58824292/71546465-5751ca80-2997-11ea-9bfa-98ffef2b8f95.JPG)

# DISCUSSION

The data clearly show that there is still room for a new Pizzeria in Basel.
From the data we can state the following:

1. The 47 Pizzerias currently in Basel are considered expansive but with average quality.
2. Basel is a rich city, where each citizen has an overall average income of 53.000,00 CHF
3. There are 5 quarters were it seems to e profitable open a new Pizzeria:
* Bettingen
* Bruderholz
* Clara
* Riehen
* St. Johann

Among all of them, the one with the best combination of population, average income, other potential competitors in the area is ** Bettingen**.

# CONCLUSION

As a matter of fact, this analysis has been performed with limited data and with a very tight timeline.
Anyway with the data available and with the analysis performed it was possible to:

* Analyze Basel Neighborouds main characteristics 
* Analyze current Pizzerias location, prices, and ranking
* Propose the best locations where to open a new pizzeria, according to the data available.



