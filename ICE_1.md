#Lab1
## Coding Exercise

`
import urllib.request
from bs4 import BeautifulSoup
import nltk
from nltk.corpus import stopwords
nltk.download('stopwords')

response = urllib.request.urlopen('https://en.wikipedia.org/wiki/SpaceX')
html = response.read()
soup = BeautifulSoup(html,"html5lib")
text = soup.get_text(strip=True)
tokens = [t for t in text.split()]
clean_tokens = tokens[:]
sr = stopwords.words('english')
for token in tokens:
    if token in stopwords.words('english'):
        clean_tokens.remove(token)
freq = nltk.FreqDist(clean_tokens)
freq.plot(10, cumulative='False')

`
[https://en.wikipedia.org/wiki/SpaceX]
(https://en.wikipedia.org/wiki/SpaceX)


1.   Why do we use stopwords? Why stopwords are not necessary for NLP frequency distribution.

Answer: 

2.   Based on high-frequency words what information you can extract from the graph?

3.   Can you provide different visualization for frequency distribution? If yes, please perform. If no, why?