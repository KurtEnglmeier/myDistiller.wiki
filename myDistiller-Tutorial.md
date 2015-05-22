myDistiller helps you to extract the information you need from text or any other source of unstructured data. Information usually follows a particular pattern, its meaning emerges from unique patterns depicted by data. myDistiller helps you to describe these patterns. 
However, myDistiller does not stop here. Usually you don’t look just for a particular thing. Instead you need a bundle of data that underpins the broad scope of the information you require. 
For instance, if you are looking for a new phone you have a couple of qualities in mind the phone should have, such as the resolution of the camera (in megapixels), the resolution of the screen, the operating system it is equipped with, and the size of the internal storage. 
If you have to do that search only once, you probably don’t see any benefit if some system does it for you automatically. However, things look different if you have to do such a search on regular basis or if you have to check numerous documents containing this information.

myDistiller helps you to organize the automatic extraction of data relevant for your individual search. If you follow this tutorial you get a first impression of myDistiller. Furthermore you get a feeling about the potential of myDistiller’s pattern description language. 

We composed a couple of text snippets from different contextual background, namely a report, product descriptions, and a biography. You find the example texts in the file <code>“tutorial test text.txt”</code> under the download section (or at the end of this page). 
Let us prepare the automatic extraction step by step. 

Step 1: Check your connector.patterns
===
These patterns are your most basic stock of patterns. They refer to numeric items, decimals, words (upper/mixed/lower caps), and phrases. If you are not familiar with Regular Expressions leave them as they are. Please remember, all other patterns just use these patterns. They are never shown explictly as annotated data or are shown in the XML file!
    
`numeric,numerics=\d+(&#91;\-\.,&#93;\d+)&#42;`   
`decimal,decimals=(\d{1,3}&#91;.,&#93;?)+\-?;;\d+&#91;,.&#93;\d+`   
`WORD,WORDS=\b\p{Lu}+(&#91;\-\p{Lu}'&#93;+)?\b`   
`Word,Words="?\p{Lu}&#91;\p{L}'&#93;&#42;(\-?\p{Lu}&#91;\p{L}'&#93;&#42;)?"?`   
`word,words=\b&#91;\p{L}\p{N}&#93;&#91;\p{L}\p{N}'&#93;&#42;(\-&#91;\p{L}\p{N}&#93;&#91;\p{L}\p{N}'\-&#93;&#42;)?\b`   
`phrase,phrases=\b&#91;"'\p{L}\p{N}&#93;&#42;(&#91;, /\-"'\p{L}\p{N}&#93;&#42;)?\b`   

Step 2: Check your basic named entities
===
<code>date,dates=(\d{4}|\d{2})&#91;.\-/&#93;\d{1,2}&#91;.\-/&#93;\d{1,2};;\d{1,2}&#91;.\-/&#93;\d{1,2}&#91;&#93;.\-/&#93;(\d{4}|\d{2})
month,months=\d{1,2}\-\d{4};;\d{4}\-\d{1,2}
&#35; Pattern for British zip codes:
zipcode,zipcodes=\b&#91;A-Z&#93;{1,2}&#91;0-9R&#93;&#91;0-9A-Z&#93;? &#91;0-9&#93;&#91;ABD-HJLNP-UW-Z&#93;{2}\b</code>

*Please remember that all expressions representing numbers such as “five”, “four point six” or “July” are converted into their corresponding number representations: “5”, “4.6”, “7”. Dates are formatted into Day-Month-Year (dd-MM-yyyy).*

You may ask yourself: again Regular Expressions? What is the difference between “basic named entities” and “connector patterns”? myDistiller explicitly tags items that correspond to basic named entities. Connector patterns are not tagged, but you can work with them in the subsequent patterns. Again, if you are not in the mood to handle Regular Expressions just skip this step.

Step 3: Define your named entities
===
**Now it’s your turn!** Have a look on the following patterns:
<code>lifetime=date:birthday.date:death day
person,persons=Words:name."(".Words:nickname.")".lifetime
person,persons=Words:name.lifetime
os=”operating system”;”betriebssystem”.Words.decimal
work,works=Words:german."(".Words:english.")"</code>

