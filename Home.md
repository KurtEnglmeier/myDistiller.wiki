# Self-Service Information Extraction at Your Fingertips #

Idea
===

In one form or another, information extraction developed by IT professionals have always shaped and dotted the IT landscape. And for as long as anyone can remember, the gap between business needs and IT’s understanding of these needs has been a source of trouble. 
We want to encourage you as information consumer to assume more responsibility in information management. myDistiller supports self-service information discovery and presents the findings in a format the corporate information architecture can easily ingest.
With a little bit of training people can instruct myDistiller to detect certain information in texts - even if distributed over multiple sources - and to compose this information into snippets tailored to individual needs.

Many discovery requests are individual and ad-hoc by nature. Some have even one-time purpose, their findings are disposable artifacts. Adapting data warehouses or information retrieval, mining, or extraction systems to these requests is prohibitively expensive. This means that user needs are relegated to mundane manual work.

Use scenarios
===

There are many examples for these requests that are better and more efficiently handled by self-service discovery:
* Checking call center notes to detect the essentials of a problem with a particular product or service.
* Specification of machines or machine parts in the customer complaints
* Identify actors of a purchase in contracts or their representatives.
* Specific information from product descriptions, like price, package size, weight etc. 
* Text sections addressing particular symptoms from patients’ health reports.
* Certain data like date, number, and total amount from invoices (pdf, doc, or text files).
* Extract and combine essential information from balance sheets and related documents.
* Expressions of certain sentiments for and against products, services, or policies, in email, blogs, etc.

Example
===

myDistiller also discovers information when data are scattered over multiple sources. Thus, it identifies the documents that belong together in order to satisfy a particular request. It could take a nurse 20 minutes to collect the data needed for a treatment assessment. Likewise it may take a secretary half an hour to read contracts and certificates to find the matching documents. In both cases, people have to scan or even page through documents, check them for the data essential for their request at hand. If this task needs to be done repetitively it may cost the person hours of precious time very day.
She or he can write an instruction instead and delegates the job to myDistiller that reliably discovers the requested information.

To illustrate myDistiller’s potential we delegated a request to myDistiller and let it operate on the (English) Wikipedia collection. We wanted to extract birth and death dates of German writers and to list their works with their original title and the corresponding English translation of the title. By checking a sample of Wikipedia pages, we familiarized ourselves with the way how these facts are represented (Figure 1) and defined the corresponding descriptive patterns using myDistiller’s instruction language (Figure 2). Its engine applied our instructions on this collection and returned the extracted information in XML format (Figure 3).
![Original text sections containing the requested information on the authors’ birth and death date and on the titles of their works](https://cloud.githubusercontent.com/assets/12561070/7775594/1f13fb0a-00bd-11e5-9daf-c34b32934a5a.jpg)
**Figure 1**. Original text sections containing the requested information on the authors’ birth and death date and on the titles of their works.

![Instructions to discover information on birth and death dates of (German) writers and the titles of their works (original title and English translation)](https://cloud.githubusercontent.com/assets/12561070/7775707/15720230-00be-11e5-9917-0d7b14288b83.jpg)
**Figure 2**. Instructions to discover information on birth and death dates of (German) writers and the titles of their works (original title and English translation).

The example illustrates also the rationale for data integration and information sharing behind myDistiller that supports the collaborative development of a metadata schema. This schema can constitute the semantic skeleton of an information ecosystem on group or organizational level. In this context, myDistiller supports “active compliance”, that is, the collaborative agreement on a unified overarching metadata schema. This schema reflects organizational reality if its creators are mainly the information consumers, i.e. the domain experts. 
![Results rendered in XML](https://cloud.githubusercontent.com/assets/12561070/7775709/19e0e156-00be-11e5-99a0-0421c110a8ac.jpg)
**Figure 3**. Results rendered in XML.