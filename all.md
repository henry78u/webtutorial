Web Development Tutor Note (Frontend Development)
Content
1.	Web development definition and fundamentals
i.	What is web development?
ii)	Overview of how the web works(clients, server, HTTP, Browsers)
iii)	Tools setup: VS code, GIT, Browsers, and Terminals.
iv)	Introduction to version control
2.	Introduction to HTML AND CSS
i)	HTML document structure
ii)	Common tags: heading, paragraph, links, images, lists, tables and the rest
iii)	Inline, internal, external links
iv)	Selectors and specificity
v)	Box model(margin, padding, border) fundamentals 
3.	GIT(changes control) and Developers Tools – Repositories, commits and logs
i)	Git basics: init, clone, add, commit, push, pull
ii)	Branching and merging 
iii)	Hosting a project on github pages / vercel or netlify. 
iv)	Using browser dev tools like inspect, console and network tabs
v)	Debugging basics.
4.	HTML AND CSS in details.
i)	Forms and inputs 
ii)	Semantic HTML(header, paragraph, articles, footer, section
iii)	Accessibility basics
iv)	Commenting(documentation)
v)	Box model(margin, padding, border)
vi)	Positioning and layout(flexbox, grid and float)
vii)	Color, typography, backgrounds
viii)	Responsive design and media queries
ix)	CSS frameworks(Bootstraps, Tailwind) overview 
5.	Introduction to Javascript and completion
i)	Introduction to JS: variables, data type, operators
ii)	Function, scope, arrays, objects
iii)	DOM manipulation (querySelectors, events listeners, changing styles, innerHTML)
iv)	Control structure(click, input, submits, etc)
v)	ES6+ basics (let/const, arrow functions, template literals)
vi)	JSON APIs Basics
6.	Project building – beginners friendly
i)	Portfolio website with and without styling. 
ii)	Simple calculator in console
iii)	Todo list app
7.	Introduction to continuous integration(CI) and development(CD)
8.	Project management with JIRA
9.	Web security and protection in frontend – web scrapping, form Data protection with HTTPs, and POST method in form validation. 
10.	Containerization with docker. 
11.	Final product building and examination 
i)	Students portals
ii)	Simple e-commerce site 
iii)	Chat app
iv)	Quiz app
v)	Building a protected Rest APIs
12.	Introduction to backend development.
i)	What is backend development
ii)	HTTP methods(GET,  POST, PUT, and DELETE)
iii)	Introduction to node.js and npm
iv)	Express.js basics(routes, middlewares)
v)	REST APIs
vi)	Connecting to a database (MongoDB/MySQL intro).
13.	Certification









Acknowledgement
This is dedicated to my mentor and a friend with great visions and commitment in the growth of technology across the universe – he reckoned of his insight toward tech innovation and advancement even to the future.  – Mark Zuckerburg. 






Lesson 1: Web Development and fundamentals
What is web development?
According to the old time, web development simply means all activities involved in the building of websites and application. This process involves planning, evaluation, designing, development, testing, deployment and continuous maintenance of a web site. It contains two things, one is the frontend (clients) and the other one is the backend (server).  
Web development also the re-engineering and engineering a web platform to solve a particular problem. This concept is extended to businesses, shareholder, product managers, advertisers, bloggers and other various field so in order it is medium for passing informing, creating notice about various innovations and products available. 
It is  not only used in product marketing or digital product advertisement, it also used in the gaming world, to bring to live in 3D, people imagination and prospect it  for interaction which improves collaboration and good communication among them. 
To make web development clear to you, we will use a simple concept to create a nice image to you. Imagine you are a product manager and you need an assistance that can record every products sent into the company in seconds and humans can’t possibly do that, so you employ the services of web app. This app will record all the transaction and no of products sent to the company in seconds and sent it to a digital database 
 How Does The Web Works?