If you apply them to the test text you see that they work fine for the final section, the biography section:
&lt;person&gt;&lt;name&gt;Franz Kafka&lt;/name&gt; (&lt;lifetime&gt;&lt;birthday&gt;&lt;date&gt;3-7-1883&lt;/date&gt;&lt;/birthday&gt; – &lt;death day&gt;&lt;date&gt;3-6-1924&lt;/date&gt;&lt;/death day&gt;&lt;/lifetime&gt;&lt;/person&gt;) was a German-language writer of novels and short stories, regarded by critics as one of the most influential authors of the 20th century. Kafka strongly influenced genres such as existentialism. Most of his works, such as &lt;work&gt;&lt;german&gt;"Die Verwandlung"&lt;/german&gt; (&lt;english&gt;"The Metamorphosis"&lt;/english&gt;)&lt;/work&gt;, ...

However, you can also see that in the German section of the smartphone descriptions you find also an item that matches your pattern for work. Quite likely, this is not what you expected. Therefore, **we recommend to split texts** if the meaning of their patterns differ.
We generate three text files:
- <code>economy.txt</code> where we put the economic report
- <code>smartphones.txt</code> gets the phone descriptions, and
- <code>authors.txt</code> will host the biography.
You can better concentrate on the specifics of each data set! 

We have three text files now. Start organizing your automatic extraction by thinking about significant titles. In the example, we can consider **“Biography”**, **“descriptions”**, and **“report”** as significant titles. You can also take “smartphone descriptions” if you like. 
Take the file <code>“identifiers.config”</code>. Here we say that we have three different types of documents identified by their significant headers that appear somewhere at the beginning of the texts.
We call the first document type **“authors”** and assign the significant title **“bio”** (or “biography”).

When completed the content of the text file <code>“identifiers.config”</code> looks like this:
- <code>authors=bio</code>
- <code>economy=report</code>
- <code>smartphones=descriptions</code>
Everything right of the equal sign is treated as Regular Expression. Just in case you need some more sophisticated identifiers.

Please return to your named entities now and add the following line before the first pattern:
<code>&gt;&gt;&gt;authors</code>

If you run myDistiller again you see that Kafka’s biography is correctly tagged whereas the other texts remain untouched.
However, if you move the “work”-pattern above the “&gt;&gt;&gt;authors”-line the “work”-tag reappears in smartphones.txt. How that? myDistiller treats all patterns above the first section specific header (the line with the leading “&gt;&gt;&gt;”) as generic patterns, i.e. as patterns that are applicable to all texts irrespectively of their title, type, etc. Better, we move the “work”-pattern back to the “authors” section.

Now we dedicate to the smartphone descriptions. There are some generic elements like dimension, data transfer speed, etc. However, each one has also its variants.
If we want to mark the dimensions indicated the descriptions we should use the following two instructions:

<code>&gt;&gt;&gt;smartphones
dimension,dimensions=decimal.?word."x".decimal.?word."x".decimal.?word
dimension,dimensions=decimal."by";"x".decimal</code>

With these patterns we correctly identify all variants of dimension, like: <code>&lt;dimension&gt;136,6 x 70,6 x 8,6 mm&lt;/dimension&gt;</code>
We put the two patterns below the heading “>>>smartphones” because we don’t want to apply them to the other documents.

If you have a closer look on the two definitions you recognize that the second one would also identify dimensions that match the first pattern! This would leave items unidentified that match the longer pattern. to avoid that we put the longer pattern before the shorter one. Whenever an item is identified its inner elements can no longer be matched by subsequent patterns!

We (or our colleagues from IT) defined decimals as figures where the combination of decimal point and further figures may occur many times. This means 136,6 is a decimal much like 4.2.2, a pattern used in version numbers.
With this in mind we can locate all versions mentioned in the description with a simple pattern:
<code>version,versions="version";"v".decimal:version number</code>

Step 4: Define your named entities
===
The paragraph from the economic article contains some patterns typical for this class of articles. They talk about decrease or increase or durations of economic phenomenons. These patterns mostly contain key expressions with numbers, like “shrank by 30%”. 
We first locate all instances of numbers representing percentages. We achieve this by a simple pattern: <code>percent=numeric."%";"percent"</code>
Next we define patterns for the phenomenon “decrease” which consists of the respective key words and the sub-pattern “percent” we defined before.
Now we can associate these number-related patterns with key expressions to further specify economic phenomena. For instance, we qualify recent development in unemployment. We define the corresponding pattern in the <code>word.pattern</code> file: <code>unemployment="unemployment".decrease;no change</code>

