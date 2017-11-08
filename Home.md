# DataOps+ Reading List / Resources of Interest

* [General](#general)
  * [Big Data Resources](#big-data-resources)
  * [Data Engineering General](#data-engineering-general)
  * [Article defining Data Scientists, Data Engineers, & Software Engineers](http://101.datascience.community/2016/11/28/data-scientists-data-engineers-software-engineers-the-difference-according-to-linkedin/)
  * [Tech Blogs of Interest](#tech-blogs-of-interest)
* [Professional Development](#professional-development)
  * [Data & Ethics](#data--ethics)
  * [General Coding Advice](#general-coding-advice)
  * [Online Courses](#online-courses)
* [Technologies](#technologies)
  * [AWS Generally](#aws-generally)
    * Include Cloudwatch
  * [AWS Development Tools](#aws-development-tools)
  * [Data-forward API Design](#data-forward-api-design)
  * [Data Modeling](#data-modeling)
  * [ETL (Extract Transform Load)](#etl)
  * [Kafka](#kafka)
  * [Kinesis](#kinesis)
  * [Scala & Java](#scala--java)
  * [Spark](#spark)

## General

### Data Engineering General

- [Why you shouldn't build your own pipeline (good requirements list ; tries at end to sell a product)](https://blog.stitchdata.com/why-you-shouldnt-build-your-own-data-pipeline-16c767fd8f46)
- [The data engineering ecosystem in 2017](https://blog.insightdatascience.com/the-data-engineering-ecosystem-in-2017-2c2a3429350e)
- [Data Engineering Ecosystem Overview, from Insight](https://github.com/InsightDataScience/data-engineering-ecosystem/wiki/de-ecosystem)

### Big Data Resources

- [Big Data: Principles and best practices of scalable realtime data systems / Marz (recommended with caveats by Michael at DPLA](https://searchworks.stanford.edu/view/11393419)
- [Big Data / Marz - same book, their website, has a few free chapters](https://www.manning.com/books/big-data)

### Tech Blogs of Interest

- [Airbnb](https://medium.com/airbnb-engineering)
- [Confluent](http://www.confluent.io/blog/)
- [Facebook](https://code.facebook.com/backend/)
- [Google](https://cloud.google.com/blog/big-data/)
- [Insight](https://blog.insightdatascience.com/)
- [Spotify](https://labs.spotify.com/)
- [Stitch Fix](http://multithreaded.stitchfix.com/)
- [Twitter](https://blog.twitter.com/2015/hadoop-filesystem-at-twitter)
- [Yelp](https://engineeringblog.yelp.com/)

## Professional Development

### Online Courses

- [Data Algorithms Coursera List](https://www.coursera.org/specializations/data-structures-algorithms)
- [Algorithms Course List from Stanford](https://www.coursera.org/specializations/algorithms)

### General Coding Advice

- [Clean Code Principles](https://blog.goyello.com/2013/01/21/top-9-principles-clean-code/)
- [Good Post on Coding Approaches (OO vs Functional)](http://cs.lmu.edu/~ray/notes/paradigms/)

### Data & Ethics

- [How we became machine readable](https://vimeo.com/233011125)

## Technologies

### AWS (Generally)

- [AWS Gateway](http://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)
- [Installing the cloud watch agent](http://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/QuickStartEC2Instance.html)
- [Searching Logs gathered by AWS](http://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/MonitoringLogData.html)
- [Custom Metrics of CloudWatch](https://aws.amazon.com/blogs/aws/amazon-cloudwatch-user-defined-metrics/)
- [CloudWatch to ES](http://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_ES_Stream.html)

### AWS Development Tools

- AWS Code Inspection/Test Coverage (not limited to AWS):
  - [Landscape (only for Python)](https://landscape.io/)
  - [CodeClimate](https://codeclimate.com/)
  - [Coveralls.io](https://coveralls.io/)
- AWS Mocking/stubbing tools: 
  - [Local Stack: “A fully functional local AWS cloud stack. Develop and test your cloud apps offline!”](https://github.com/atlassian/localstack). Includes:
  - [boto mock tool](https://github.com/spulec/moto)
  - [DynamoDB testing tool](https://github.com/mhart/dynalite)
  - [Kinesis testing tool](https://github.com/mhart/kinesalite)
- AWS API Interface/UI testing:
  - [Runscope - API Monitoring/Testing](https://www.runscope.com/)
  - [Ghost Inspector - Web interface testing](https://ghostinspector.com/)

### Data-forward API Design

- [OAS: OpenAPI Specification](https://github.com/OAI/OpenAPI-Specification)
- [SWAGGER](https://swagger.io/)
- [YouTube API Design Docs](https://developers.google.com/youtube/v3/docs/)
- [YouTube API Guide](https://developers.google.com/youtube/v3/guides/)
- [Visualizing Software Architecture, goes into API design, dudebro speaker though](https://vimeo.com/167722769)

### Data Modeling

- [Deep dive book going into information systems data modeling](http://infocat.ucpel.tche.br/disc/mc/cmis.pdf)

### ETL

- [Awesome-ETL, curated list of ETL tools](https://github.com/pawl/awesome-etl)
- [Catmandu Related Projects Page](https://github.com/LibreCat/Catmandu/wiki/Related-Projects)
- [Catmandu, Perl modules for library-specific ETL needs](https://github.com/LibreCat/Catmandu/)
- [ATTX Architecture Documentation, Natl University of Finland Project around Data Processing & ETL for RDF](https://attx-project.github.io/ATTX-Architecture-Overview.html)

### Kafka 

- [Kafka vs Kinesis](https://blog.insightdatascience.com/ingestion-comparison-kafka-vs-kinesis-4c7f5193a7cd)
- [Kafka's usage at NYT (blog post by Confluent folks)](https://www.confluent.io/blog/publishing-apache-kafka-new-york-times/)
- [Confluent Platform - leverages + expands Kafka](https://www.confluent.io/)

### Kinesis 

- [Kafka vs Kinesis](https://blog.insightdatascience.com/ingestion-comparison-kafka-vs-kinesis-4c7f5193a7cd)
- [AWS Cloudwatch to Kinesis](http://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Subscriptions.html)
- [Firehose to ES via Kinesis](https://aws.amazon.com/blogs/database/send-apache-web-logs-to-amazon-elasticsearch-service-with-kinesis-firehose/)
- [Blog post showing example of shipping using Kinesis Agent to Kinesis then Cloudwatch](https://aws.amazon.com/blogs/big-data/implement-serverless-log-analytics-using-amazon-kinesis-analytics/)

### Scala & Java

- [Python to Scala](https://wrobstory.gitbooks.io/python-to-scala/)
- [99 Scala Problems](http://aperiodic.net/phil/scala/s-99/)
- [Twitter Scala School](https://twitter.github.io/scala_school/)

### Spark

- [Step by step AWS Spot Instances Spark Spin-up](https://blog.insightdatascience.com/spinning-up-a-spark-cluster-on-spot-instances-step-by-step-e8ed14ebb3b)
- [Spark Introduction / Insight Labs again](https://github.com/InsightDataScience/data-engineering-ecosystem/wiki/spark-intro) 