The web is house where different web application or website are hosted and found. When a user opens the web, a conversation between the system and distance machine is activated. In this conversation, 4 factors are involved, which are the user also called the client or the browser used, the server that is the machine it is being hosted that is housed so much data or information of a particular domain. It always ready request, and gives responds as feedback. It is the backbone of a website, the third one is DNS (Domain Name System), this system transforms human readable URL or address to machine readable address always inform of IP address (192.34.54.65). This is what the system really understands. When an website is hosted with a domain name, on development stage, instead of Localhost:8000 or 192.34.54.65, it gives it real name like greenhouse.com and knows where every single pages is located. The final thing here is the protocol such as HTTP, HTTPs, TCP. As the name protocol implies, they are rules, principles and languages that enact the conversation done within the web. 
Let dive deeper to the course at hand, the internet is like a man placing an order in a restaurant and expecting his or her meal. This is what happens when the user enters URL and enter for a search, the user just made and order to the waiter, The URL is the order made and for the order to reach the kitchen and return to the user, a protocol will be used in that case in for the order to reach kitchen and come back with a responds, the waiter has communicates the meal to the kitchen, returns with a meal to the customer which is the user. The protocol that guides this process is HTTPs (more secure) or HTTP. Regarding the DNS, your browser need search for the IP address related to your website URL (greenhouse.com), here is how it does the magic, he checks its own local DNS cache if it’s not there it goes to the goes to the providers directory assistance which is the ISP;s DNS resolver). If not, down to ask for the root (.com) and TDS DNS server, and then it gets the exact IP address and sent back to the browser. 
Tools and Kits for Web Development
There are different kits used in building a web application
1.	Version control system(Git and Github)
2.	Cloud hosting platform(versel, netlify and amazon)
3.	Code editor(VS Code)
4.	Program installation(Node js, Git and others)
5.	In app installations like live server and other important apps in VS CODE.

Introduction of Version control 
Version control is crucial in web development practices. What does it do? It is a technology that handles the internal changes made on the development stage of an web app. It detects the changes, saves and pushes the changes to the cloud. Here we will be talking about Git, git has so many features for continuous development and integration and it is what we will base on. 
How does it Work? When a user makes changes on the code editors leaving the git initialized, it detect the change and prompt the user to add and commit the changes made, then pushes the changes to the cloud for storage, that is it stores the file sent to it. The cloud we have been talking about is GitHub. GitHub is a cloud storage and interactive system where users can access and view each other code or as well as fork the code to their own repositories. GitHub also serves as resume, social media or learning for developers. Here users can follow each, comment and rate there code basically.  
Basic commands in Git
1.	Git clone
2.	Git add
3.	Git commit 
4.	Git push
5.	Git pull 
6.	Git branch 
7.	Git –help 

As we proceed, I will dive into it more deeply, note that version control system is very essential for developers, reason because of easy code file retrieval and reliable resume for job application. Here you showcase your best project to your clients or interviewer and get hired. 










Lesson 1: INTRODUCTION TO HTML, CSS AND JAVASCRIPT
HTML Document Structure 
HTML is document where web or websites content is housed. It is the document that defines the physical structure of a web application and its connection to the server and services. It houses the overall information like images, text, buttons, tables, links, header, inputs and others found the websites user interface that is what the clients at any point in time see and interact with. 
Tags to consider today:
1.	< html></head> tag
2.	<head> </head>
3.	<body></body>
4.	<header><header>
5.	<section><section>
6.	<footer></footer>

The next set of important tags are 
1.	<styles
2.	<links>
3.	<meta>
4.	<form>
5.	<label>
6.	<legend>
7.	<fieildset>
8.	<inputs>
9.	<img>
10.	<video>
11.	<audio>
12.	<picture>
13.	<select>
14.	<options>
15.	<table>
16.	<th>
17.	<tb>
18.	<tr>
19.	<a><a/>
20.	<button>
21.	<h1>
22.	<h2>
23.	<h3>
24.	<h4>
25.	<h5>
26.	<h6>
27.	<p>
28.	<span>
29.	<ul>
30.	<ol>
31.	<li>
32.	<nav>
33.	<summary>
34.	<aside>
35.	<detail>
36.	<figcaption>
37.	<figure>
38.	<mark>

