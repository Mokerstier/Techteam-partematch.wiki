## Functionality
For users to add an event to their profile, so that others can match to it, they need acces to a wide arrange of festivals. It would be best practice to get this data dynamically without us supervising every event that is possible for the user to add. So, for users to add every festival that they like, it needs to come from a centralized source.
Therefore I researched several event API's to find the possibility where I could get festival data and make it addable to a profile.
I found these 3 API's:
- [https://www.predicthq.com/events/local-events](PredictHQ)  
- [https://developer.ticketmaster.com](Ticketmaster API)  
- [https://api.eventful.com](Eventful API)  

## PredictHQ
This API looked the most promising, since it's a paid world wide service wich advertises itself as a large player in the event API market. However after testing some searching with postman, I could in fact easily get results, although major festivals like Lowlands and Dekmantel were not available.

## Ticketmaster
Ticketmaster was my second hope, because I know they keep a large database of almost every event that happens. The Discovery API however only supports the USA market. I put in a request to get acces to the International discovery, but it's still pending

## Eventful
This API was my last hope, and I was not surprised to find out it only offered 6 events in Amsterdam in the next 2/3 months




