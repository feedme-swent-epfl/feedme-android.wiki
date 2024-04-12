### Introduction

GPT4’s definition of scraping : 
---------------
<aside>
💡 Scraping, often referred to as web scraping, is the process of using a program or algorithm to extract and process large amounts of data from the web. Whether you're pulling data from web pages, files, or services, the aim is to automate the collection of data that would otherwise require manual retrieval. Here's a rundown of how it typically works:

### **1. Making Requests**

The first step is to send a request to the server hosting the web page you want to scrape. This is usually done using HTTP or similar protocols. The goal is to retrieve the page's content, which is often in HTML or JSON format.

### **2. Parsing Data**

Once the page content is retrieved, the next step involves parsing the data. This means extracting the meaningful parts of the HTML or JSON that contain the information you're interested in. Parsing tools and libraries can navigate through the structure of the content, enabling the selection of specific elements.

### **3. Extracting Information**

With the relevant parts of the page content identified, the scraper can then extract the needed information. This might involve scraping text, links, images, or any other data embedded in the page.

### **4. Data Storage**

After extraction, the data needs to be stored in a structured format. This could be a database, a spreadsheet, or any other storage system suitable for later analysis or processing.

### **5. Automation and Scaling**

For large-scale scraping, the process is typically automated and scaled. This might involve scraping multiple pages or sites, dealing with pagination, or handling login sessions and navigation.

### **Legal and Ethical Considerations**

It's important to note that web scraping sits in a grey area legally and ethically. Websites often have terms of service that restrict automated access, and excessive scraping can lead to IP bans. Additionally, there are privacy concerns, especially with personal data. Always check a website's **`robots.txt`** file for scraping policies and consider the legal implications before scraping.

### **Technologies Used**

- **HTTP Libraries:** Tools like **`requests`** in Python to make web requests.
- **HTML/XML Parsers:** Libraries like **`BeautifulSoup`** or **`lxml`** in Python to parse and navigate the content.
- **Web Drivers:** Tools like Selenium for dynamic websites that require interaction to display data.
- **APIs:** Whenever available, using an API is a more reliable and legal method for data extraction.

Web scraping is a powerful technique for data collection and analysis but requires careful consideration of legal, ethical, and technical challenges.

</aside>
---------------

We thus need to make sure, when we want to scrape websites, to check their **`robots.txt`** file !
A more complete description of web scraping can be found in this [[PDF textbook](https://www.diva-portal.org/smash/get/diva2:1468583/FULLTEXT01.pdf)](https://www.diva-portal.org/smash/get/diva2:1468583/FULLTEXT01.pdf) from KTH. 

### Scraping recipe websites

There are several websites with big enough databases to scrape from: [[Allrecipes](https://www.allrecipes.com/)](https://www.allrecipes.com/), [[Foodnetwork](https://www.foodnetwork.com/)](https://www.foodnetwork.com/), [[Tasty](https://tasty.co/)](https://tasty.co/) (ENG), [[Marmiton](https://www.marmiton.org/)](https://www.marmiton.org/), [[Cuisine AZ](https://www.cuisineaz.com/)](https://www.cuisineaz.com/), [[750g](https://www.750g.com/)](https://www.750g.com/) (FR)

Using [[this blog](https://shrustighela.medium.com/cooking-with-nlp-eba2b658cf34)](https://shrustighela.medium.com/cooking-with-nlp-eba2b658cf34), we can have a good **tutorial** that helps us scape the recipes of the website Allrecipes. It gives a detailed outline of how the HTML of the website works, how to extract the data, sanitize it and classify it. This [[repo git](https://github.com/shrusti-ghela/cooking-with-NLP?source=post_page-----eba2b658cf34--------------------------------)](https://github.com/shrusti-ghela/cooking-with-NLP?source=post_page-----eba2b658cf34--------------------------------) can be useful as well to execute code and have a better understanding of the tutorial

There’s also this [[git repo](https://github.com/hhursev/recipe-scrapers)](https://github.com/hhursev/recipe-scrapers) that can be used in order to scrape recipes from Marmiton, Cuisine AZ and 750g. It is an **open source** repo.

[[Another tutorial](https://www.benawad.com/scraping-recipe-websites/)](https://www.benawad.com/scraping-recipe-websites/) about scraping :)

And [[another one](https://medium.com/@t0ni0/how-to-scrape-a-list-of-food-recipies-in-5-minutes-630f3ef65dc4)](https://medium.com/@t0ni0/how-to-scrape-a-list-of-food-recipies-in-5-minutes-630f3ef65dc4) :’)

[[Food Network URL for recipe scraping](https://www.foodnetwork.com/recipes/food-network-kitchen/)](https://www.foodnetwork.com/recipes/food-network-kitchen/)

### Link dump ????

https://pypi.org/project/recipe-scrapers/

https://github.com/yannguegan/scrap-marmiton/tree/master

https://sotrxii.github.io/marmiton-api/

https://medium.com/@Fooddatascrape1/how-to-scrape-food-recipe-data-for-gourmet-insights-and-inspired-cooking-951b8079c518