For easy understanding lets categorize the tag so you can know where each tag lies, whether it is a text tag or image tag. Let’s dive into it now. 
 For TEXT. 
Eg “welcome to our online store where we sell various product online”
This text tags includes 
1.	<h1> : this tags takes the highest order in head tags, it has the largest natural font size and in SEO, <h1> content comes first, it is of the highest priority or order. 
2.	<h2> to <h6>: it follows the same order down to the last header text tag
3.	<p>:  It is also called paragraph tag, which means it serves the function of a paragraph in word processors, it only exits in one line. When two paragraph exist in the same line at the code base, the result shows that they exist in different line. Eg : <p> This is HTML <p> <p> Introduction <p/>. The result is 
This is HTML
Introduction
It was never in the same line. 
4.	<a>: it is also called anchor link. This text tag navigates user to another web page within and outside the directory. Eg: <a href=”internet.html” >internet<a/> on click should take the user to internet.html page.
5.	<span>: it is a tag where special styling are made. I want to a content inside a <h1> tag, I will use <span> so it can still regain original  function. 

LIST TAG
1.	<ul>: it defines the unordered list
2.	<ol>:  it defines the ordered list
3.	<li>: it defines the list items

FORM TAGS
1.	<form>: it defines the form filled by the user. When a user enters a name, email and password and signs up with a signup button, the entire thing is within a form which sends the data the backend.
Eg: <form action=”email.php”><form>
2.	<input>: This is a field where users inserts their data to be sent
3.	<textarea>: This is where normal are written, it has no type or name but plane text input, normally in sending long text like letters or emails. 
4.	<button>: it activates the form by sending the users data to the backend.
5.	<select>: it’s like an input but here different options are selected. 
Eg: users wants to select list of different countries so he/she can submit proof of identity while signing up. 
<select>
<option>Nigeria<option/>
<option>Niger<option/>
<select/>
6.	<option>: it houses the actual data been selected. 
7.	<label>: it is a form-text tag that name a particular form tag, here an ID is attached to the label, so when clicked focuses on the input attached to. 
8.	<fieldset>: it groups the related form elements. 
9.	<legend>: it defines the captions for fieldset.

SEMANTIC TAGS
1.	<header>: it the tag that houses top elements or information such the logo, call-to-action button, or nav links like home, about, contact. 
2.	<section>: Tags contains the body information in structures and categories, 
Eg: product review, contact information, frequently answered question has its own too. This helps in styling and organizing each structure according to the clients
3.	<main>: It defines the main contain within the body tag. 
4.	<footer>: This Is normally found at the bottom of the page, always with important links are detailed for users second look. 

TABLES TAGS
1.	<tables>: it defines the table
2.	<tr>: This tags hold table rows data
3.	<th>: it defines the table header
4.	<td>: It defines the table data cell
5.	<caption>: it defines the table special head or captions

SCRIPTS AND STYLES
1.	<styles>: Used to import to write css code inside the HTML instead of importing it via the link tag
2.	<script>: it s where javascript code are written within the HTML, you can also import a javascript based file to the HTML file. 
LINK TAGS
1.	<a>: it is also called anchor link. This text tag navigates user to another web page within and outside the directory.
2.	<nav>: it handles navigation links within the tag. 
3.	<link>: it is used to define the relationship between different document or files. 
MEDIA AND IMAGE TAGS
1.	<img>: Embeds images to the HTML document
2.	<audio>: it also embeds audio to the HTML
3.	<video>: This tag is used to embed video content
4.	<sources>: it specifies the media sources.
5.	<track>: specifies text track for media. 

BASIC TAGS
1.	<html>: it is the fundamental or the root of the HTML document. 
2.	<head>: it contains metadata about the document
3.	<title>: it gives the document a title to the web. 
4.	<body>: it contains the overall content of the HTML document. 





 

