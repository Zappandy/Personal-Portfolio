Coding/Design part:
This round had a bit of object-oriented design. I was asked to write an EventTicketSystem, which would support selling different types of tickets (such as concerts, movies, sports events). The system had to be designed with scalability in mind, so that adding new types of tickets in the future wouldn’t require major changes to the logic.
I used a simple factory pattern to abstract the ticket types, with the core logic placed in a ticket seller class.
The interviewer challenged me a bit: "What if the pricing rules for each type of ticket are different?" I explained that I could use the strategy pattern to decouple this, and I felt this was a point that scored some extra points.
The code was a bit lengthy, and I finished it just in time. The interviewer said, "That’s pretty aligned with what I expected," and even smiled.

The system design part was to design an Amazon product recommendation system, which I personally felt was somewhat challenging.

amazon product recommendation system
SOURCE:
https://programhelp.net/en/vo/amazon-vo-interview-tips-for-easy-success/
