### **Functional Requirement**

API to return the top K best selling products by category in a given time range (start time and end time). The end time is optional and if not specified is the current timestamp

### **Assumptions**

1. The hourly feed is available at a given dropbox location and the generation of that sales feed is beyond the scope of this design. It is assumed that the **sales feed is raw and does not include any summarisation/aggregation** before the feed is generated.
> > > The assumed schema for sales feed is :-
> > > `Product Id, Product Category, Transaction time stamp`
2. The start time and end time need to have precision of hour. i.e start/time time can be 03-08-2021T14:00:00TZ and if it has minutes/seconds, will be rounded off to nearest hour.
3. The maximum period for which the information can be queried is 1 year (The non functional requirements for the API can be met for the range of an year and anything beyond that can be report generation)

### **Capacity estimation and calculations**

Number of products 100 Million
Number of categories 1000

### **High level design**

### **Low level design**

* **Design for the map reduce component**
* **Design for the top selling products API**
* **Rest API endpoint**
    * URL :- `/v1/category/{categoryId}?limit={k}&start={start}&end={end}`
     > > > 1. k is the number of products requested, Optional and defaults to 20
     > > > 1. end is the end time for which the summary is needed. It defaults to the current timestamp's last hour.e.g if the time is 20:36, it defaults to 20:00
     > > > 1. start is the time from which the summary is needed, Optional and defaults to (end - 24 hrs)
    * HTTP Method :- GET
    * HTTP Headers :- Authorisation : `Bearer token or Api key` and Content-Type : `application/json`
    * Sample response :- 
    `{\n
"page" : 1,<br/>
"pageSize" : 20,<br/>
"totalCount": 1068,<br/>
"items": [<br/>
 {<br/>
  "productId": "XXXXX",<br/>
  "name": "test prod1",<br/>
  "totalSales": 297<br/>
 },<br/>
 {<br/>
  "productId": "YYYYY",<br/>
  "name": "test prod2",<br/>
  "totalSales": 263<br/>
 },<br/>
 ...<br/>
]<br/>
     }`


