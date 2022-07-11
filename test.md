```python
import requests  # pulling data
from bs4 import BeautifulSoup  # xml parsing
import json  # exporting to files


# save function
#def save_function(show_list):
#    with open('articles.txt', 'w') as outfile:
#        json.dump(showlist_list, outfile)


# scraping function
def hackernews_rss():
    article_list = []
    try:
        # execute my request, parse the data using XML
        # parser in BS4
        r = requests.get('http://www.ynet.co.il/Integration/StoryRss1854.xml')
        soup = BeautifulSoup(r.content, features='xml')

        # select only the "items" I want from the data
        articles = soup.findAll('item')

        # for each "item" I want, parse it into a list
        b = ""
        for a in articles:
            title = a.find('title').text
            link = a.find('link').text
            pubDate = a.find('pubDate').text
            #published = a.find('pubDate').text

            # create an "article" object with the data
            # from each "item"
            article = {
                'title': title,
                'link': link,
                'time': pubDate,
                #'published': published
            }
            article_list.append(str(article["time"]))
            article_list.append(str(article["title"]))
            article_list.append(str(article["link"]))
            article_list.append("\n")


            # append my "article_list" with each "article" object
            #article_list.append(article)
            show_list = ""
            for i in range(len(article_list)):
                show_list += "\n" + str(article_list[i])

        #print(show_list)
        # after the loop, dump my saved objects into a .txt file
        with open("articles.txt", "a") as f:
            f.write(show_list)
        f.close()
    except Exception as e:
        print('The scraping job failed. See exception:')
        print(e)


print('Starting scraping')
hackernews_rss()
print('Finished scraping')
```

test