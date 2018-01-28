# Welcome all!
This is an introductory wiki for any group members interested in learning about coding in TEI, specifically for the purposes of performing social network analyses and related operations with our primary material, Lega meeting minute logs. The components of this tutorial are written specifically for research on this subject. See below for shortcuts to specific portions of the introduction:

[Introduction to XML](#what-is-xml)

[Coding with TEI](#coding-our-lega-minutes-in-tei)

[GitHub](#working-with-github)

[Command line](#on-the-command-line)

If you have any questions, there are great tools available on the site for troubleshooting and discussion, which are discussed in the section on GitHub!

   **Note**: To run the programs we talk about here, you will need to download `<oXygen/>` and Git Bash (the latter is discussed in more length [with the command line](#on-the-command-line)). If you email me personally, I can happily provide you with the free license that you need to complete your installation of the software. 

## What is XML?

To begin, we should talk about the TEI and how it is used for this project to help generate network analysis graphs. But first, we will explain what is being done to these texts, and why. As you know, we are working in the TEI primarily to prepare the text for a network analysis of interactions that take place between members of the Lega and those in the Pittsburgh area. In order to do that, we must first tell the computer (with the help of XML) what exactly we want it to extract from our text. The minutes are full of text that are not directly important to our research, so we need to isolate things that are interesting to us so that the computer can easily find it later. Here, by "isolate," we mean mark-up. We have our first example of mark-up below.

   `<example>I am mark-up.</example>`

   The sentence "I am mark-up" is wrapped by what we call tags. The first one is a start-tag, and the second one is an end-tag. For an element to be well-formed in XML, it has to have both a start tag and an end-tag, which serve to denote the beginning and end of the content of interest, respectively. Notice the format; the two matching tags have the same exact textual content, with just one difference. The end-tag begins with a slash before the content is written; this is the way of telling the computer "the element named 'example' ends here." You can also "nest" elements within each other. That is to say, you can have elements living within elements, which produces a whole network of elements that exist inside and around each other. There is more on the structure of XML code, along with some other important tidbits, just below... 
   

* ### XML is hierarchical.

   This is a foundational and indispensable aspect of the mark-up language we use. Texts can be modeled very cleanly when formally placed in a hierarchy. The hierarchy created by this formal model creates a sort of "tree" out of the text's content, and this tree can easily and quickly be used by the computer for research purposes. An easy way to visualize this formalization of a hierarchy implicitly embedded into a text can be a recipe. Look at the sample code block below and see what we mean:

   ```
   <recipe>
     <ingredients>
       <ingredient>chocolate</ingredient>
       <ingredient>marshmallow</ingredient>
       <ingredient>1 graham cracker, split in half</ingredient>
     <preparation>
       <step>Roast the marshmallow over a fire.</step>
       <step>Place the chocolate on one piece of the graham cracker.</step>
       <step>Place the marshmallow on the chocolate; use the other graham to sandwich ingredients together.</step>
     </preparation>
   </recipe>
   ```

   Notice a few things. First, the hierarchy begins with one single element that contains all others (here, its the `<recipe>` ingredient). This is called the *root element*. In an XML hierarchical tree, it's the very top of the ladder, with absolutely nothing containing it and everything contained by it. Second, the elements are (and must always be) nested within another. That is to say, if you open element X and inside that you open element Y, you must close element Y before you close element X (see footnote at the very bottom of this page for source on this example). In other words, element Y must nest entirely within element X. This is the only way to preserve the document's hierarchical structure. This hierarchy helps us to compartmentalize and organize our texts in a way that makes it much more easy to analyze with a computer than it could be with only our eyeballs. Below we have an sample of what an improperly nested XML hierarchy looks like:

   `I <verb>am<participle>eating</verb></participle> dinner at Stack'd tonight; want to come?`

   Here, we tagged the verb in the sentence, both the finite verb and the participle. Notice that, while `<participle>` begins before `<verb>` closes (because we consider part of the verb phrase), `<participle>` closes after `<verb>`! This disrupts the hierarchical programming of XML and is what we call a well-formedness violation. In order to have a functional XML document, we can never violate this well-formedness principle. A document is well-formed if it contains a root element that holds *all* other elements, and if all the elements are properly nested within each other.

   ### **A note on well-formedness**: When you operate in XML and violate a well-formedness principle (or your document fails validation), the normally green box will turn red instantly, letting you know that your code is broken. It will also give you a red squiggly line in the area where the area occurs along with a generally unhelpful error message. If the little box in the corner is green, we are happy!!!!



* ### XML is descriptive.
   
   As we said earlier, the reason we are using TEI is because it has tools that we can use to describe our text; whether it be structural or content-based. There are other types of mark-up languages that are *presentational* -- that is, they are inserted into the text only for the purpose of rendering it later -- while ours focuses on what the content actually is from a humanist's perspective. In reading the code that we insert into our text, it will tell us something about *our research*, not just what we plan on doing with it later. An example is written in below on the difference between descriptive and presentational mark-up, and you'll be able to see why we prefer the former to the latter:

   `The baseball game was <emph>very</emph> exciting last night!`

   `The baseball game was <i>very</i> exciting last night!`

   Both lines of code will have the same ends (in that both sentences, "very" will be italicized), but they will do so by different means. In the first line of code, the user understands that this specific piece of text is being italicized for the sake of emphasizing or strengthening its meaning (hence the tag name emph). In the second, the user only sees that the text is tagged to be italicized, but that is all the information carried by the tags. Both options perform the same function, but the first one also serves to explain *why* the text is being italicized, something the second tagging convention fails to do. 

### Attributes in XML

   In addition to element names, element *attributes* can also help us to describe our text. Attributes are considered a "key-value pair" because there are always exactly two components to their make-up -- a key and a value. Attributes are attached to elements to further specify or describe a quality that they have. Whereas element names help us to see different moments in a text that are similar, attribute names help us to see how those "similar" elements are unique or distinct in their own way. 

   For example, in our Lega minutes, every single person's name is tagged with the same exact tag-name, `<persName>`, for "person's name." In doing this, we group together any time anyone's name is used, which, as you can imagine, can be very helpful for a number of reasons. But, if everyone's name is contained by the same exact tag, how can we tell if one specific person is mentioned? We do that with the help of attributes. See our example below from the minutes on how attributes look and how we use them to develop our mark-up:

   ```
   <persName ref="#mf">Muzio Frediani</persName>
  
   <persName ref="#ms">Michele Simonetti</persName>
   ```

   Notice that, after the name of the element, `persName`, there is exactly one space character, **then the attribute @ref** (which stands for "reference"), whose value is the initials of the person whose name is contained by the start and end-tag. The attribute *value* (here, the respective initials preceded by a hashtag) **must always be contained by quotation marks**. As was the case with proper nesting, *this is an XML well-formedness principle and **cannot** be ignored*. 

   In XML, one can use as many attributes as he or she would like to supplement the element name with additional information on the element itself, but know that there must always be exactly one space character between the end of one key-value pair (delineated by the second pair of quotation marks) and the beginning of the next one. Here is an example to illustrate what multiple attributes look like when attached to an element:

   `<sentence>Yesterday, I <verb type="active" pers="1">walked</verb> to the park then Jamie and I <verb type="active" pers="2">played</verb> four-square.</sentence> `

   In this sentence, we wrapped all the verbs in a `<verb>` tag, so that we can, in effect, group all the verbs in our text together (imagining that we tagged a whole book, for instance, instead of just one sentence). If we wanted to then only analyze *action* verbs (instead of passive or participle verbs), we could use the attribute @type to locate all of the verbs whose value is equal to "active." In the same way, if we wanted to look at instances of first, second, or third person verbs only, we could use the attribute @pers to identify all the verbs that are written in the perspective we want at the time. 

   In our project, we are using attributes to describe our text in a number of ways that will be instrumental in the performance of our textual analyses; needless to say, placing attributes in the correct place with the correct values is incredibly important for the purpose of this research. Luckily, with the development of a rule-system that will govern our tagging conventions still under development, the computer will be able to tell you of most of the truly important instances in which an attribute is required. More on that [later on](#putting-it-together).

# Coding our Lega minutes in TEI 
### ( [back to the top](#welcome-all) )
### [Tagging with structural elements](#structural-elements)
### [Tagging with content-based elements](#content-based-elements)

   TEI (or the Text Encoding Initiative) is itself an ongoing and open-source digital humanities project, which is employed by Digital Humanists around the globe for performing computational analysis on digital texts. The parameters of the TEI are pretty flexible, and easily customizable, while serving as an established vocabulary of about 570 element names (of which we use less than 25 in total) from which DH researchers can mine specific elements of interest. Instead of us inventing an entirely new tagging system from scratch, we instead rely on the well-developed and extensively thorough TEI network of elements to provide us with elements to use. What exactly are we tagging?

   In our documents, we are formally tagging a number of items, and the structural ones are as follows:
  * Places where [new pages](#new-pages) begin
  * [The end of every single line](#line-breaks) where it appears in the manuscript
  * Strings of text with a [strikethrough](#strikethroughs) 
  * Text written in the [margins](#margins) of the manuscript page
  * Any time that member names appear in a [list or sequence](#lists) (whether they are being noted as absent, put on a committee, recognized as an officer, or announced as an applicant) 
  * The [formulaic ending](#the-end-of-meeting-blurb) to each meeting log
  
   Or [click here](#content-based-elements) to skip to the content-based elements

# Structural Elements
### ( [back to the top](#welcome-all) )
## New pages

   We are identifying new pages of text so that we can hopefully associate the scanned pages with our web-rendered transcriptions later on. As we already decided, new pages are formatted with the number between square brackets at the beginning of the page. In our code, we write in what is called an **empty element** to demarcate that. While most of the elements we use will contain some sort of information, there are two elements in specific that contain none, and this is one of them. In the context of our project, this is what the first type of empty element will look like:

   ```
   <pb n="14"/>
   Text on page 14 begins here.
   ```

   This is a "page beginning", or pb element, that carries a mandatory @n, or number, attribute whose value matches the number of the page we are on. As an element, it strictly serves as a milestone element to let us know when a successive page is beginning and the previous one is ending. For this reason, it is empty. Notice how this element is different than all the other ones we've used in our examples. It's only a single tag, with no matching end-tag. Instead of an end-tag, we put a slash at the end of the tag to let the computer know that it is empty.

## Line breaks

   The only other empty element we will be dealing with in our project is the `<lb/>`, or line break element. This is the element that will be responsible for making sure that the lines end in our digital text in the same place that they do in the original scanned manuscripts. Unfortunately, this is the only way to easily do that, but it makes the text look slightly more jumbled and confusing. If the <lb/> element were the only one present in a block of text, it would look like this:

   ```
   Alle Ore 930 P.M. Il Presidente<lb/>
M. Simonetti dichiara la seduta aperta e dopo Lettura<lb/>
Processo Verbale il Presidente lo messe all’aprovazione<lb/>
all’assemblea e viene aprovato Come e Scritto.<lb/>

   ```

   This line break element can be a little tricky, since much of what we discussed about elements, hierarchies, nesting, etc. does not apply to it for reasons we can discuss in person. An empty element like `<lb/>` can appear literally anywhere in our document, so we can always place it where the line ends in the original manuscript without ever experiencing a well-formedness problem. As long as we do it carefully, we will ultimately be able to accurately render our transcriptions online in the same format as they appear in the original logs. 


## Strikethroughs

   In our transcriptions that appear on the drive, we added a form of rudimentary tagging to the document to make this part of our job easier without needing to back reference the original scans. At any point that there is a word or phrase that is axed with a single strikethrough we wrote it as such:

   Quindi si passò [strike]all[strike] alla lettura ...

   The entire string of text that was stricken out is surrounded by the [strike] strings, and that can be replaced with the TEI compliant elements that serve the same purpose. The TEI rendering of this sample will look like this:

   `Quindi si passò <del rend="strike">all</del> alla lettura ...`

   Here, we use the `<del>` element, which stands for "deletion" and a @rend attribute that stands for rendering. You can probably guess what the attribute value means. The sum of these three components result in a descriptive element that tells us exactly what was "deleted" from the text and how we know that. This is a quintessential example of descriptive mark-up. These moments are easy to find once they are imported into XML from Google Drive by virtue of the formatting we already performed on them.

## Margins

   Another great example of truly descriptive mark-up is the tagging we do to identify writing that is written in on a margin of the line, away from the rest of the text. Similar to the strikethrough, we are surrounding any text that appears in a margin as the following:

   [marg]Incasso[marg] Tasso Mortuaria $8.00

   We will render it in our code like this:

   `<add place="margin">Incasso</add> Tasso Mortuaria $8.00`

   As was the case with `<del>`, this element very effectively describes to the computer that the original writing had *added* supplemental text in the *margin* of the original page, and we will do something interesting to it later. 

## Lists

   There are specific moments in which the element `<list>` in particular can be kind of confusing, so let's start with something that will help conceptualize some of the convolution attached to it.

   If we had written a grocery list according to which items appear in specific parts of a grocery store to shop more efficiently, we would have a list that could look like the following:

  1. Dairy
    * Milk
    * Cheese
    * Yogurt
  2. Frozen foods
    * Ice cream
    * DiGiorno pizza
    * Frozen vegetables
  3. Drinks
    * Gatorade
    * Seven-up
   
   In this model, not only do we have one list with all our groceries on it, we actually have nested lists as well, each smaller one technically contained by an "item" in the large list. Our first list only has three items -- dairy, frozen foods, and drinks, but each of those contains its own list of items specific to that section. The Lega minutes are formatted like this sometimes, with members clumped together on a subcommittee or curatori who share a job title. There are two examples of lists we will see in our file below, the first is a straightforward list of two applicants to the Lega, and the second is a list of absentees, some of whom are grouped together according to officer title. In TEI, we will wrap every list in its entirety with a `<list>` element, and each individual entry will get its own `<item>` element. When lists begin to nest, they will be treated as their own lists who add up to a single entry in the larger list. Look at the examples below.

`<list type="applicants"><item><persName ref="#rm">Romeo <surname>Maffei</surname><persName></item> e <item><persName
ref="#vd">Vergilio<lb/> <surname>Danesi</surname></item></persName></list>`

```
<list type="absent">
   <item><roleName type="officer">a Curatori</roleName>
     <list>
       <item><persName ref="#silvionec">Carlo <surname>Silvione</surname></persName></item><lb/>
       <item><persName ref="#bertonie">Eugenio <surname>Bertoni</surname></persName></item>
       <item><persName ref="#marsilia">Abramo <surname>Marsili</surname></persName></item>
     </list>
   </item>
</list>
```

   **Note**: In addition to wrapping every person's name (and their title, whether it be fratello, presidente, etc.) in a `<persName>` element, we are also wrapping every last name in a `<surname>` element at least temporarily, so we can organize by last name more easily later on.


   The first example is structurally much more straightforward. Reading this from the inside out, we have to individuals who are wrapped by their own `<persName>` elements, and whose @ref value is equal to their initials led by a pound sign. Each one of those `<persName>` elements comprises exactly 1 `<item>` in the `<list>` that has the @type value of "applicants." Notice how the elements all nest perfectly; If one element is started inside another (like "item" inside "list"), then it **must** also end inside it as well.

   The second example is a tricker one, but it is structured very similarly to the grocery list example from above. This was taken from a meeting in which these members were all absent, and they are all listed as curatori as well. Being that the job description is a term that applies to all three of them, they are most immediately a list of 3 curatori, then a list of absentees. If there were also two ufficiali sanitari who were absent and they also preceded that mini-list with their job title, as well as the Guardia sala, it could look like this:

```
<list type="absent">
   <item><persName ref="#fontanaa">Guardia Sala name here</persName></item><lb/>
   <item><roleName type="officer">a Curatori</roleName>
     <list>
       <item><persName ref="#silvionec">Carlo <surname>Silvione</surname></persName></item><lb/>
       <item><persName ref="#bertnoie">Eugenio <surname>Bertoni</surname></persName></item>
       <item><persName ref="#marsilia">Abramo <surname>Marsili</surname></persName></item>
     </list>
   </item>
   <item><roleName type="officer">Ufficiali Sanitari</roleName>
     <list>
       <item><persName ref="#lastNamef">Member name here</persName></item><lb/>
       <item><persName ref="#lastNamef">Member name here</persName></item>
</list>
``` 

   Notice the large list is 3 items (which you can see by the indentation), and two of those items have their own lists nested completely within the item itself. 

   A quick word on the formatting -- we reformatted this list to make the hierarchies more visible, but this is not quite how the lists will be automatically reformatted by XML. The concepts will still be the same, but the final product may look different in the program. 

## The End of meeting blurb

   This is an easier portion of the file to tag structurally, and it simply comprises of a `<closer>` tag that indicates when the meeting is coming to an end. As people who are already plenty familiar with the texts, the end is almost entirely invariable, and it (obviously) appears at the very same point every meeting -- the end. With other mark-up included, this is what the closer will look like:

```
<closer>non Essendo altro da Fare <persName ref="#mf">il Presidente Muzio <surname>Frediani</surname></persName><lb/>
            alle Ore 11:20 PM. dichiarava Sciolta la<lb/>
            Seduta<lb/>
            Il Presidente Il Segretario<lb/>
            <signed>M Frediani</signed> <signed>M Simonetti</signed></closer>
```

   A few things here... First of all, notice that each line is terminated (as it appears in the manuscript) with an `<lb/>` element. Second, The signatures at the very end of the minute log for that respective meeting are wrapped inside `<signed>` tags. Third, the whole phrase, from the "Non essendo altro da fare" until the end of the last signature is wrapped in the `<closer>` element. This is invariable in the meeting minutes.

# Content-based elements
### ( [back to the top](#welcome-all) )

   This portion of the tagging is where most of our interesting data will come from. We add the structural tags simply to help us process the document, but the content-based elements will contain information that is crucial to the analyses we hope to perform on the document, specifically regarding how members interact with each other and with groups from the community. There are a handful of different elements that are important to us, and they identify the following:

 * People's [names](#tagging-people) as they appear in the minute logs
 * [References](#tagging-role-names-as-references-to-individuals) made about a person without using their name
 * People's [roles](#tagging-roles) as needed in specific contexts
 * The names of any [groups or organizations](#tagging-groups-and-organizations) mentioned in the text
 * [Interactions](#tagging-interactions) between individuals or groups in a handful of different ways (**the most important element of them all**)

## Tagging people

   When tagging names of individuals in the text, aside from a few minor quirks, the process is simple and straightforward. Each and every instance in which a name is mentioned at any point in the minutes, they receive one tag: `<persName>`. This tag is probably used the very most, and it has several attributes attached to it (of which one special one is discussed [below](#tagging-interactions)). You've seen a few examples of the `<persName>` element in action by now, but to be perfectly explicit, here are two different examples below:

   `<persName ref="#fredianim">Il Presidente Muzio <surname>Frediani</surname></persName>`

   `<persName ref="#simonettim">dal fratello Mike <surname>Simonetti</surname></persName>`

   In both examples, the name of their office or position in the society is considered part of their name. **All articles are included in this, even articulated ones**, at least for now. That is a coding decision that was made earlier on for consistency's sake, because it was agreed that either all or none of the articles should be included in the name. If this convention is a point of contention, we can have subsequent discussion on whether or not to include the article/role name in the `<persName>` element. 

   In every single instance of `<persName>`, **the system also requires a @ref attribute with a value that is exactly the person's entire last name followed by their first initial, preceded entirely by a pound sign**. If this convention is not followed exactly, you will receive an error message, at which point it's an easy fix. If you do that 100% correctly and still get an error message, check to see if it's a member who shares both a last name and first initial with another member (we have at least a handful of those). If none of those are the problem, then it's a member whose information I have not yet entered into a separate file, and I will need to do so to remove the error message.

## Tagging roles

In an instance in which a person is mentioned for having done something, but their name is not used, we can't use a `<persName>` element. Instead, we must use an `<rs>` element, which stands for "reference string." There are two scenarios in which we can expect to see this element in use:

   1. A sentence that uses a verb without an explicitly stated subject (always because the agent is introduced just before, most often the president)
   2. A sentence that references a person just by title, rather than by title and name. There are examples of both just below:

`quindi <rs ref="#fredianim">Ordinò</rs> L’Appello Nominale`

`<rs ref="#fredianim">Il Presidente</rs> Ordino la lettura Processo`

   In both examples, Muzio Frediani is being referenced, and he is associated to the `<rs>` element by the @ref attribute whose value contains his last name and first initial. Being that Italian is a pro-drop language, the former example is something that is sometimes seen, although the second example is more common. In every single case, you will know exactly who is being referenced. All things be told, this element may account for 5% of all instances in which we tag a person in the text; `<persName>` is much much more common.

There may also be cases in which the `<rs>` is used to reference a group, almost always the Lega. See [below](#tagging-interactions) for further explanation.

## Tagging groups and organizations

   This tagging strategy is incredibly similar to that for tagging people; instead of a `<persName>` element, however, we use an `<orgName>` element. The conditions of attribute use are the exact same, except instead of the initials preceded by the pound sign, it will be a shortened version of the organizations name. The example for the Lega Toscana is the following:

```
Con Promessa di aderire a Rapresentare<lb/>
<orgName ref="#legaT">la Lega Toscana</orgName>in quella Sera<lb/>
```

   The `<orgName>` element functions exactly like the `<persName>` element; it surrounds the entire name, and the @ref attribute has a value that points directly to which organization is mentioned at that point in time.

## Tagging interactions

   As was stated earlier in the tutorial, the element used to indicate interactions is by far the most important in consideration of what we plan to mine with the information we embed into the mark-up. Thankfully, it is not too difficult to identify a situation in which we will use one. There are four different types of interactions we will be mapping, and they all take the same exact element name, `<seg>`, which stands for segment. This element falls among the more broadly general TEI elements, and we are able to manipulate it to fit our purposes rather well. Since we will be identifying four different types of interactions with the same **element**, that means we will be using **attributes** to make the incredibly important distinctions between which directions are which. First, though, we will talk about the general idea behind the methodology of tagging interactions in the way in which we are.

### Directional vs. non-directional interactions

   When we think about an interaction between two people or two groups, we must also consider how the nature of the interaction influences how we process them computationally. When two people have a casual conversation, the people can probably be considered to have participated in equal capacities in the interaction and in indistinguishable ways; it's what we would call a non-directional interaction. What if we had an interaction in which a professor tutored a student on a tricky concept during office hours. An interaction like that does not carry the same implications for both participants, because one party is performing an entirely different action in the context of that interaction. In a non-directional interaction, we simply have *participants*, who both share or experience an interaction in similar ways. Conversely, in a directional interaction, we have the *source* (in our example, the professor doing the tutoring) and the *target* (the student who is receiving additional instruction). These fundamentally different roles must be recorded if we are to accurately assess the nature of the interaction itself.

### Interactions of interest in our project

   Of all the different interactions that transpire in the meeting logs, we are interested only in four interactions. They are the following:

   * [Proposals](#proposals)
   * [Monetary compensation](#monetary-compensation)
   * [Delegation of tasks or committee formations](#delegation-of-tasks-or-committee-formations)
   * [Inter-organizational interactions](#inter-organizational-interactions)

   Each of these interactions has a prototypical format, and they have little structural variation in the minutes (thanks to the formulaic writing style of those who take minutes). Most of the interactions we log are directional, with the soft-exception being proposals, for reasons we will discuss in more length below.

## Proposals

   Proposals are the type of interaction we expect to see the most in the volume of minutes, and as people who are already extremely familiar with the content of the minutes, this is something you know already. Proposals always involve one member who always introduces a proposal to the floor, and it is always seconded by another member. These are the two parties that we consider in this interaction -- that is, a "proposer" and a "supporter." In our mark-up, a proposal interaction would look like the following:

```
<seg type="proposal"><persName ref="#simonettim" role="proposer">il Fratello<lb/> M.
<surname>Simonetti</surname></persName> Faceva la Proposta che il Sussidio<lb/> Fosse Andato       
in Vigore il 1° aprile 1919<lb/> la Proposta 
Vene Assecondata <persName ref="#maffeis"
role="supporter">dal Fratello Stefano<lb/> <surname>Maffei</surname></persName>
<persName ref="#fredianim">Il Presidente Muzio <surname>Frediani</surname></persName>
non<lb/> avendo Altre Proposte la messe all’approvazione<lb/> All’assemblea
Generale la Proposta viene<lb/> Approvata Ad una Animita.</seg>
```

   While we are looking at this example, take note of the culmination of much of what we've talked about already in action. We have a mixture of `<seg>`, `<persName>`, `<surname>`, and `<lb/>` elements, who all serve very particular purposes in the context of our corpus. Right now, we will focus on the `<seg>` element, though, and all that it comprises. Next, look at the `<seg>` element itself, and what its make-up is. It comprises a @type attribute that says specifically it is a proposal interaction. Any time you use the `<seg>` attribute, the computer will prompt you to write in a @type value, and you will also be provided with a very small inventory of the types of interactions we are studying. 

   Notice first the extent of the wrapper tag; in each of these proposal interactions, we will place the start tag at the very beginning of the whole phrase. It will nearly always begin in the same fashion, and even if it doesn't begin exactly like that, just start at the beginning of the phrase, wherever it is. It also extends to envelop the entirety of the proposal, including its approval by the assembly (which it literally always is; the Lega is almost humorously supportive of one another). In each and every proposal, this will be the extent to which we wrap it.

   Next, look at how each individual is identified as a participant in the interaction. The person who makes the proposal will **always** be given the @role value of "proposer," whereas he who seconds the proposal will be labelled as a "supporter." This interaction in particular is the most ambiguous in nature; it doesn't cleanly identify as a directional or non-directional interaction. One person makes a general proposal, and the other contributes his support of his fellow member. This is a particular interaction to look at in that it has its own specific set of @role values, which are distinctly different than any of those used for other interactions.

   ## Monetary compensation

   This interaction can be very cleanly defined as a directional one, because it involves money being transferred from one party to another. Considering that we consider directional interactions to comprise a "source" and a "target," we will name the party who gives the money as the "source" and the party who receives the money as the "target." Naturally, the Lega will likely be the exclusive "source" in this interaction. An interest in this interaction is to whom the Lega has given its money in the organization, to whom its given the most money, and to whom its given the most frequently (if anyone). Being that money is often given to members without explicitly saying "from the Lega," **the "source" in this interaction will always be inferred unless another party gives monetary compensation for some reason**. This interaction does not appear too frequently, and in every instance thus far the Lega has been the exclusive source party. This is an example of a monetary compensation interaction, which deals with members being too sick to work (the most common example):

```
<seg type="comp"><persName ref="#giangranedif" role="source">F.
<surname>Giangranedi</surname></persName> Nove giorni di Malatea 
<num type="monetary" value="9">$9.00</num></seg>
```

   Here, the "comp" `<seg>` element will denote the transfer of funds from the Lega to a member. F. Giangranedi, as the recipient of the money, is labelled as the "target" of the interaction. Being that we want to count instances and also total funds given to individuals, we also tag the amount transferred to the target -- here, $9. The number itself will be wrapped in a `<num>` tag that is always given two values, @type and @value. The former will always have a value of "monetary" and the latter will be a value that matches the amount of money transferred (e.g. if a member is given $15.50, the @value="15.5").

   **As of now, there is no other context in which the discussion of funds interests us. If account totals are given or something of the like, there is no need to tag it unless we deem so at a later point.**

## Delegation of tasks or committee formations

   This is a type of interaction that also fits well into the category of directional interactions, and (as you can guess) the person who most often delegates tasks to members of the Lega (if not always) is the sitting president. With delegations, there is a new attribute we will attach to the `<seg>` attribute, the @subtype. Being that there are two distinct flavors of delegation that we will look at, the @subtype comes in handy when we want to isolate one type of delegation from another. In this way, we can look at all delegations at once, or one set at a time. 

   The two values the computer will accept of @subtype are "task" or "committee." Below is an example of delegation of a committee, a scenario in which the president ostensibly fields the committee himself:

```
<seg type="delegation" subtype="committee"><rs ref="#fredianim" role="source">Il
Presidente</rs>Scelse un Comitato<lb/> di Ivesticazione per dare la Festa<lb/>Campestre<lb/>                  <list type="committee" subtype="festaCampestre">
<item><persName ref="#marsilia" role="target">
Abramo<surname>Marsili</surname></persName></item>
<lb/>
<item><persName ref="#lunardicil" role="target">Lorenzo
<surname>Lunardici</surname></persName></item>
<lb/>
<item><persName ref="#pasquinellis" role="target">Santino Pasquinelli</persName></item>
<lb/>
<item><persName ref="#maffeis" role="target">Stefano
<surname>Maffei</surname></persName></item>
</list><lb/>E di Raportare alla Prossima Seduta<lb/> il Loro
Operato</seg>
```

   In this example, recall the discussion on [lists](#lists). This is an example of a simple list, one that only consists of a single-tiered, unordered arrangement of participants. It is worth saying that this specific type of interaction is decidedly rare, and in the event that it does not prove to be a more significant contributor to our data set, it will soon be removed from consideration in our network analysis, especially considering the only occurrences all predictably share a source party. 

## Inter-organizational interactions

   Interactions between the Lega and other groups either in Pittsburgh or Italy are all catalogued in a straightforward way. Any time that a group reaches out to the Lega or vice versa, it's always an invitation, an act of charity, or a friendly gesture, and in all of those cases the interaction is directional. That is, one group invites another to an outing; donates money, time or service; or executes some other benevolent act. The group that initiates contact or performs the action is therefore the "source," while the group that receives the action is the "target." Below is one example of how this looks in the code:

```
<seg type="invite"><orgName ref="#msgm" role="source">
la Societa M. S. Gugliermo Marconi</orgName>
<rs ref="#legaT" role="target">ci</rs>Invio’ una Lettera di Invito al loro gran
ballo 25 giugno 1919 - Nella Sala da Ballo</seg>
```

   Notice one thing in particular that is sticking with these organizational interactions; the @ref attribute is not initials, but rather a shortened rendition of the group's name. That said, there is no systematic way to initially log a group that appears for the first time in the minutes. Any time an `<orgName>` element takes a @ref attribute, the computer will provide a list of all the possible values. Know that, if there is no value that looks like it matches the group you find, it's probably because there is not an I.D. for that specific group quite yet. If it's brought to Zac's attention, the schema can be adjusted to include the new value. Another note, as of now, the only @type value for the element `<seg>` that properly matches with these types of interactions is "invite." As other variant inter-group interactions occur, new values will be generated to account for them.

*Also, see the `<rs>` element in action!!*

# Working with GitHub
## [back to the top](#welcome-all)
   GitHub is the social coding website on which all files related to the network analysis and site development are hosted. As you probably noticed, it's also the site where we are right now! There are some key terms to know when discussing GitHub that relate to important features, of which we use many!

   First, if GitHub is a social network, then the "profile" for our project is called its **repository**. The repository is where we are right now; as you can see in the menu bar along the top, it contains our *code*, *issues* (or questions, comments, problems, etc.), *projects*, and *wikis*. Although it has other tabs, these are the ones that interest us the most right now. Each tab has its own distinct function that is, in one way or another, very important to development, sustainability, or communication regarding our project development. 

## Code

   This is the area of the repository that holds all the files, images, documents, and other materials for our project development. When you actually work on the project, all components of that work will be from this area of our repo. If you look at it now, you'll see a handful of different directories that point to various file types in the collection. In other words, when you "push" and "pull" for project development (as you'll learn when you read on working in the Command Line), it here where all that activity actually takes place. I.e., this portion of the repo is what is made visible on your local desktop once you begin your work. More on that later.

## Issues
 
   The Issues tab is the area of the repo that we use to ask questions, make suggestions, or address problems in our code. If you go there now, there are probably a handful of open Issues that pop up on the screen. We use the term "open Issue" to refer to an Issue that is yet to be resolved. If a problem is still unaddressed, a question still unanswered, the Issue will remain open until a member closes it after it's resolved. Once it is resolved, or "closed," it disappears from the splash page and is archived into the Issues directory. It doesn't disappear forever; it simply is hidden from view so as to not clutter the Issues board and obscure other Issues still need to be addressed. 

   Once you make an issue, you are able to attach labels, assign members, or perform a handful of other customizations to the Issue itself. That way, if you label your Issue as a "question" it obviously is very clear as to the hopes that the Issue will result in a question being answered. It can also interact to some degree with our Projects tab, which we will discuss in a moment briefly, and again in person if need be. 

## Projects

   Our Projects tab is especially useful, because its interface allows us to create tasks, toggle their status, and work together accordingly. You'll see that there are four columns: to do, in progress, impeded, and done. They all work together to let us see what we need to complete, what's in progress, where we are stuck, and what we've accomplished. It plots our progress in an extremely helpful way that can bolster our project organization if used and updated regularly. 

   Another strong feature of the Project tab is its ability to interact with the Issues board. With the type of Project interface we are using, by clicking the three dots on the corner of a card, you can convert the card to an Issue, and it will ping any group member who has notifications set to "on" for the repo. At that point, we can comment on the thread and discuss the issue at hand; once it is resolved, it will be closed! Yay!

   Notice that we can also potentially use the Projects tab to insert other group member projects. Although different subsidiary projects aren't directly using this site, we could potentially integrate a Translation, biographical, or GIS Project for the sake of project connectivity. 

# On the command line
## [back to the top](#welcome-all)

   The command line is, in effect, a bridge between your computer and our repository on GitHub. Although it may be overwhelmingly tempting to simply develop the code inside GitHub, there are a host of reasons why this is poor practice. For example, the validator (the green square that turns red and angry when you muck the code) that is crucial for sustainable development in `<oXygen/>` is not available when developing directly in GitHub, so any error that is produced in the code will go unnoticed until the file is properly pulled and open in `<oXygen/>`.

   A rather extensive and dense [introduction](http://dh.newtfire.org/explainGitShell.html) was written for instruction in the DH courses at Pitt, and it has plenty of image examples, specific guidelines, and other helpful features that can help ensure that you successfully orient yourself with Git Bash. To save myself from even more excessive writing on this wiki page, I encourage you to read the beginning of the tutorial linked above, until you finish the portion called "Downloading Git Shell." Please do read the rest of this portion of the wiki before starting that reading, though. All in all, these first portions of the introduction are directly relevant to us, for they cover creating GitHub accounts and basic terminologies to know when interacting with the command line. 

   If you have time, read also on "Cloning the repository" further down in the introduction. This is where the material becomes especially daunting, so don't panic if you don't understand the material well or even at all! Some stuff to try to remember any time you work with Git Bash:

   * Like `<oXygen/>`, your computer is formatted in a hierarchy, with a root node that contains children node that descend all the way down to individual files. Learning to navigate and sustain this hierarchy is of highest importance when learning Git Bash. Thankfully, when learning through collaboration, it is less daunting. 
   * Since your computer is, in effect, a network of nested folders, files, and media, keeping your working machine clean also helps to more quickly and effectively learn Git Bash. Keep your files in a place that is easily identifiable and quickly accessible. My Desktop is usually kept very tidy, so I like to keep my files there. It's all a matter of preference, though. We can discuss this later as well. 

While it may be tempting to bypass this interface entirely and either copy and paste into Microsoft Word or work directly in the GitHub remote files, **it's imperative that you do not do either of those things**. I would be happy to help tease out any problems and confusion you're experiencing, but it requires the proper use of the interfaces optimized for this type of project development. 

   

 #### footnote : The analogy used here was taken directly from [XML introductory literature](http://dh.obdurodon.org/what-is-xml.xhtml) on the obdurodon webpage, hosted by Dr. David Birnbaum of the Slavic department at the University of Pittsburgh.
#### Thank you to both Elisa Beshero-Bondar (@ebeshero) and David Birnbaum (@djbpitt) for their consultation regarding the content on this wiki page.