Step 5: Define your word patterns
===
Word patterns are only a bit different from named entities.They are a bit more “tolerant” concerning the whitespace between elements. They treat everything as whitespace that appears between elements. They consider an item as instance of a pattern even if its constituting elements appear on the extremes of a text. 
For our economic text we defined a couple of patterns:

<code>&gt;&gt;&gt;economy
duration,durations=numeric."years"
percent=numeric."%";"percent"
decrease,decreases="shrink","decrease","decreased","shrank".?words.percent
no change="remains";"remained".?words.percent,wort</code>

With these instructions myDistiller produces the following annotation file (we just show a snippet of it):
<code> ... e&lt;conomic situ&gt;ation in Greece is devastating; GDP &lt;decrease&gt;shrank by almost &lt;percent&gt;30 percent&lt;/percent&gt;&lt;/decrease&gt; in the past &lt;duration&gt;6 years&lt;/duration&gt;, the &lt;unemployment&gt;unemployment rate &lt;no change&gt;remains above &lt;percent&gt;25%&lt;/percent&gt;&lt;/no change&gt;&lt;/unemployment&gt;; and youth unemployment can be called only dramatic.
However, &lt;duration&gt;6 years&lt;/duration&gt; of recession have made clear that enforcing ... </code>
The patterns mark durations and all instances of raising or falling phenomena or when they stay on the same level. If we want to link these changes with phenomenons we define a word pattern that may take the form <code>unemployment="unemployment".decrease;no change</code>
Then we get the following XML file:
![economyxml](https://cloud.githubusercontent.com/assets/12561070/7776545/61846f40-00c4-11e5-843a-0682de13e753.jpg)


Something for data sensitives: handling whitespace
===
The patterns we are interested in represent chunks of significant data with “whitespace” in between. If we talk about words and phrases, “whitespace” between words can be blanks, tabs, commas, or the (usually) invisible symbol for “new line” or “carriage return”. This “something-in-between” may range from a single symbol to a (theoretically) unlimited sequence of characters. 

Concerning named entities, the rationale is that only a couple of insignificant symbols appears between the building blocks of the corresponding patterns. If a named entity consists of a key expression and a basic pattern we assume that we have only a couple of insignificant characters between the two parts, for instance, up to four blanks, tabs, and the “new line”-sign. By default, myDistiller considers space, tabs, new line, carriage return, and form feed as “whitespace character”. This is mostly reasonable if we consider the space between elements of the same type. These elements we usually express in plural. 

Consider the line “Franz Kafka (3 July 1883 – 3 June 1924)”. The space between the words representing the name is just blanks. So if we define <code>name=Words</code> myDistiller locates “Franz Kafka”. 

*Things may be different if we approach the dates indicating Kafka’s lifetime.* There are dashes and parentheses. One may say, these characters are also whitespace. Between elements of the same type, the so-called plurals, these characters are quite rare. However, between elements of different types it’s quite common to see more instances of whitespace. In our example, we treat parentheses as whitespace. In fact, myDistiller treats anything between elements as whitespace! This means it applies the Regular Expression (“.”) as long as it doesn’t encounter the next element. 

Using these defaults for white space between elements of different types and elements in plural, i.e. elements of the same type, myDistiller correctly identifies Kafka’s lifetime by the instruction <code>lifetime=.date:birthday.date:death day</code>. 
We get the following annotation: <code>Franz Kafka (&lt;lifetime&gt;&lt;birthday&gt;&lt;date&gt;3-7-1883&lt;/date&gt;&lt;/birthday&gt; – &lt;death day&gt;&lt;date&gt;3-6-1924&lt;/date&gt;&lt;/death day&gt;&lt;/lifetime&gt;) </code>
If we want to include now Kafka’s name, we expand our instruction to: <code>person,persons=Words:name.lifetime</code>
Note that we use <code>:name</code> to mark the Words as names. This instruction results in <code>&lt;&gt;person&gt;&lt;name&gt;Biography  Franz Kafka&lt;/name&gt; (&lt;lifetime&gt;&lt;birthday&gt;&lt;date&gt;3-7-1883&lt;/date&gt;&lt;/birthday&gt; – &lt;death day&gt;&lt;date&gt;3-6-1924&lt;/date&gt;&lt;/death day&gt;&lt;/lifetime&gt;&lt;/person&gt;).</code> Ooops, here we got a bit too much! This happens because the default whitespace between the element “Word” includes the new line character that is located between “Biography” and “Franz”. In many cases, like in forms, the new line character separates elements of different types from each other. Thus, we cannot treat “new line” as whitespace. 

We need to instruct myDistiller to apply a **different set of characters for whitespace**. This can be achieved in two steps:
In myDistiller’s configuration file <code>Distiller4.config</code> we define a our whitespace by adding the following line: 
<code>LIMITnoNL=&91; \t\f,–&93;</code>. 
Yes, the right hand side is Regular Expression. It includes space, tab, form feed, dash, and even comma. The name starts and has to start with the word “LIMIT”, the rest is optional and it’s up to you what name you chose. Our whitespace is called “noNL”, for “without new line”. 
In the file containing your named entities you add the line <code>limit-plurals=noNL</code>. You can do this above any section heading (indicated by “>>>”). Then your whitespace policy is applied to all named entities. If you put it into the “author” section then the application of this policy is restricted just to this section:
<code>&gt;&gt;&gt;authors
limit-plurals=noNL
lifetime=.date:birthday.date:death day
person,persons=Words:name.lifetime</code>

You can even put the whitespace definition just before the “person” instruction. Then your policy is valid from here on. 
You may ask now, “Is there a way back to the default whitespace?” Yes, there is! It requires to additional lines in the configuration file, we strongly recommend:
<code>LIMITdefault-whitespace-plurals=\s</code>

With these two instructions you can set your whitespace policy back to default by a further instruction, after the “person” pattern, for instance:

<code>&gt;&gt;&gt;authors
lifetime=.date:birthday.date:death day
limit-plurals=noNL
person,persons=Words:name.lifetime
limit-plurals=default-whitespace-plurals</code>

If you think your whitespace policies should be valid in general, for all your patterns, then add the following lines in the configuration file:
<code>LIMITdefault-space-plurals=\s</code>
myDistillers takes the policy marked by “LIMITdefault-space-plurals” as default whitespace policy for all data sets.

In particular, when you start with myDistiller we recommend that you set your default whitespace policies in both cases to space, tab, new line, carriage return, form feed. You may use the Regex “\s” or the more explicit (and equivalent) definition “&91; \t\n\r\f&93”;.
The latter enables you a more flexible handling of “new line”.

myDistiller advanced
===
With a little bit of training and experimenting you’re going to find ways to write **descriptive patterns that handle even the most intricate data**. *Addresses* are prominent representatives of such data. In the “Smartphones” example we have a couple of them. 
You immediately recognize that you cannot define a pattern like <code>street=Words.numeric</code>. It returns “Xample Company 16” as street and similar rubbish. 
**A good starting point is always patterns that contain keywords**. Fortunately, you will always find some helpful keywords. Streets have those keywords. There is always “street”, “St.”, “Ave.” around or something similar. With the pattern <code>street,streets=numeric.Word."Street"</code> myDistiller correctly detects “16 Xample Street”. Don’t forget to put “Street” in quotes. Otherwise myDistiller thinks you want to apply a Regex! 
Of course, you can use Regular Expressions even though it’s beyond the idea of myDistiller. If you cannot refrain from doing so, please keep in mind that myDistiller treats dot, comma, question mark, etc. as part of its syntax. Check again myDistiller’s syntax to avoid any irritating results.
myDistiller’s matching algorithm is *case-insensitive*! If you have “street” in your pattern it matches “street” and “Street” alike.

Variables like “Words” are *flexible and very powerful*, but they have also a *drawback*. They consume up all items that follow their patterns. However, they stop at keywords and data that are already annotated. To prevent flexible patterns to consume too much apply best them in a surrounding with many data already annotated or combine them with keywords.
We put the British zip code, for example, into the “Basic Named Entities”. It is quite unique and you can count on, that it doesn’t confuse with data that represent anything different from British zip codes. These patterns are applied before any Named Entities or Word Patterns. Slightly less unique are US zip codes and things look completely different concerning German zip codes.
Much like streets, company names mostly have unique keywords, too. We use these keywords again as anchors. With company names, streets, and zip codes correctly located we can be more “generous” when addressing city names that obviously do not have any unique keywords in most cases. The US city, for instance, we locate as a combination of words with zip codes followed by further words standing for the country.
Finally we identify data that represent company addresses with the most flexible pattern myDistiller supports: <code>company,companies=name,street,suite,city</code>
![namedentities](https://cloud.githubusercontent.com/assets/12561070/7776591/92f82684-00c4-11e5-9555-bf952bd4bc4a.jpg)

