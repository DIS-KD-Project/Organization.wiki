## 1. Rechtliche Aspekte
	• Durchsicht Datenschutzhinweise auf TH-Seite
	• Beachtung der robots.txt
	• Rechtsgutachten Uni Würzburg
		○ Daten müssen ungehindert zugänglich sein
		○ Keine Umgehung von Schutzmaßnahmen
		○ Keine kommerziellen Absichten
		○ Crawling darf die Seite nicht lahmlegen

## 2. Überblick über die Webseite
*folgt*


## 3. BA Entwicklung und Code
### Auswahl eines Frameworks / einer Library
#### Gründe für Scrapy:
* Vollumfänglichkeit der Lösung
* Skalierbarkeit
* Varianz Selektionsmethoden
* Varianz Ausgabeformate
* Asynchrone Laufzeit -> Keine prozessualen Abhängigkeiten

### Entwicklungskonzept
![Entwicklungskonzept](C:\Users\redor\Documents\THKoelnDIS\5.Semester\DIS18_Projekt\Entwicklungskonzept.png)

### Extrahierung der XPath Terme über Entwicklerwerkzeuge des Browsers

| Informationen  | XPath - Term |
| :-: | :-: |
| Name | //*[@class="personal-site"]/h1/text() |  
//*[@class="vcard"]/ul/li/a/text()
| Akademischer Grad | //*[@class=äcademic-degree"]/text() |
| Fakultät / Institut | //*[@class=ïntroduction-personal"]/*/text() |
| Profilbild-Pfad | //*[@class="pse-img-bg"]/@src  |
| Adresse | //*[@class=ädr"]/span/text()  |
| Telefonnummer | //*[@class="tel"]/span/text() |
| E-Mail Adresse | //*[@class=ëmail"]/span/text()|
| Referenzen | //*[@class="vcard"]/ul/li/a/text() |
| Sprechstunden Hinweis | //h2[text()=”Sprechstunden"]/following-sibling::div/p/strong/text() | 
| Sprechstunden | //h2[text()=”Sprechstunden"]/following-sibling::div/p/text() |
| Funktionen | //h2[text()="Funktionen"]/following-sibling::div[1]/ul/li/span/text() |
| Aufgabenbereiche | //h2[text()=”Aufgabenbereiche"]/following-sibling ::div[1]/ul/li/span/text() |
| Beauftragungen | //h2[text()="Beauftragungen"]/following-sibling ::div[1]/ul/li/span/text() |
| Lehrgebiete | //h2[text()="Lehrgebiete"]/following-sibling::div[1]/ul/li/span/text() |
| Forschungsgebiete | //h2[text()="Forschungsgebiete"]/following-sibling ::div[1]/ul/li/div/span/text() |
| Projekte / Kooperationen | //h2[text()="Projekte / Kooperationen"]/following-sibling::div[1]/ul/li/div/*/text() |
| Publikationen | //h2[text()="Publikationen"]/following-sibling ::div[1]/ul/li/div/*/text() |
| Tagungen | //h2[text()="Tagungen"]/following-sibling::div[1]/ul/li/div/*/text() |
| Vorträge | //h2[text()="Vorträge"]/following-sibling::div[1]/ul/li/div/*/text() |
| Auszeichnungen | //h2[text()=”Auszeichnungen"]/following-sibling ::div[1]/ul/li/div/*/text() |
| Mitgliedschaften | //h2[text()="Mitgliedschaften"]/following-sibling ::div[1]/ul/li/div/*/text() | 
| Lebenslauf | //h2[text()="Lebenslauf"]/following-sibling ::div[1]/div/div/div/table/tbody/tr/*/text()|
| Sonstiges | //h2[text()=”Sonstiges"]/following-sibling::div[1]/p/*/text() |
| Magazine | //h3[text()=”Artikel in Fachzeitschriften"]/following-sibling::ul[1]/li/div/*/text() |
| Patente | //h3[text()="Patente"]/following-sibling::ul[1]/li/div/*/text() |
| Link-Urls | //*[@class="personal-site"]/descendant::a/@href |


## Crawler Code

#### Importing and setting counters

```Python
import scrapy
from ..items import CypItem

#vars for looping get requests
counter = 0
maxpersons = 0
```

### Setting up the Spider

*Defining settings and restrictions for Spider class* 

```Python
class GetpersonsSpider(scrapy.Spider):
    name = 'getpersons'
    allowed_domains = ['th-koeln.de']
    start_urls = ['https://www.th-koeln.de/hochschule/personen_3850.php/']
```

#### Defining parser function for Spider

*Start by extracting maximum entries e.g. total no. of employees*

```Python
    #Define parsing function
    def parse(self, response): 
        #get all person detail urls
        global counter
        global maxpersons
    if counter==0:
        #extract maximum entries
        maxpersons = response.xpath(
        '//*[@id="filter_list_more"]/@data-maxresults')[0].extract()
```

*Get URL of every listed person and return it to **parse_pdetail** function* 

```Python
for person in response.xpath('//tr/td'):
        #generate person detail page
        purl = 'https://www.th-koeln.de' + str(person.xpath('a/@href').get())
        #return page to parse_pdetail
        yield scrapy.Request(purl, callback=self.parse_pdetail)
    counter = counter + 10
```

Get next 10 entries and keep calling function on these until counter == maxpersons 

