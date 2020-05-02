# **Final Capstone Report**

## Introduction
The problem I am trying to solve is that I want to move to Orange County, California but there are many cities and I don’t know which one I would like best. I really enjoy going to breweries, so I want to find a city that has many breweries. Although this is not a "business" problem, it is something that is interesting to me. The target audience would be my wife and I.

## Data
I will first need to get location data for all cities in Orange County. I will find a website that lists the cities in Orange County along with the zip code. Once I have the zip code I can then retrieve the latitude and longitude similar to what was done in the previous exercise. 

With the city location data I will use Foursquare to find venues in that city which will contain categories such as "Fast Food", "Brewery", "Restaurant", etc. With this additional data I can find specific cities in Orange County that have more breweries than others.

## Methodology
I first searched on google for "Orange County zip codes". Once I found a website listing the cities, I parsed the data using beautifulsoup to create a dataframe containing Zip Code, City, and State. I then removed multiple occurrences of each city because one city can have multiple zip codes. Using the zip code from my dataframe, I queried the latitude and longitude for each zip code.

Using the latitude and longitude data, I searched Foursquare for venues nearby including the category of the venue. I then found the count of each venue category for each city to calculate the frequency of each category in the city. Once I had the frequency, I filtered the dataframe for cities where "Brewery" was included as one of the top venues.

## Results
There is one city where "Brewery" is one of the top venues and it also happens to be the number one top venue for the city of Silverado. This appears to be the best city for me.

## Discussion
There are many ways this analysis can be done. There are other cities in Orange County that have a higher total number of breweries, but I chose to analyze based on the density of breweries compared to other categories. 

## Conclusion
Choosing where to live is a big decision and requires significant research. There are obviously many other factors that will need to be analyzed to decide the best city for me, but I believe this is a good starting point. From here I can now analyze the housing prices, schools, crime rates, etc. to have a more complete picture of the city. 