---
tags:
  - Data-Engineering-Design-Patterns
---
---
# Book Layout
Common Data Engineering Patterns

##### [[Chapter 1 - Introducing Data Engineering Design Patterns]], "Common Data Engineering Patterns"
---

##### [[Chapter 2 - Data Ingestion Design Patterns]], "Data Ingestion Patterns"
---
Bringing data to your system will always be the first technical step in your architecture. After all, it guarantees that you have data to work on!
##### Chapter 3, “Error Management Design Patterns”
---
Errors, just like data, are an intrinsic part of data engineering. Errors may result from coding mistakes but may also come directly from data providers, who might not respect their initial engagements, for example, by sharing a dataset without required fields defined.
##### Chapter 4, “Idempotency Design Patterns”
---
A natural consequence of errors is retries that are either automatic or manual. In case of an automatic retry, part or all of your data pipeline will rerun and probably try to rewrite already saved records. If you trigger a pipeline manually, you start a backfill that will execute one or more past pipelines. Thanks to idempotency, the multiple runs will generate unique outputs.
##### Chapter 5, “Data Value Design Patterns”
---
Once you’re able to deal with errors and retries, you can take care of the data and generate meaningful datasets for your business users. To do so, you may need to summarize the dataset or combine it with other data sources. All of this creates extra value that is important for your end users.
##### Chapter 6, “Data Flow Design Patterns”
---
After providing a direct value to your consumers by exposing an enriched dataset, you can move to the next step and include the dataset generation as part of a data flow. The data flow defines how the pipeline that generates data value interacts with other data components in your organization.
##### Chapter 7, “Data Security Design Patterns”, “Data Security Design Patterns”
---
After the first six chapters, you should know how to bring the data to your system and how to enhance it to meet your business needs. However, you must also ensure that the dataset is securely stored and that it meets data privacy
requirements.
##### Chapter 8, “Data Storage Design Patterns”
---
Security is crucial, but leveraging data storage techniques to reduce the latency of processing the data is also important. That’s why in this chapter you’ll see how to leverage your data storage to improve the user experience.
##### Chapter 9, “Data Quality Design Patterns”
---
The bad news is that even though you have implemented all the previous chapters, your data may still be irrelevant to your consumers if you don’t get rid of data quality issues, or worse, if you’re not even aware of them.
##### Chapter 10, “Data Observability Design Patterns”
---
This is the next to last step in your journey, where you’ll define various monitoring metrics that will be important to the data you work on. Alongside the data quality design patterns, the data observability design patterns help make your data trustworthy by alerting you whenever something bad is happening or is about to happen.

##### Chapter 11, “Streaming Data Design Patterns”
---
This final chapter discusses a few data engineering patterns that will be useful for your streaming pipelines. You will see here how to leverage continuously flowing data to build valuable data products