```Python
#generate next get request -- limited by 10 with jquery event
next_page = 'https://www.th-koeln.de/filter_list_more_person.php?language=de&document_type[]=person&target=%2Fhochschule%2Fpersonen_3850.php&resultlayout=standard&start=' + str(counter)
#do until maxpersons is reached
if counter < int(maxpersons):
    next_page = response.urljoin(next_page)
    yield scrapy.Request(next_page, callback=self.parse)
```

### Defining Web-Scraper function

*Start by creating a scrapy item

```Python
def parse_pdetail(self, response):
        #get all information from detailpage
        #create scrapy item
        person = CypItem()
```

*Extract all information from the input link from spider*

```Python
    #extract Name
    name = response.xpath(
        '//*[@class="personal-site"]/h1/text()').extract()
    #extract Degree
    degree = response.xpath(
        '//*[@class="academic-degree"]/text()').extract()
    #extract temporary faculty and institute information
    t_fac_inst = response.xpath(
        '//*[@class="introduction-personal"]/*/text()').extract()
    #strip result
    fac_inst = [i.strip() for i in t_fac_inst]
    #extract picture path
    pic = response.xpath(
        '//*[@class="pse-img-bg"]/@src').extract()
    #extract address
    address = response.xpath(
        '//*[@class="adr"]/span/text()').extract()
    #extract phonenumber
    phone = response.xpath(
        '//*[@class="tel"]/span/text()').extract()
    #extract email
    email = response.xpath(
        '//*[@class="email"]/span/text()').extract()
    #extract reference
    reference = response.xpath(
        '//*[@class="vcard"]/ul/li/a/text()').extract()
    #extract office hours <strong>
    officehours_strong = response.xpath(
        '//h2[text()="Sprechstunden"]/following-sibling::div/p/strong/text()').extract()
    #extract temporary office hours text
    t_officehours = response.xpath(
        '//h2[text()="Sprechstunden"]/following-sibling::div/p/text()').extract()
    #strip office hours text
    officehours = [i.strip() for i in t_officehours]
    #extract functions
    functions = response.xpath(
        '//h2[text()="Funktionen"]/following-sibling::div[1]/ul/li/span/text()').extract()
    #extract remits
    remit = response.xpath(
        '//h2[text()="Aufgabenbereiche"]/following-sibling::div[1]/ul/li/span/text()').extract()
    #extract commissions
    commission = response.xpath(
        '//h2[text()="Beauftragungen"]/following-sibling::div[1]/ul/li/span/text()').extract()
    #extract field of teaching
    field_of_teaching = response.xpath(
        '//h2[text()="Lehrgebiete"]/following-sibling::div[1]/ul/li/span/text()').extract()
    #extract field of research
    field_of_research = response.xpath(
        '//h2[text()="Forschungsgebiete"]/following-sibling::div[1]/ul/li/div/span/text()').extract()
    #extract projects
    projects = response.xpath(
        '//h2[text()="Projekte / Kooperationen"]/following-sibling::div[1]/ul/li/div/*/text()').extract()
    #extract publications
    publication = response.xpath(
        '//h2[text()="Publikationen"]/following-sibling::div[1]/ul/li/div/*/text()').extract()
    #extract congress
    congress = response.xpath(
        '//h2[text()="Tagungen"]/following-sibling::div[1]/ul/li/div/*/text()').extract()
    #extract lecture
    lecture = response.xpath(
        '//h2[text()="Vorträge"]/following-sibling::div[1]/ul/li/div/*/text()').extract()
    #extract awards
    award = response.xpath(
        '//h2[text()="Auszeichnungen"]/following-sibling::div[1]/ul/li/div/*/text()').extract()
    #extract memberships
    membership = response.xpath(
        '//h2[text()="Mitgliedschaften"]/following-sibling::div[1]/ul/li/div/*/text()').extract()
    #extract temporary CV
    t_cv = response.xpath(
        '//h2[text()="Lebenslauf"]/following-sibling::div[1]/div/div/div/table/tbody/tr/*/text()').extract()
    #strip CV
    cv = [i.strip() for i in t_cv]
    #extract temporary misc
    t_misc = response.xpath(
        '//h2[text()="Sonstiges"]/following-sibling::div[1]/p/*/text()').extract()
    #strip misc
    misc = [i.strip() for i in t_misc]
    #extract magazines entries
    magazine = response.xpath(
        '//h3[text()="Artikel in Fachzeitschriften"]/following-sibling::ul[1]/li/div/*/text()').extract()
    #extract patent entries
    patent = response.xpath(
        '//h3[text()="Patente"]/following-sibling::ul[1]/li/div/*/text()').extract()
    #extract all links for person
    links = response.xpath(
        '//*[@class="personal-site"]/descendant::a/@href').extract()
```

*Put the gathered information into the scrapy item (dictionary shape) and return scrapy item* 

```Python
#Value -> Item
person['name'] = name
person['degree'] = degree
person['fac_inst'] = fac_inst
person['pic'] = pic
person['address'] = address
person['phone'] = phone
person['email'] = email
person['reference'] = reference
person['officehours'] = officehours_strong + officehours
person['functions'] = functions
person['remit'] = remit
person['commission'] = commission
person['field_of_teaching'] = field_of_teaching
person['field_of_research'] = field_of_research
person['projects'] = projects
person['publication'] = publication
person['congress'] = congress
person['lecture'] = lecture
person['award'] = award
person['membership'] = membership
person['cv'] = cv
person['misc'] = misc
person['magazine'] = magazine
person['patent'] = patent
person['links'] = links

yield person
```

### Calling the Crawler via command line

```bash
scrapy crawl getpersons -o person_full.json
```

