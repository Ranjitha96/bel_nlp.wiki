1. Web scrap articles from a columnist/editorial from news paper sources
2. Monitor a directory for documents and when new doc is copied , feed to model automatically and summarize the doc.
3. Create a data pipeline for feeding into the summarize model created.

Measure/validate the performance of the model.

Document Author finding
1. Train the model with labelled data using articles from various authors.
2. Predict the author when a new document arrives in the pipeline.
3. Mark documents which appear with an particular author label, but with a markedly different writing style from previously trained data. Additionally find out if this is due to difference in topic about which the document is about. ie. trained data is on various styles of painting (art), but the new article is on union budget(macro economics).

Explore the possibility of using Mlib library of apache spark for scaling the concept.

https://people.csail.mit.edu/lavanya/keywordfinder


