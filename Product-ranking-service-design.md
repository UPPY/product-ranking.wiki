=== Functional Requirement

API to return the top K best selling products by category in a given time range (start time and end time). The end time is optional and if not specified is the current timestamp

=== Assumptions

1. The hourly feed is available at a given dropbox location and the generation of that sales feed is beyond the scope of this design. It is assumed that the ((*sales feed is raw and does not include any summarisation/aggregation*)) before the feed is generated.
  The assumed schema for sales feed is :-`Product Id, category id, Transaction time stamp, price, name, city, state, country, payment mode`
2. The start time and end time need to have precision of hour. i.e start/time time can be 03-08-2021T14:00:00TZ and if it has minutes/seconds, will be rounded off to nearest hour.
3. The maximum period for which the information can be queried is 1 year (The non functional requirements for the API can be met for the range of an year and anything beyond that can be report generation)

=== Capacity estimation and calculations

Number of products 100 Million
Number of categories 1000
Total sales = 1Billion per month ~ 1.4 million transactions per hour.
Assuming the sales feed content to have the schema defined above, the size of each record will be ~ 256 bytes.
The total size of the file is 256 * 1.4 * 10^6 ~ 340 MB

=== High level design

(1) The goal is now to derive the top ranked products by category using ((*map reduce*)).
(2) The sales feed file needs to be pulled in to a distributed file system like Hadoop and Map reduce jobs can summarise the feed to generate the count of number of sales per product.
(3) The generated summary can be pushed to a distributed messaging Queue like Kafka, where multiple consumer groups can perform different kind of activities on the result.
(4) One of the consumer groups can build a distributed cache using Redis or Memcache that will be leveraged by the API
(5) The top selling products API can be hosted as a Microservice in any managed Kubernetes instance like Openshift, Azure/AWS Kubernetes engine or cloud foundry etc. This allows us to auto scale the number of service instances (pods) as per load characteristics.
(6) The API reads content from Redis cache. The cache is organised as key value with the category being the key and sorted set of product by count as value. The API performs a constant time lookup of the items

The below is the data flow diagram that outlines the various components and their interactions.

![](https://lucid.app/lucidchart/74022f61-9f19-4c73-b85e-e8f47935166c/view?page=0_0#)
=== Low level design

Design for the map reduce component

Design for the top selling products API

((*Rest API endpoint*))
((*URL*)) :- `/v1/category/{categoryId}/products?limit={k}`

k is the number of products requested, Optional and defaults to 20

((*HTTP Method*)) :- GET

((*HTTP Headers*)) :- Authorisation : `Bearer token or Api key` and Content-Type : `application/json`

((*Sample response*)) :- 

{ "page" : 1,
"pageSize" : 20,
"totalCount": 1068,
"items": [
{
"productId": "XXXXX",
"name": "test prod1",
"totalSales": 297
},
{
"productId": "YYYYY",
"name": "test prod2",
"totalSales": 263
},
...]
}


