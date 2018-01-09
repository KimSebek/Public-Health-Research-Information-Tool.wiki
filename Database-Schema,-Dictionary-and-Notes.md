## # **Database Notes**

The database is designed to capture, in a standardized way, select fields from Pubmed and other NCBI abstracts that would be most useful in "mining" research abstract text and observing trends in the literature.  This database was mostly designed with public health, policy, and social scientists in mind, to aide these types of professionals in conducting literature reviews, meta-analysis and other trend analysis and monitoring of published literature.  The metadata from a published abstract that is "most useful" is subjective.  However, we have selected fields that in our experience, strike the right balance between being useful or potentially useful in such analysis, and can also permit the database to remain as compact as possible.  We have also tried to name fields for maximum flexibility. Below are brief descriptions of each table, followed by brief descriptions of each field within that table:

**DataPull_ID Table**<br>
When you submit a query to pubmed, it will assign an ID to your query, stored in this table, along with a brief description of the pull (which you define within the Jupyter notebook).  This ID is important for filtering the rest of the contents of your database to the query in question.

**DataPull_Detail Table**<br>
Stores one row per Pubmed ID returned from your query.  If the abstract is already stored in your database at the time of the pull, the ValueStore field in this table will be "duplicate", but the pubmed ID will still be associated with this query so you can always retrieve all the associated information (title, author, abstract text, etc.) with that publication.  The title, author, abstract text, etc. will not store twice.  If the abstract is not already stored in your database at the time of submitting your query, all of the information (title, author, abstract text) will be pulled into respective tables below, and the ValueStore will be "store". 

**DataPull_Author Table**<br>
Stores authors with associated article. <br> <br>

**DataPull_Keyword**<br>
Stores the MeSH terms from the associated article. Note: there are five generic category fields.  If the MeSH term is coded with a category (this is rarely the case), this data will autostore in category fields. Extra category fields were created primarily for the purpose of enabling user defined roll-up categories. <br> <br>

**DataPull_Title**<br>
Stores the title and journal information with the associated article. <br> <br> 

**DataPull_Text**<br>
Stores the abstract text.  In cases where abstracts are structured (e.g., they have a "Background", "Methods", "Results" section, etc.) each section of the abstract of the associated article will store on a separate row.  We designed the database this way because, when available, the structured sections of an abstract greatly facilitate wayfinding through the text (e.g., it is far easier to find details pertaining to study design or study population by mapping to the Methods section, in cases where the article has one defined).  Many abstracts are not sectioned in a structured way.  In these cases, the full text of the given associated article stores on one row. <br> <br>

**Data Dictionary**<br>
(Refer to data tables in SQL for additional information on variable types, etc. Below is a plain language explanation of each field in the database.) <br> <br>

**DataPull_ID Table**<br>
[PullID] - ID of the datapull.  Must refer to this id to filter out the results from other database tables. <br>
[PullDate] - Data of the datapull. <br>
[PullName] - User defined pull name. <br>
[PullQuery] - User defined query (i.e., what term / name was submitted to the API). <br>
[PullType] - Pull type (keyword or author search). <br>
[PullSource] - Source pulled from (usually this will be Pubmed, however, we are developing code to query other databases). <br>
[PullBy] - User defined person querying the data. <br>

**DataPull_Detail Table**<br>
[PullID] - ID of the datapull. <br>
[AssociatedID] - Usually, the PMID.  This is the ID associated with the article.  We tried to make this ID flexible to accommodate values that might come from other database and sources. <br>
[ValueStore] - Will be stored as "store" if the query has picked up a new publication not yet appearing in the database (matching on associated ID).  Will store as "duplicate" if the query has picked up a publication already stored. Note, in this case, the AssociatedID will store in this table, but publication text, author, title will not duplicate store in respective tables. <br>
[Note] - can be manually entered as needed by the user. <br>
[PubType] - can be manually entered as needed by the user. (Suggested use: group a set of abstracts by a type of publication.)<br>
[ProjectID] - can be manually entered as needed by the user.  (Suggested use: group a set of abstracts by a project.)<br>

**DataPull_Author Table** <br>
[AssociatedID] - ID of the document. <br>
[ForeName] - Author first name. <br>
[LastName] - Author last name. <br>
[ContributorType] - can be manually populated by user (ex: corresponding author). <br>
[ContributorContact] - contact information for author (often not populated; may be an email). <br>
[Affiliation] - Author's affiliation at the time of publication. <br>

**DataPull_Keyword** <br>
[AssociatedID] - ID of the document. <br>
[KeywordValue] - for Pubmed articles, this field only stores MeSH terms the article was tagged with (one row per term of the article). User can add tagging using this table in two ways: 1. use generic category fields to "roll up" keywords to meaningful user-defined categories; or, 2. add rows with additional keywords and use category fields to further roll up to categories. <br>
[Category1] - Rarely populated. If MeSH term in Pubmed has a category, it will store here. These fields were mostly created to enable user defined roll-ups. <br>
[Category2]- Rarely populated. If MeSH term in Pubmed has a category, it will store here. These fields were mostly created to enable user defined roll-ups. <br>
[Category3]- Rarely populated. If MeSH term in Pubmed has a category, it will store here. These fields were mostly created to enable user defined roll-ups. <br>
[Category4]- Rarely populated. If MeSH term in Pubmed has a category, it will store here. These fields were mostly created to enable user defined roll-ups. <br>
[Category5]- Rarely populated. If MeSH term in Pubmed has a category, it will store here. These fields were mostly created to enable user defined roll-ups. <br>

**DataPull_Title** <br>
[AssociatedID] - ID of the document. <br>
[Title]- Title of the document. <br>
[Journal] - Journal where the document was published. <br>
[PublicationDate] - Date of publication. Note: there are many date fields within pubmed, not all populated. We look across a few fields to determine this field.  Please consult the code to understand the logic. This date may be an approximation of the publication date. In some cases, this date may occur in the future. It should be interpreted with caution. It is a date associated with the article, but will not always be the actual publication date. <br>
[OptionalID01] - Will store the DOI when available. Can also be used to store user defined ids. <br>
[OptionalID02] - Can be manually populated with user ids as needed. <br>

**DataPull_Text** <br>
[AssociatedID] - ID of the document. <br>
[NLMCategory] - If the abstract is structured into sections, this will be populated with the article section. If the article is unstructured, this will be null. <br>
[Label] - This captures an additional optional label field that Pubmed uses to further define article sections. Ex: an NLM Category field = "Methods" might have an additional label of "Main outcome measures". The label can also be redundant to the NLM Category. <br>
[AbstractText] - Text of the article's abstract or abstract section. <br>


## Here is a diagram of the schema: <br>

![](https://github.com/KimSebek/Public-Health-Research-Information-Tool/blob/master/datapull_schema.JPG)

