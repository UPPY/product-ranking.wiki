### **Functional Requirement**

API to return the top K best selling products by category in a given time range (start time and end time). The end time is optional and if not specified is the current timestamp

### **Assumptions**

1. The hourly feed is available at a given dropbox location and the generation of that sales feed is beyond the scope of this design. It is assumed that the **sales feed is raw and does not include any summarisation/aggregation** before the feed is generated.
> > > The assumed schema for sales feed is :-
> > > `Product Id, Product Category, Transaction time stamp`
2. The start time and end time need to have precision of hour. i.e start/time time can be 03-08-2021T14:00:00TZ and if it has minutes/seconds, will be rounded off to nearest hour


