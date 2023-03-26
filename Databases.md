# Choose database type
Following questions can help to determine what to choose:
- How often will the data be retrieved?
- How fast should it be accessed?
- Will the data be updated often, or will it be mostly new data?
- How often will the data be ingested?
- How fast does ingestion need to be?
- Will the ingested data be sent in batches or in real time?
- How many users will be consuming the data?
- How many simultaneous processes will there be for ingestion?
- Do we need transactions support?

Following questins are good when doing deeper research:
- How many users are expected?
- How many transactions per day will occur?
- How many records need to be stored?
- Will there be more writes or reads?
- How will the data need to be accessed (only by primary key, or by filtering, or some other way)?